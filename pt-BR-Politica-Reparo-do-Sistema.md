[English](Policy-System-Repair) · **Português (Brasil)**

# Reparo do sistema (DISM e SFC)

Esta política define de onde o DISM obtém os arquivos necessários para reparar o repositório de componentes do Windows, se ele pode acessar o Windows Update e se o sistema de arquivos é verificado antes. O reparo em si é executado em todo ciclo cujo modo o inclua (**Full** e **Repair only**), com ou sem esta política.

## O que a política controla

- Uma origem de reparo opcional: uma imagem do Windows ou uma pasta que o DISM usa no lugar do Windows Update ou antes dele.
- Se o DISM fica limitado a essa origem.
- Se o `chkdsk /scan` verifica a unidade do sistema antes do reparo.

Todo reparo executa estas etapas, nesta ordem:

1. Se houver uma reinicialização pendente, o reparo é adiado e roda sozinho cerca de 5 minutos após a próxima inicialização.
2. Se a unidade do sistema tiver menos de 1 GB (1024 MB) livre, o reparo é interrompido com falha na etapa **Free space check**.
3. Com **Check the file system first**, o `chkdsk /scan` verifica a unidade do sistema com o Windows em funcionamento.
4. `DISM /Online /Cleanup-Image /RestoreHealth` repara o repositório de componentes (WinSxS). Em rede limitada e sem origem de reparo, ele executa `/ScanHealth` no lugar; veja [Power and network conditions](pt-BR-Politica-Energia-e-Rede).
5. `SFC /scannow` repara os arquivos protegidos do sistema a partir do repositório de componentes.
6. Uma segunda passagem de `SFC /scannow` é executada quando a primeira reparou arquivos ou não conseguiu reparar todos, a menos que uma reinicialização precise concluir a primeira.

O DISM roda primeiro porque o SFC obtém as cópias íntegras do repositório de componentes. No modo **Full**, a limpeza de disco roda antes da etapa 1 para que o DISM tenha espaço para trabalhar.

## Onde encontrar

| Ferramenta | Caminho |
|---|---|
| Intune | **Devices** > **Configuration** > seu perfil de Modelos Administrativos importados (**Imported Administrative templates**) > **Configuration settings** > **Computer Configuration** > **WinAutoRepair** > **System repair (DISM and SFC)** |
| Política de Grupo (GPO) | **Computer Configuration** > **Policies** > **Administrative Templates** > **WinAutoRepair** > **System repair (DISM and SFC)** |

Chave do Registro: `HKLM\SOFTWARE\Policies\WinAutoRepair\Repair`

## Configurações

| Configuração | Valores permitidos | Padrão | Valor do Registro |
|---|---|---|---|
| Estado da política | **Enabled**, **Disabled**, **Not configured** | Not configured | `Configured` (REG_DWORD): `1` Enabled, `0` Disabled |
| Repair source (optional): | Texto de até 1024 caracteres. Uma ou mais origens separadas por `;` | vazio | `RepairSource` (REG_SZ) |
| Use only the repair source (never Windows Update) | marcada (`1`), desmarcada (`0`) | desmarcada | `LimitAccess` (REG_DWORD) |
| Check the file system first (chkdsk /scan on the system drive) | marcada (`1`), desmarcada (`0`) | desmarcada | `CheckFileSystem` (REG_DWORD) |

**Check the file system first** precisa da versão 1.2 ou posterior do agente e dos modelos.

Cada origem vira um argumento `/Source:"..."` do DISM, e **Use only the repair source** adiciona `/LimitAccess`. Formatos aceitos:

| Formato | Exemplo |
|---|---|
| Arquivo WIM e índice da imagem | `WIM:\\fileserver\images\24H2\install.wim:3` |
| Arquivo ESD e índice da imagem | `ESD:\\fileserver\images\24H2\install.esd:6` |
| Pasta Windows de uma imagem montada ou extraída | `\\fileserver\images\24H2\mount\Windows` |

A imagem precisa ser da mesma build e da mesma edição do Windows dos dispositivos. Para listar os índices de uma imagem, use `Get-WindowsImage -ImagePath \\fileserver\images\24H2\install.wim`.

## Enabled, Disabled e Not configured

**Enabled**: o DISM usa a origem de reparo. Sem marcar **Use only the repair source (never Windows Update)**, ele ainda pode recorrer ao Windows Update quando a origem não tem algum arquivo.

