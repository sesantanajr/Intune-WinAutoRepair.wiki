[English](How-It-Works) · **Português (Brasil)**

# Como funciona

Esta página descreve o que o agente faz em um dispositivo, na ordem em que ele faz: o serviço e o loop dele, o que inicia um ciclo, as etapas de um ciclo, como um ciclo interrompido é retomado, como as ferramentas de reparo são executadas e como o agente se atualiza e se remove. As páginas de cada política descrevem as configurações; esta descreve o mecanismo por trás delas.

## Componentes

| Componente | Onde | Função |
|---|---|---|
| `WinAutoRepair.exe` | `C:\Program Files\WinAutoRepair` | O serviço do Windows e a [ferramenta de linha de comando](pt-BR-Linha-de-Comando), em um único executável .NET Framework 4.8. |
| Serviço **WinAutoRepair Maintenance Agent** (`WinAutoRepair`) | Serviços | Executa como LocalSystem, inicia automaticamente (início atrasado) e reinicia 60 segundos após uma falha. |
| Políticas | `HKLM\SOFTWARE\Policies\WinAutoRepair` | Gravadas pelo Intune (ingestão de ADMX) ou pela Política de Grupo (GPO). O agente só as lê. |
| Estado | `HKLM\SOFTWARE\WinAutoRepair` | Última execução, controle do agendamento, pontos de controle, estado da autoatualização. |
| Logs | `C:\ProgramData\Microsoft\IntuneManagementExtension\Logs` | Veja [Logs, eventos e monitoramento](pt-BR-Logs-Eventos-e-Monitoramento). |
| Modelos | `C:\Program Files\WinAutoRepair\PolicyDefinitions` | Uma cópia de referência do `WinAutoRepair.admx` e do `en-US\WinAutoRepair.adml`. |

O agente não tem listener de rede nem interface de usuário. Ele acessa a rede somente para obter o conteúdo de reparo do DISM (por meio do Windows) e para a [autoatualização](pt-BR-Politica-Autoatualizacao).

## O loop do serviço

O serviço trabalha em um loop, em uma única thread de trabalho:

1. Lê a política. Se a [Uninstall protection](pt-BR-Politica-Protecao-de-Desinstalacao) estiver ativada, restringe as permissões da chave dela.
2. Se uma instalação de autoatualização estiver em andamento, acompanha essa instalação e não faz mais nada.
3. Se a política acabou de mudar, espera até que ela fique igual por 10 segundos e não faz mais nada até lá.
4. Decide se há um ciclo pendente (próxima seção). Se houver, executa o ciclo e volta à etapa 1.
5. Caso contrário, decide se há uma verificação de autoatualização pendente e a executa.
6. Espera 30 segundos, ou menos, se algo acordar o loop.

Os eventos a seguir acordam o loop imediatamente: uma alteração na chave da política (um monitor do Registro), a retomada após suspensão ou hibernação, uma mudança de energia, como conectar o carregador, e os códigos de controle enviados por `WinAutoRepair.exe trigger` e `update --now`.

Por isso, as alterações de política passam a valer cerca de 10 segundos depois que o Intune ou a GPO gravou o último valor, sem reiniciar o serviço. Os dois gravam um perfil valor por valor, às vezes ao longo de vários segundos. A pausa impede que o agente inicie uma execução com metade das configurações.

## O que inicia um ciclo

A cada passagem, o serviço verifica as condições abaixo, nesta ordem, e inicia a primeira que for atendida:

