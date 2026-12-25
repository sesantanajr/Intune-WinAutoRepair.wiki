[English](Troubleshooting) · **Português (Brasil)**

# Solução de problemas

Cada item começa com o que você vê, seguido da causa e da correção. A maioria dos problemas aparece com quatro comandos no dispositivo, executados em um prompt elevado:

```powershell
$war = 'C:\Program Files\WinAutoRepair\WinAutoRepair.exe'
& $war status
& $war history
& $war policy
Get-WinEvent -FilterHashtable @{ LogName = 'Application'; ProviderName = 'WinAutoRepair' } -MaxEvents 10 | Format-List TimeCreated, Id, Message
```

O log completo é `C:\ProgramData\Microsoft\IntuneManagementExtension\Logs\WinAutoRepair.log`; abra-o com o CMTrace. Ative o [log detalhado](pt-BR-Politica-Manutencao-Automatica) para o grupo de dispositivos enquanto você investiga.

## Instalação

### A instalação falha com o código de saída 1603 em alguns dispositivos

O log do MSI (`msiexec /i WinAutoRepair.msi /l*v install.log`) ou o status do aplicativo no Intune mostra uma destas mensagens:

```text
WinAutoRepair requires 64-bit Windows 11, version 24H2 (build 26100) or later.
WinAutoRepair requires .NET Framework 4.8 or later (included in Windows 11).
```