**Disabled** e **Not configured**: o DISM obtém o conteúdo de reparo do Windows Update, do WSUS ou da origem definida pela política do Windows *Specify settings for optional component installation and component repair* (**Computer Configuration** > **Administrative Templates** > **System**). Nesses dois estados, a verificação do sistema de arquivos não roda.

### A verificação do sistema de arquivos

Arquivos de sistema corrompidos às vezes são consequência de um sistema de arquivos danificado. O SFC, então, repara arquivos que voltam a se corromper. Com **Check the file system first**, o agente executa `chkdsk C: /scan` antes do DISM. O comando encontra os erros da unidade e corrige o que pode com o Windows em funcionamento, sem reinicialização.

| Resultado do chkdsk | Status da etapa | Significado |
|---|---|---|
| `Healthy` (código de saída 0 ou 2) | Success | Nenhum erro no sistema de arquivos. |
| `Repaired` (código de saída 1) | Success | Erros encontrados e corrigidos. |
| `NeedsAttention` (qualquer outro código) | Warning | A unidade precisa de um reparo offline, ou a verificação não conseguiu terminar. |

O aviso diz o que fazer: `The file system of C: needs attention (exit code 3). Run 'chkdsk C: /spotfix' and restart; if it repeats, check the health of the disk.` O agente nunca agenda esse reparo offline e nunca reinicia o dispositivo. O DISM e o SFC rodam depois da verificação, seja qual for o resultado dela. A verificação precisa de NTFS e tem um limite de 60 minutos. Ela não roda no modo **Audit only**, porque pode alterar a unidade. A documentação da Microsoft descreve o comando em [chkdsk](https://learn.microsoft.com/windows-server/administration/windows-commands/chkdsk).

## Configurar no Intune

1. Abra o perfil em **Configuration settings** e vá até **Computer Configuration** > **WinAutoRepair** > **System repair (DISM and SFC)**.
2. Selecione **Enabled**.
3. Em **Repair source (optional):**, informe a origem, por exemplo `WIM:\\fileserver\images\24H2\install.wim:3`.
4. Marque **Use only the repair source (never Windows Update)** quando os dispositivos não tiverem acesso à internet ou não puderem usá-la para reparos.
5. Selecione **OK** e salve o perfil.

![Reparo do sistema com uma origem de reparo WIM em um compartilhamento de arquivos, com os modelos da versão 1.1](images/intune/10-repair.png)

O mesmo formulário no editor de Política de Grupo, com a opção que a versão 1.2 acrescenta:

![System repair no editor de Política de Grupo](images/screens/gpedit-repair.png)

## Cenários

### Redes sem acesso à internet

Os dispositivos alcançam um servidor de arquivos, mas não o Windows Update.

1. Copie o `install.wim` da mídia do Windows 11 da build que seus dispositivos executam para `\\fileserver\images\24H2\`.
2. Conceda acesso de leitura ao grupo **Domain Computers** no compartilhamento e na pasta. O agente roda como SYSTEM e acessa o compartilhamento com a conta de computador.
3. Defina **Repair source (optional):** como `WIM:\\fileserver\images\24H2\install.wim:3`, usando o índice da sua edição.
4. Marque **Use only the repair source (never Windows Update)**.

Dispositivos ingressados no Microsoft Entra não têm conta de computador no Active Directory e, por isso, não conseguem se autenticar no compartilhamento como SYSTEM. Para eles, use o Windows Update ou uma origem em uma unidade local, como `WIM:D:\Sources\install.wim:3`.

### Dispositivos que recebem atualizações do WSUS

Em dispositivos que recebem atualizações do WSUS, o DISM costuma falhar com `0x800F0954` ou `0x800F0907`, porque o WSUS não fornece conteúdo de reparo. Escolha uma das opções:

- Ative a política do Windows *Specify settings for optional component installation and component repair* com a opção *Download repair content and optional features directly from Windows Update instead of Windows Server Update Services (WSUS)*.
- Configure uma origem de reparo nesta política, como no cenário anterior.

### Duas builds do Windows no parque

Uma origem de reparo só atende dispositivos da mesma build. Crie um perfil por build, cada um com a própria origem, e atribua os perfis a grupos dinâmicos de dispositivos, como:

```text
(device.deviceOSVersion -startsWith "10.0.26100")
```

Dispositivos de uma build sem origem correspondente continuam usando o Windows Update.

### Dispositivos em que os arquivos de sistema voltam a se corromper

O histórico de alguns dispositivos mostra `SFC /scannow` com `Repaired` semana após semana. Coloque esses dispositivos em um grupo e atribua um perfil com **Check the file system first** marcada. Um resultado `NeedsAttention`, ou um sistema de arquivos reparado depois do outro, indica um disco que está falhando: planeje a troca antes que o dispositivo pare.

## O que aparece no dispositivo

Um reparo no log (componentes `DISM` e `SFC`; a verificação do sistema de arquivos usa `ChkDsk`):

```text
Running: dism.exe /Online /Cleanup-Image /RestoreHealth /Source:"WIM:\\fileserver\images\24H2\install.wim:3" /LimitAccess /NoRestart /English /LogPath:"C:\ProgramData\Microsoft\IntuneManagementExtension\Logs\WinAutoRepair-DISM.log" /LogLevel:3 (timeout 150 min)
DISM RestoreHealth: Success - Component store corruption found and repaired (see CBS.log). (14m51s)
Running: sfc.exe /scannow (timeout 120 min)
SFC: Success - Corrupt system files were found and repaired. (9m03s)
First pass result: Repaired. Running a verification pass.
Running: sfc.exe /scannow (timeout 120 min)
SFC: Success - No integrity violations found. (8m40s)
```

O resultado do DISM vem dos totais de corrupção que ele grava em `C:\Windows\Logs\CBS\CBS.log` durante a execução, porque o DISM imprime a mesma linha de sucesso, tenha encontrado algo ou não:

| Resultado do DISM | Status da etapa | Significado |
|---|---|---|
| `Healthy` | Success | Nenhuma corrupção detectada no repositório de componentes. |
| `Repaired` | Success | Corrupção encontrada e reparada. |
| `Unrepaired` | Warning | Corrupção encontrada; o DISM não reparou tudo. |
| `Completed` | Success | O DISM terminou com sucesso, mas o CBS.log não tinha totais de corrupção. |
| `NonRepairable` | Failed | O repositório de componentes não pode ser reparado. A etapa explica como reinstalar o Windows no lugar, o que mantém arquivos, aplicativos e configurações. |

Os resultados do SFC vêm da mensagem que o `sfc.exe` imprime, em qualquer idioma de exibição, e das linhas `[SR]` do CBS.log, que o agente também copia para `WinAutoRepair-SFC.log`:

| Resultado do SFC | Status da etapa | Significado |
|---|---|---|
| `NoViolations` | Success | Nenhuma violação de integridade encontrada. |
| `Repaired` | Success | Arquivos corrompidos encontrados e reparados. Uma segunda passagem é executada em seguida, a menos que uma reinicialização precise concluir o reparo. |
| `Unrepaired` | Failed | Alguns arquivos não puderam ser reparados. Uma segunda passagem é executada; se ela for bem-sucedida, a primeira passa a ser um aviso (Warning) com `Fixed by the second pass.` |
| `StoreCorrupt` | Warning | Nenhuma violação de integridade, mas os metadados do repositório de componentes estão corrompidos: o DISM precisa repará-lo primeiro. |
| `Busy` | Warning | Outra operação de manutenção ou de reparo estava em andamento, então o SFC não verificou os arquivos. |
| `PendingReboot` | Warning | Há um reparo do sistema pendente que exige reinicialização. |
| `Failed` | Failed | O SFC não conseguiu executar a operação solicitada. |
| `Unknown` | Warning | O SFC terminou com uma mensagem que o agente não reconhece. Ela nunca é tratada como sucesso. |

Um código de saída do DISM diferente de 0 faz a etapa falhar, com o código e, para códigos conhecidos, uma dica:

| Código | Dica no log |
|---|---|
| `0x800F0806` | Servicing operations are pending (CBS_E_PENDING): restart and run again. |
| `0x800F081F` | Repair source files not found: configure 'Repair source' (WIM/ESD of the same build) or allow Windows Update. |
| `0x800F0906` | Repair content could not be downloaded: check access to Windows Update or configure a local repair source. |
| `0x800F0907` | Download blocked by Group Policy/WSUS: enable 'Specify settings for optional component installation and component repair' or use a local repair source. |
| `0x800F0920` | Servicing stopped responding (CBS_E_HANG_DETECTED), usually on a slow or busy device: run again later. |
| `0x800F0922` | An installer failed during servicing (CBS_E_INSTALLERS_FAILED): check the free space of the system (EFI) partition and CBS.log. |
| `0x800F0950` | Repair source unavailable for this feature/build. |
| `0x800F0954` | WSUS blocked the download: allow repair content from Windows Update or use a local repair source. |
| `0x800F082F` | An exclusive servicing operation is pending (CBS_E_EXCLUSIVE_WOULD_MERGE): restart and run again. |
| `0x800F0830` | The image can no longer be serviced (CBS_E_IMAGE_UNSERVICEABLE). Reinstall this version of Windows in place: Settings > System > Recovery > Fix problems using Windows Update > Reinstall now. |
| `0x800F0831` | A package is missing from the component store (CBS_E_STORE_CORRUPTION). Configure 'Repair source' with an image of the exact build and run again. |
| `0x800F0982`, `0x800F0984`, `0x800F0986`, `0x800F0988`, `0x800F0991` | Um componente ou arquivo de uma atualização está ausente ou danificado (PSFX_E_...). Configure 'Repair source' with an image of the exact build and run again. |
| `0x80070005` | Access denied: the tool must run as SYSTEM or an elevated administrator. |
| `0x80070057` | Invalid parameter: check the repair source format (WIM:path:index or ESD:path:index). |
| `0x80070070` | The system drive is full: free some space and run again. |
| `0x80073712` | The component store is corrupt (ERROR_SXS_COMPONENT_STORE_CORRUPT). Reinstall this version of Windows in place: Settings > System > Recovery > Fix problems using Windows Update > Reinstall now. |
| `0x800736CC` | A component file does not match its hash (ERROR_SXS_FILE_HASH_MISMATCH). Configure 'Repair source' with an image of the exact build and run again. |

O código de saída `3010` do DISM não é uma falha: a etapa termina como aviso, com `Completed; a restart is required to finish.`

Quando há uma reinicialização pendente no início do reparo:

```text
A restart is pending (CBS, WindowsUpdate). DISM and SFC will run automatically after the next boot.
==== WinAutoRepair 1.2.0 maintenance started | reason: DeferredReboot | mode: RepairOnly ====
```

A primeira linha pertence ao ciclo original, que termina como aviso (Warning), com a etapa `System repair (DISM/SFC)` adiada. A segunda é o ciclo somente de reparo, cerca de 5 minutos após a próxima inicialização. Uma reinicialização é considerada pendente quando existe uma destas chaves: `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Component Based Servicing\RebootPending` (`CBS`) ou `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\WindowsUpdate\Auto Update\RebootRequired` (`WindowsUpdate`).

Quando o reparo deixa uma reinicialização pendente, o ciclo gera o evento 1004, o `status` mostra `Restart required : Yes` e o resumo traz `"rebootRequired": true`. O agente nunca reinicia o dispositivo; use sua própria política de reinicialização ou peça ao usuário que reinicie.

O log do próprio DISM é o `WinAutoRepair-DISM.log` (nível de log 3), na mesma pasta do log principal.

## Casos especiais e limites

- A origem de reparo e a opção **Use only the repair source** valem só para o `DISM /RestoreHealth`. O `/ScanHealth` no modo **Audit only** ou em rede limitada nunca as usa.
- O DISM pode rodar por até 150 minutos e cada passagem do SFC, por até 120 minutos. Ao atingir o limite, toda a árvore de processos da ferramenta é encerrada e a etapa falha com `Timed out after 150 minutes; process tree ended.`
- O DISM, o SFC e o chkdsk rodam ocultos, com prioridade abaixo do normal, dentro de um Job Object. Um desligamento durante o reparo os encerra de forma limpa; o ciclo é retomado após a inicialização e executa de novo a etapa que não terminou. Veja [Como funciona](pt-BR-Como-Funciona#pontos-de-controle-e-retomada).
- Um token de [Run maintenance now](pt-BR-Politica-Executar-Agora) com **Ignore the conditions for this run** ignora o adiamento por reinicialização pendente e a verificação de espaço livre.
- No modo **Disk cleanup only** não há reparo e esta política não tem efeito.

## Páginas relacionadas

- [Enable automatic maintenance](pt-BR-Politica-Manutencao-Automatica)
- [Power and network conditions](pt-BR-Politica-Energia-e-Rede)
- [Disk cleanup](pt-BR-Politica-Limpeza-de-Disco)
- [Solução de problemas](pt-BR-Solucao-de-Problemas)
