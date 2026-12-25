[English](Policy-Run-Maintenance-Now) · **Português (Brasil)**

# Executar a manutenção agora (sob demanda)

Esta política inicia uma execução de manutenção nos dispositivos de destino assim que eles a recebem, sem esperar o agendamento. Use em incidentes: um grupo de dispositivos com o repositório de componentes danificado, discos quase cheios ou uma auditoria pontual.

## O que a política controla

- Um **run token** (token de execução): cada valor novo inicia exatamente uma execução em cada dispositivo que o recebe.
- O **scope** (escopo) dessa execução, com os mesmos quatro modos do operation mode.
- Se a execução ignora as condições: energia, rede e [alguém usando o dispositivo](pt-BR-Politica-Esperar-o-Usuario).

A política funciona mesmo quando [Enable automatic maintenance](pt-BR-Politica-Manutencao-Automatica) não está habilitada. A execução usa as configurações atuais de [Disk cleanup](pt-BR-Politica-Limpeza-de-Disco) e de [System repair](pt-BR-Politica-Reparo-do-Sistema).

## Onde encontrar

| Ferramenta | Caminho |
|---|---|
| Intune | **Devices** > **Configuration** > seu perfil de Modelos Administrativos importados > **Configuration settings** > **Computer Configuration** > **WinAutoRepair** > **Run maintenance now (on demand)** |
| Política de Grupo (GPO) | **Computer Configuration** > **Policies** > **Administrative Templates** > **WinAutoRepair** > **Run maintenance now (on demand)** |

Chave do Registro: `HKLM\SOFTWARE\Policies\WinAutoRepair\OnDemand`

## Configurações

| Configuração | Valores permitidos | Padrão | Valor do Registro |
|---|---|---|---|
| Policy state | **Enabled**, **Disabled**, **Not configured** | Not configured | `Enabled` (REG_DWORD): `1` Enabled, `0` Disabled |
| Run token (change it to run again): | Texto, até 128 caracteres. Obrigatório. | vazio | `RunToken` (REG_SZ) |
| Scope: | **Full: disk cleanup, then repair (DISM + SFC)** (`1`)<br>**Repair only (DISM + SFC)** (`2`)<br>**Disk cleanup only** (`3`)<br>**Audit only (report, change nothing)** (`4`) | Full (`1`) | `Scope` (REG_DWORD) |
| Ignore the conditions for this run (power, network, device in use) | marcada (`1`), desmarcada (`0`) | desmarcada | `BypassSafeguards` (REG_DWORD) |

Os modelos da versão 1.1 chamam a última opção de **Ignore power and network conditions for this run**. O valor é o mesmo.

## Enabled, Disabled e Not configured

**Enabled**: quando o token da política é diferente do último token que o dispositivo executou, o serviço inicia uma execução com o escopo selecionado. O dispositivo grava o token em `HKLM\SOFTWARE\WinAutoRepair\LastProcessedToken` quando a execução começa, então o mesmo token não executa de novo nesse dispositivo, nem depois de uma reinicialização ou de a política ser removida e atribuída outra vez. Um token vazio não inicia nada, e o `WinAutoRepair.exe policy` avisa sobre isso.

**Disabled** e **Not configured**: sem execuções sob demanda.

Com **Ignore the conditions for this run** marcada, a execução começa e continua mesmo:

- na bateria, abaixo da carga mínima, com **Require AC power** definida ou com a Economia de bateria (Battery Saver) ativada;
- em uma rede limitada, onde o DISM normalmente só faria a verificação;
- enquanto alguém está usando o dispositivo, com [Wait until nobody is using the device](pt-BR-Politica-Esperar-o-Usuario) habilitada;
- com uma reinicialização pendente, quando o reparo normalmente esperaria a próxima inicialização;
- com menos de 1 GB (1024 MB) livre na unidade do sistema, quando o reparo normalmente falharia na verificação de espaço livre.

Se uma execução assim for interrompida por um desligamento ou pela parada do serviço, ela é retomada depois da reinicialização com o mesmo bypass.

## Configurar no Intune

1. Crie um grupo de dispositivos com os dispositivos afetados ou use um existente.
2. Em um perfil atribuído a esse grupo, vá até **Computer Configuration** > **WinAutoRepair** > **Run maintenance now (on demand)**.
3. Selecione **Enabled**.
4. Em **Run token (change it to run again):**, informe um valor que você ainda não usou, como o número do incidente.
5. Selecione o **Scope**.
6. Marque **Ignore the conditions for this run (power, network, device in use)** somente se a execução não puder esperar (veja os cenários comuns).
7. Selecione **OK**, salve o perfil e, para acelerar, sincronize os dispositivos.