1. **Retomada.** Um ciclo que foi interrompido por um desligamento, uma reinicialização ou uma queda de energia. Veja [Pontos de controle e retomada](#pontos-de-controle-e-retomada).
2. **Reparo após reinicialização.** Um ciclo adiou o reparo porque havia uma reinicialização pendente, e o dispositivo foi reiniciado desde então. Um ciclo somente de reparo é executado com o motivo `DeferredReboot`.
3. **Token sob demanda.** Um token de [Run maintenance now](pt-BR-Politica-Executar-Agora) que este dispositivo ainda não executou. Motivo `OnDemand`, com o escopo da política.
4. **Trigger.** Uma solicitação de `WinAutoRepair.exe trigger`. Motivo `ServiceTrigger`, com o modo de operação de [Enable automatic maintenance](pt-BR-Politica-Manutencao-Automatica).
5. **Agendamento.** Somente quando **Enable automatic maintenance** está ativada: uma ocorrência agendada que venceu (`Scheduled`) ou que foi perdida (`CatchUp`). Veja [Maintenance schedule](pt-BR-Politica-Agendamento).
6. **Pouco espaço em disco.** Somente quando [Clean up when disk space is low](pt-BR-Politica-Pouco-Espaco-em-Disco) está ativada e a unidade do sistema está abaixo do limite. Uma limpeza é executada com o motivo `LowDiskSpace`.

Só o item 5 exige **Enable automatic maintenance**. Se um `run` no console estiver com o bloqueio de execução, o serviço espera e verifica de novo na próxima passagem.

## O ciclo

Um ciclo executa as etapas abaixo. O modo de operação define quais delas.

| Etapa | Full | Repair only | Disk cleanup only | Audit only |
|---|---|---|---|---|
| Condições de energia e, depois, [o usuário](pt-BR-Politica-Esperar-o-Usuario) | Sim | Sim | Sim | Sim |
| Limpador de disco nativo | Sim | | Sim | Somente estimativa |
| Manipuladores da Limpeza de Disco do Windows (`cleanmgr /sagerun:4242`) | Sim | | Sim | |
| Verificações de reinicialização pendente e de espaço livre | Sim | Sim | | |
| `chkdsk /scan`, se [System repair](pt-BR-Politica-Reparo-do-Sistema) pedir | Sim | Sim | | |
| `DISM /RestoreHealth` | Sim | Sim | | `/ScanHealth` |
| `SFC /scannow`, segunda passagem se necessário | Sim | Sim | | `/verifyonly` |
| Limpeza do repositório de componentes (no máximo a cada 7 dias) | Sim | | Sim | |

A limpeza vem primeiro para que o DISM tenha espaço para trabalhar. A verificação do sistema de arquivos vem antes do DISM porque um reparo em um sistema de arquivos danificado não dura. O DISM vem antes do SFC porque o SFC obtém suas cópias íntegras do repositório de componentes que o DISM repara. A limpeza do repositório de componentes vem por último e nunca é executada com uma reinicialização pendente.

O resultado do ciclo é o pior resultado entre as etapas: `Failed` se alguma etapa falhou, `Warning` se alguma etapa gerou um aviso ou foi adiada, e `Success` nos demais casos. Em seguida, o agente registra o evento 1000, 1001 ou 1002 (mais o 1004, se for preciso reiniciar), grava o JSON de resumo e volta o estado para `Idle`.

Enquanto um ciclo roda na tomada, o agente pede ao Windows que não entre em suspensão sozinho. Ele confere a fonte de energia a cada minuto e retira o pedido na bateria. A configuração está em [Power and network conditions](pt-BR-Politica-Energia-e-Rede#como-o-dispositivo-fica-acordado).

O agente nunca reinicia o dispositivo. Quando o reparo precisa de uma reinicialização, isso aparece no log, no evento, no `status` e no resumo, e o reparo continua no ciclo seguinte, depois que a sua política de reinicialização ou o usuário reinicia o dispositivo.

## Pontos de controle e retomada

Antes de cada etapa, o agente registra a etapa no Registro; quando a etapa termina sem falhar, ele a registra como concluída, com o resultado. Quando o Windows é desligado ou o serviço é parado durante um ciclo, o agente encerra a ferramenta em execução, marca o ciclo como `Interrupted` e registra o evento 1011:

```text
Shutdown or restart during 'DISM_RestoreHealth'. Checkpoint saved (2 step(s) done); the cycle resumes after the next boot.
```

Depois da próxima inicialização, e 5 minutos após o dispositivo ligar ou sair da suspensão, o serviço retoma o ciclo com o mesmo modo e o mesmo bypass das condições de energia e rede:

```text
==== WinAutoRepair 1.2.0 maintenance started | reason: Resume | mode: Full | resume attempt 1/3 ====
Step 'FileCleanup' finished before the interruption; not repeated.
Step 'Cleanmgr' finished before the interruption; not repeated.
```

As etapas concluídas não se repetem. Os resultados delas e o espaço que liberaram entram no resultado final. Uma etapa que falhou ou foi interrompida é executada de novo.

Uma queda de energia não dá ao serviço a chance de marcar o ciclo. Depois da inicialização, o agente encontra um ciclo ainda marcado como `Running` de uma inicialização anterior e o trata da mesma forma. Ele reconhece uma reinicialização por uma chave do Registro que o Windows descarta ao desligar; por isso, uma mudança no relógio ou a inicialização rápida não o confundem.

Dois casos são abandonados, para evitar um loop, com o evento 1002:

- O ciclo foi interrompido por reinicializações três vezes. O resultado é `Interrupted`.
- O ciclo ficou como `Running` sem uma reinicialização no intervalo, o que indica que o processo do serviço terminou de forma inesperada. O resultado é `Failed`. Quando foi um erro do próprio agente que encerrou o processo, o evento 1024 informa qual foi.

Um ciclo cancelado com Ctrl+C em um `run` no console é registrado como `Cancelled` e nunca é retomado. Uma limpeza por pouco espaço em disco também não é retomada: outra começa se o espaço continuar baixo.

## Um ciclo por vez

Um ciclo mantém o mutex global do sistema `Global\WinAutoRepair.Execution`, então o serviço e um `run` no console nunca executam ao mesmo tempo. O mutex é criado com acesso somente para SYSTEM e Administradores. Um mutex com esse nome criado por outra conta é ignorado, de modo que um usuário padrão não consegue bloquear a manutenção criando-o antes.

Uma verificação de autoatualização espera enquanto um ciclo está em execução, e nenhum ciclo é iniciado enquanto uma instalação de autoatualização está em andamento.

## Como as ferramentas são executadas

DISM, SFC, `cleanmgr.exe` e `chkdsk.exe` são executados como processos filhos, sem janela, com prioridade abaixo do normal, dentro de um Windows Job Object que encerra todos os processos da ferramenta quando o job é fechado. Isso acontece quando uma ferramenta atinge o tempo limite, quando o ciclo é cancelado ou interrompido e quando o próprio agente termina. Se o job não puder ser encerrado, o agente recorre a `taskkill /T /F`.

O DISM é executado com `/English`, para que a saída dele possa ser lida da mesma forma em qualquer idioma de exibição, e grava o próprio log na pasta de logs. O agente determina o resultado do DISM a partir dos totais de corrupção que o DISM grava em `CBS.log` durante a execução, e o resultado do SFC a partir da mensagem que o `sfc.exe` imprime e das linhas `[SR]` de `CBS.log`. Ele compara essa mensagem com os textos dos arquivos de idioma do próprio Windows; por isso, os resultados do SFC ficam certos em qualquer idioma de exibição.

Cada ferramenta tem um tempo limite, e o ciclo inteiro é interrompido após 8 horas, com uma etapa `Cycle time limit` com falha. O tempo em suspensão não conta. Veja [Tempos limite e valores fixos](#tempos-limite-e-valores-fixos).

## Fluxo da autoatualização

1. No agendamento definido, o serviço lê a origem da política [Agent self-update](pt-BR-Politica-Autoatualizacao) e localiza a versão mais recente (ou a fixada).
2. Se a versão for mais nova que a instalada, ele baixa o MSI para `C:\Program Files\WinAutoRepair\Updates`.
3. Ele confere o SHA-256 ou o assinante, a identidade do produto e a versão. Uma falha nesta etapa exclui o arquivo e registra o evento 1034.
4. Ele inicia o `msiexec` em modo silencioso, sem reinicialização, e registra o evento 1032.
5. O Windows Installer para o serviço, substitui os arquivos e inicia o serviço novamente.
6. O novo serviço confirma a versão dele, registra o evento 1031 e exclui o arquivo baixado.

Se o serviço voltar na versão antiga, o Windows Installer fez rollback: o agente registra o evento 1033 e tenta de novo 60 minutos depois, no máximo duas vezes por versão. Se nada confirmar em 45 minutos com o dispositivo acordado, a instalação é marcada como falha.

## Fluxo da desinstalação

1. O Windows Installer executa `WinAutoRepair.exe uninstall-check` como SYSTEM antes de remover qualquer coisa. Com a [Uninstall protection](pt-BR-Politica-Protecao-de-Desinstalacao) ativa e sem uma senha válida, o comando retorna um erro, a remoção sofre rollback e o evento 1022 é registrado. Atualizações do pacote pulam essa verificação.
2. Depois que o serviço para, `WinAutoRepair.exe cleanup-uninstall` registra o evento 1021, remove os valores `StateFlags4242` dos manipuladores da Limpeza de Disco, exclui `HKLM\SOFTWARE\WinAutoRepair` e os pacotes de atualização baixados.
3. O Windows Installer remove os arquivos do programa, o serviço e o registro da origem de eventos.

Os logs em `C:\ProgramData\Microsoft\IntuneManagementExtension\Logs` são mantidos. Os valores de política em `HKLM\SOFTWARE\Policies\WinAutoRepair` pertencem ao Intune ou à GPO e permanecem até que eles os removam.

## Tempos limite e valores fixos

Estes valores são embutidos no agente e não são configuráveis.

| Item | Valor |
|---|---|
| Intervalo do loop do serviço (heartbeat) | 30 segundos |
| Tempo sem nova alteração para uma política alterada passar a valer | 10 segundos |
| Espera após a inicialização ou a saída da suspensão, antes de uma recuperação (catch-up), de uma retomada de ciclo ou de uma limpeza por pouco espaço em disco | 5 minutos |
| Tempo sem uso para um dispositivo contar como livre | 5 minutos |
| Janela de pontualidade de uma execução de manutenção agendada | 20 minutos após o horário agendado somado ao atraso aleatório |
| Janela de pontualidade de uma verificação de autoatualização agendada | 60 minutos após o horário agendado somado ao atraso aleatório |
| Ocorrência perdida mais antiga que ainda é recuperada | 30 dias |
| Tempo ligado com o relógio corrigido antes de descartar uma data errada do estado | 2 horas |
| Tentativas de retomada de um ciclo interrompido | 3 |
| Duração máxima do ciclo | 480 minutos |
| `DISM /RestoreHealth` e `/ScanHealth` | 150 minutos |
| Cada passagem do `SFC` | 120 minutos |
| Manipuladores da Limpeza de Disco do Windows | 60 minutos |
| `chkdsk /scan` | 60 minutos |
| Limpeza do repositório de componentes | 120 minutos, no máximo uma vez a cada 7 dias |
| Espaço livre necessário na unidade do sistema para um reparo | 1024 MB |
| Idade mínima dos arquivos em `SoftwareDistribution\Download` | 3 dias |
| Idade mínima dos logs `CbsPersist_*` | 7 dias |
| Tamanho do log principal antes da rotação | 5 MB, 4 arquivos mantidos |
| Execuções mantidas no histórico | 10 |
| Tamanho dos logs do DISM e do SFC antes da rotação | 10 MB |
| Download da autoatualização | Somente HTTPS, 5 redirecionamentos, tempo limite de 5 minutos, máximo de 100 MB |
| Novas tentativas da autoatualização após um erro de rede | 2, com 60 minutos de intervalo |
| Nova tentativa da autoatualização quando outra instalação está em execução (`1618`) | 30 minutos |
| Nova tentativa da autoatualização após uma instalação com falha | 60 minutos, no máximo 2 falhas por versão |
| Watchdog da instalação da autoatualização | 45 minutos |
| Reinicialização do serviço após uma falha | 60 segundos, nas três primeiras falhas; a contagem é zerada após 1 dia |

## Páginas relacionadas

- [Segurança](pt-BR-Seguranca)
- [Logs, eventos e monitoramento](pt-BR-Logs-Eventos-e-Monitoramento)
- [Referência de políticas](pt-BR-Referencia-de-Politicas)