O dispositivo executa uma versão mais antiga ou de 32 bits do Windows. Atualize-o para o Windows 11 24H2 ou posterior e defina o sistema operacional mínimo do aplicativo Win32 como **Windows 11 24H2**, para que o Intune não direcione o aplicativo a esses dispositivos. Veja [Implantar com o Intune](pt-BR-Implantar-com-Intune#criar-o-aplicativo-win32).

### A instalação falha com "A newer version of WinAutoRepair is already installed on this device."

O dispositivo já tem uma build mais nova, geralmente porque a [Agent self-update](pt-BR-Politica-Autoatualizacao) o deixou à frente do aplicativo Win32. O MSI nunca faz downgrade. Não há nada para corrigir no dispositivo; confirme que o aplicativo usa o script de detecção pela versão, para que o Intune considere a build mais nova como instalada ([Implantar com o Intune](pt-BR-Implantar-com-Intune#sobre-a-detecção-pela-versão)).

### O aplicativo no Intune mostra "Failed" ou "Not installed" após uma autoatualização

A regra de detecção usa o product code do MSI, que muda a cada build. Mude a detecção do aplicativo para o `Detect-WinAutoRepair.ps1`, do `WinAutoRepair-IntuneScripts.zip`.

## Políticas

### `status` mostra "Automatic maintenance : Standby (policy not enabled)"

A política [Enable automatic maintenance](pt-BR-Politica-Manutencao-Automatica) não chegou ao dispositivo. Confira nesta ordem:

1. O valor existe: `Get-ItemProperty HKLM:\SOFTWARE\Policies\WinAutoRepair` mostra `Enabled : 1`.
2. Se não existir, confira o perfil no Intune: **Devices** > **Configuration** > seu perfil > **Device and user check-in status**. Um perfil em **Error** ou **Conflict** não foi aplicado.
3. Confira se o modelo ADMX foi importado e se o status dele é **Available** em **Devices** > **Configuration** > **Import ADMX**.
4. Sincronize o dispositivo (**Settings** > **Accounts** > **Access work or school** > sua conta > **Info** > **Sync**) e confira de novo.

O serviço aplica o valor cerca de 10 segundos depois de ele ser gravado; não é necessário reiniciar.

### O Intune recusa o novo `WinAutoRepair.admx`

O Intune não substitui um ADMX importado por um arquivo alterado: é preciso excluir antes os perfis que usam o antigo e o próprio modelo antigo. Siga a ordem de [Atualizar os modelos](pt-BR-Implantar-com-Intune#atualizar-os-modelos). Não há pressa: o agente 1.2 funciona com os modelos da versão 1.1.

### O `WinAutoRepair.exe policy` termina com linhas `WARNING:`

A política tem uma configuração que não faz nada, ou que bloqueia algo até você corrigi-la. O agente grava as mesmas linhas no log quando a política muda.

| Aviso sobre | O que significa |
|---|---|
| **Run maintenance now** sem run token | Nada começa até que a política tenha um token. |
| **System repair** que bloqueia o Windows Update sem uma origem de reparo | O DISM só pode usar os arquivos que estão no dispositivo. Informe uma origem ou desmarque **Use only the repair source**. |
| **Disk cleanup** com uma entrada que não é um caminho local completo | Essa entrada não protege nada. Veja [Deixar pastas fora da limpeza](pt-BR-Politica-Limpeza-de-Disco#deixar-pastas-fora-da-limpeza). |
| **Clean up when disk space is low** que não faz nada | O modo de operação é **Audit only**, ou todos os grupos de limpeza estão desligados. |
| **Agent self-update** com origem, versão ou thumbprint inválido | Nenhuma atualização é encontrada ou aceita até a correção. |
| **Uninstall protection** com a senha vazia | O agente não está protegido. |
| **Uninstall protection** com um valor `sha256:` incompleto | Nenhuma senha é aceita; ninguém consegue desinstalar o agente até a correção. |

### Uma configuração tem no dispositivo um valor diferente do perfil

`WinAutoRepair.exe policy` mostra o valor depois das verificações do agente. Um número fora do intervalo é ajustado ao limite mais próximo (por exemplo, um atraso aleatório de `500` vira `240`), e um valor inválido volta ao padrão. Verifique também se há um segundo perfil ou uma GPO configurando a mesma política: o dispositivo aplica um único valor, e o Intune informa o conflito.

## Manutenção agendada

### A manutenção nunca é executada no horário agendado

Leia as linhas `Next run`, `Last covered occurrence` e `Deferred` do `status`.

- `Next run` está no futuro e mais tarde do que você esperava: o atraso aleatório é somado por dispositivo. Veja [Maintenance schedule](pt-BR-Politica-Agendamento#atraso-aleatório).
- O dispositivo está desligado ou em suspensão nesse horário: com o catch-up ativado, a execução começa 5 minutos após a próxima inicialização ou retomada, com o motivo `CatchUp`. Com o catch-up desativado, o log mostra `Occurrence 2026-12-16 02:00 was missed and catch-up is off. Waiting for the next one.`
- `Deferred` mostra um motivo: as condições de energia não foram atendidas ou alguém está usando o dispositivo. Veja os dois próximos itens.
- Você alterou o agendamento depois da última ocorrência: um novo agendamento nunca executa uma ocorrência que já ficou no passado.

### O log mostra "Maintenance deferred: battery below the 20% minimum (battery at 14%)."

A política [Power and network conditions](pt-BR-Politica-Energia-e-Rede) segura o ciclo até que a condição seja resolvida. Ele começa sozinho quando o dispositivo é conectado à energia ou a carga sobe. Se os dispositivos ficam na bateria o dia todo, reduza **Minimum battery charge** ou desmarque **Require AC power** para esse grupo.

### O log mostra "Maintenance deferred: somebody is using the device."

A política [Wait until nobody is using the device](pt-BR-Politica-Esperar-o-Usuario) está ativada, e pelo menos uma sessão está desbloqueada. A execução começa quando todas as sessões ficam bloqueadas ou desconectadas por 5 minutos, ou quando a espera máxima termina. Uma sessão que ninguém bloqueia conta como em uso; confira se o dispositivo se bloqueia sozinho. Com uma espera máxima de `0`, a execução pode esperar para sempre.

### O log mostra "The device clock was ahead when the last run was recorded"

O dispositivo estava com uma data no futuro quando registrou uma execução, muitas vezes por causa da bateria da placa-mãe descarregada. O agente percebeu isso quando o relógio foi corrigido e continua com o agendamento. Não há nada para corrigir, a menos que se repita: nesse caso, confira a sincronização de horário e a bateria do dispositivo.

### O log mostra "A maintenance cycle is already running on this device."

Um ciclo do serviço ou de outro `run` no console está com o bloqueio de execução. Aguarde o término; o `status` mostra a etapa atual na linha `State`.

### O log mostra "Ignoring Global\WinAutoRepair.Execution: it was created by an account other than SYSTEM or Administrators."

Outra conta criou um objeto com o nome do bloqueio do agente, possivelmente para impedir a manutenção. O agente o ignora e executa normalmente. Se isso se repetir, localize o processo que o criou.

### O log mostra "The previous cycle was interrupted by restarts 3 times. Marking it as failed to avoid a loop."

O dispositivo reiniciou três vezes durante o mesmo ciclo, muitas vezes porque os usuários reiniciam durante execuções longas do DISM ou porque uma atualização reinicia o dispositivo. O resultado é `Interrupted` e o evento 1002 é registrado. A próxima ocorrência agendada inicia um novo ciclo. Se continuar acontecendo, mude o agendamento para um horário em que ninguém mexa no dispositivo ou execute um token **Repair only** em um horário de baixa atividade.

### O log mostra "The previous cycle ended unexpectedly without a system restart."

O processo do serviço terminou durante um ciclo sem um desligamento, por exemplo porque foi encerrado à força ou travou. O ciclo é marcado como `Failed`. Quando um erro do próprio agente encerrou o serviço, o evento 1024 e a linha `The service ends because of an unexpected error` do log mostram o erro e o ponto do código. Abra uma issue com esse texto se o problema se repetir.

## Reparo

### O DISM falha com 0x800F081F, 0x800F0906, 0x800F0907 ou 0x800F0954

O DISM não conseguiu obter os arquivos de reparo. O detalhe da etapa traz uma dica para cada código; a lista de códigos está em [System repair (DISM and SFC)](pt-BR-Politica-Reparo-do-Sistema#o-que-aparece-no-dispositivo). A correção é dar acesso ao Windows Update para o conteúdo de reparo (no WSUS, a política do Windows *Specify settings for optional component installation and component repair*) ou usar uma origem de reparo da mesma build.

### O reparo sempre mostra "Deferred until after the pending restart (CBS)."

O Windows tem uma operação de manutenção (servicing) aguardando uma reinicialização, e o agente não repara por cima dela. O reparo é executado cerca de 5 minutos após a próxima reinicialização, com o motivo `DeferredReboot`. Se os usuários nunca reiniciam, imponha uma reinicialização pelos prazos do seu anel de atualização ou peça que eles reiniciem.

### O reparo falha com "Not enough free space on the system drive for a repair (812.4 MB free; 1024 MB needed)."

Execute um token **Disk cleanup only** no dispositivo ([Run maintenance now](pt-BR-Politica-Executar-Agora)) ou defina o modo de operação como **Full**, para que a limpeza seja executada primeiro. Com **Full**, o espaço livre é medido depois da limpeza.

### O DISM em uma conexão limitada só informa "Component store corruption detected (repairable)."

Em uma rede limitada, o agente executa `/ScanHealth` em vez de um reparo, então nada é baixado. O reparo é executado no próximo ciclo, em uma rede não limitada. Para mudar esse comportamento, veja [Power and network conditions](pt-BR-Politica-Energia-e-Rede#como-funciona-a-verificação-de-rede-limitada).

### O SFC informa "Corrupt files that could not be repaired. See WinAutoRepair-SFC.log."

O SFC não conseguiu corrigir alguns arquivos, geralmente porque o repositório de componentes também está danificado. Confira a etapa do DISM do mesmo ciclo. Se o DISM também falhou, corrija primeiro a origem de reparo dele. O `WinAutoRepair-SFC.log` lista os arquivos.

### O DISM falha com 0x800F0831, 0x800F0982 a 0x800F0991, 0x80073712 ou 0x800736CC

Partes de uma atualização instalada estão ausentes ou danificadas no repositório de componentes. Muitas vezes, o Windows Update não consegue repô-las. A etapa informa qual das duas saídas serve:

- Uma origem de reparo com uma imagem da build exata, incluindo a revisão da atualização. Veja [System repair](pt-BR-Politica-Reparo-do-Sistema#redes-sem-acesso-à-internet).
- Uma reinstalação desta versão do Windows no lugar, que mantém arquivos, aplicativos e configurações: **Settings** > **System** > **Recovery** > **Fix problems using Windows Update** > **Reinstall now**.

### O log mostra "SFC finished (exit code ...), but its result was not recognized."

O `sfc.exe` imprimiu uma mensagem que o agente não conhece. A etapa é um aviso, porque o agente nunca informa um resultado desconhecido como um sistema íntegro. Leia o `WinAutoRepair-SFC.log` e abra uma issue com essa mensagem se ela se repetir.

### A verificação do sistema de arquivos mostra "The file system of C: needs attention"

O `chkdsk /scan` encontrou algo que não consegue reparar com o Windows em funcionamento. Execute `chkdsk C: /spotfix` em um prompt elevado e reinicie o dispositivo: o reparo offline, que é curto, roda durante a reinicialização. Se a mensagem voltar, confira a saúde do disco: `Get-PhysicalDisk | Get-StorageReliabilityCounter`.

## Limpeza

### Uma execução no console mostra "Disk Cleanup handlers run only in the SYSTEM service (use 'WinAutoRepair.exe trigger')."

Comportamento esperado. O `cleanmgr.exe` roda somente no serviço. Use `WinAutoRepair.exe trigger` para uma execução completa. A instalação anterior do Windows e os pacotes de driver antigos só são removidos pelos manipuladores.

### O log mostra "Cleanup folder skipped: C:\Users\anna\AppData\Local\Temp (it is a junction or symbolic link); links are never followed."

A pasta, ou uma das pastas pai, é um link. O agente não limpa através de links. Se o redirecionamento é intencional (por exemplo, por uma ferramenta de gerenciamento de perfil), limpe esse local com a ferramenta responsável por ele.

### Menos espaço é liberado do que o esperado

Veja a etapa de limpeza no `WinAutoRepair-Summary.json` ou no log. Arquivos mais novos que **Keep temporary, cache and log files newer than N days** e itens da Lixeira mais novos que o limite da Lixeira são mantidos, e arquivos em uso são contados como `in use/skipped`. O cache de download do Windows Update é ignorado enquanto o Windows Update está instalando ou há uma reinicialização pendente. As pastas de **Never clean these folders or files** também são mantidas, e os manipuladores da Limpeza de Disco que atuam nelas são ignorados.

### A limpeza termina com "Something else is using the space."

A política [Clean up when disk space is low](pt-BR-Politica-Pouco-Espaco-em-Disco) executou uma limpeza, e a unidade do sistema continua abaixo do limite. O espaço está ocupado por algo em que a limpeza não mexe, como arquivos dos usuários, uma máquina virtual ou um banco de dados. Veja **Settings** > **System** > **Storage** no dispositivo. Se muitos dispositivos mostram isso, o limite está alto demais para as unidades deles.

## Autoatualização

### `status` mostra "Update package REJECTED: no integrity evidence: ..."

A origem não publica o SHA-256 do pacote e a política não fixa um thumbprint de assinante. Publique `SHA256SUMS.txt` ou um arquivo `.sha256` ao lado do MSI, use um manifesto com o campo `sha256` ou defina **Signer certificate thumbprint (optional):** para um pacote assinado. Outras rejeições:

| Mensagem após `Update package REJECTED:` | Correção |
|---|---|
| `the signer thumbprint in the policy is not one (40 hexadecimal digits). ...` | Corrija **Signer certificate thumbprint (optional):** ou deixe o campo vazio. |
| `SHA-256 mismatch (expected ..., got ...).` | O arquivo e o hash não correspondem. Substitua os dois a partir da mesma versão. |
| `Authenticode signature invalid or missing: ...` | Há um thumbprint fixado, mas o pacote não está assinado, ou a cadeia dele não é confiável no dispositivo. |
| `signer certificate (...) does not match the required thumbprint.` | O pacote foi assinado com outro certificado. Atualize o thumbprint fixado. |
| `the package is not WinAutoRepair (...)` | A origem serve um MSI diferente. Confira a URL ou a pasta. |
| `MSI ProductVersion (...) differs from the advertised version (...).` | O `version` do manifesto não corresponde ao do MSI. Corrija o manifesto. |

### `status` mostra "Update deferred: 2026-12-15 13:07 - metered network (limited/cellular connection) — waiting for an unmetered network"

As autoatualizações agendadas nunca baixam em uma conexão limitada. A atualização é executada quando o dispositivo está em uma rede não limitada. Para atualizar agora, execute `WinAutoRepair.exe update --now`.

### O log mostra "Version 1.2.1 failed 2 times on this device; skipped until a newer version is released (or run 'WinAutoRepair.exe update --now')."

O Windows Installer falhou duas vezes com essa versão. Leia o `WinAutoRepair-SelfUpdate-msiexec.log` na pasta de logs (procure por `return value 3`), corrija a causa e depois execute `WinAutoRepair.exe update --now`.

### `update --check` falha com "Failed to check/download the update: ..."

O dispositivo não consegue acessar a origem. Teste a mesma URL no dispositivo com `Invoke-WebRequest`, confira o proxy do WinHTTP (`netsh winhttp show proxy`) e, no caso de um compartilhamento, confira se a conta do computador consegue lê-lo.

Se `Source` mostra `'...' (not a valid source)`, o texto em **Source (empty = official GitHub releases):** não é um repositório do GitHub, um endereço `https://` nem uma pasta. O agente não tenta adivinhar: corrija o texto na política.

## Desinstalação

### A desinstalação falha com o código de saída 1603 e o evento 1022

A [Uninstall protection](pt-BR-Politica-Protecao-de-Desinstalacao) bloqueou a remoção. O evento informa se nenhuma senha foi fornecida ou se a senha estava errada. Passe a senha com `-Password` para o `Uninstall-WinAutoRepair.ps1` ou defina antes a política como **Disabled** para o dispositivo.

### O script de desinstalação termina com 87

A senha contém aspas duplas, que não podem ser passadas com segurança ao `msiexec`. Altere a senha na política.

## Páginas relacionadas

- [Logs, eventos e monitoramento](pt-BR-Logs-Eventos-e-Monitoramento)
- [Linha de comando](pt-BR-Linha-de-Comando)
- [Perguntas frequentes](pt-BR-Perguntas-Frequentes)