![Run maintenance now com um run token e escopo Full](images/intune/11-on-demand.png)

Use um perfil separado para as execuções sob demanda, assim o grupo do incidente pode mudar sem mexer no perfil de produção.

## Cenários comuns

### Reparar os dispositivos de um incidente esta noite

Usuários de um aplicativo de linha de negócio relatam erros `0x800F081F` depois de uma atualização, e você quer que o DISM e o SFC rodem nos dispositivos deles sem esperar a quarta-feira.

| Configuração | Valor |
|---|---|
| Group | `INC-4711 affected devices` |
| Run token | `INC-4711` |
| Scope | Repair only (DISM + SFC) |
| Ignore the conditions for this run | desmarcada |

Os dispositivos que estão ligados executam em até um minuto depois da sincronização da política; os demais executam quando voltarem. Um dispositivo adicionado ao grupo depois executa o token uma vez, quando recebe a política. Confira o resultado na saída das Remediations ou no `WinAutoRepair-Summary.json`.

### Liberar espaço em dispositivos quase cheios

Atualizações de recursos falham em dispositivos com pouco espaço livre. Atribua um token com **Scope** definido como **Disk cleanup only** a um grupo dinâmico desses dispositivos. A limpeza não precisa de espaço livre nem de rede, então deixe o bypass desmarcado. Se você também quer remover o `Windows.old` e pacotes de drivers antigos, habilite antes esses grupos em [Disk cleanup](pt-BR-Politica-Limpeza-de-Disco) para os mesmos dispositivos.

### Executar o mesmo escopo de novo

Um token executa uma vez. Para executar de novo no mesmo grupo, mude o token, por exemplo de `INC-4711` para `INC-4711-2`. Os dispositivos comparam o token exatamente como foi digitado, então `INC-4711` e `inc-4711` são tokens diferentes; espaços no início e no fim são ignorados.

### Reparar agora, quaisquer que sejam as condições

Em um incidente de segurança em que o reparo não pode esperar por um carregador, por uma rede sem limite ou por uma reinicialização, marque **Ignore the conditions for this run**. Saiba o que você está aceitando: o reparo roda enquanto as pessoas trabalham e na bateria, o DISM baixa conteúdo de reparo em uma conexão limitada, e um reparo com reinicialização pendente pode falhar (por exemplo, com o erro `0x800F082F` do DISM) ou ficar incompleto até o dispositivo reiniciar.

## O que aparece no dispositivo

A execução começa com o motivo `OnDemand` e o escopo como modo:

```text
==== WinAutoRepair 1.2.0 maintenance started | reason: OnDemand | mode: RepairOnly ====
```

O evento 1010 traz o mesmo motivo e o mesmo modo, e o fim da execução gera o evento 1000, 1001 ou 1002. Depois da execução, `status` mostra `Last reason : OnDemand`, e o `WinAutoRepair-Summary.json` tem `"reason": "OnDemand"` em `lastRun`. O último token que o dispositivo processou fica no Registro:

```powershell
Get-ItemPropertyValue HKLM:\SOFTWARE\WinAutoRepair -Name LastProcessedToken
```

Quando as condições adiam a execução, o log mostra `Maintenance deferred: ...` e o evento 1003. O token só é gravado quando a execução começa, então a execução inicia sozinha quando a condição deixa de existir.

## Casos específicos e limites

- Só um ciclo roda por vez. Um token que chega durante um ciclo agendado começa logo depois que esse ciclo termina.
- Um ciclo interrompido que precisa ser retomado, e um reparo que espera uma reinicialização pendente, vêm antes de um token novo.
- Um dispositivo desligado guarda o token até que ele comece. Não há expiração.
- O token é o único gatilho. Mudar o escopo ou o bypass com o mesmo token não inicia nada.
- O dispositivo lembra só do último token que executou. Voltar a um token anterior (`A`, depois `B`, depois `A` de novo) inicia uma nova execução, então use um valor novo a cada vez.
- **Audit only** nunca altera nada, com ou sem o bypass.
- Para iniciar uma execução em um único dispositivo sem o Intune, use `WinAutoRepair.exe trigger` (operation mode de [Enable automatic maintenance](pt-BR-Politica-Manutencao-Automatica), condições normais). Veja [Linha de comando](pt-BR-Linha-de-Comando).

## Páginas relacionadas

- [Enable automatic maintenance](pt-BR-Politica-Manutencao-Automatica)
- [Power and network conditions](pt-BR-Politica-Energia-e-Rede)
- [Wait until nobody is using the device](pt-BR-Politica-Esperar-o-Usuario)
- [Logs, eventos e monitoramento](pt-BR-Logs-Eventos-e-Monitoramento)
- [Solução de problemas](pt-BR-Solucao-de-Problemas)
