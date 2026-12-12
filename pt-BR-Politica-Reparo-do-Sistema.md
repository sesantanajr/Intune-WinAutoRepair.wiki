[English](Policy-System-Repair) · **Português (Brasil)**

# Reparo do sistema (DISM e SFC)

Esta política define de onde o DISM obtém os arquivos necessários para reparar o repositório de componentes do Windows e se ele pode acessar o Windows Update. O reparo em si é executado em todo ciclo cujo modo o inclua (**Full** e **Repair only**), com ou sem esta política.

## O que a política controla

- Uma origem de reparo opcional: uma imagem do Windows ou uma pasta que o DISM usa no lugar do Windows Update ou antes dele.
- Se o DISM fica limitado a essa origem.

Todo reparo executa estas etapas, nesta ordem:

1. Se houver uma reinicialização pendente, o reparo é adiado e roda sozinho cerca de 5 minutos após a próxima inicialização.
2. Se a unidade do sistema tiver menos de 1 GB (1024 MB) livre, o reparo é interrompido com falha na etapa **Free space check**.
3. `DISM /Online /Cleanup-Image /RestoreHealth` repara o repositório de componentes (WinSxS). Em rede limitada e sem origem de reparo, ele executa `/ScanHealth` no lugar; veja [Power and network conditions](pt-BR-Politica-Energia-e-Rede).
4. `SFC /scannow` repara os arquivos protegidos do sistema a partir do repositório de componentes.
5. Uma segunda passagem de `SFC /scannow` é executada quando a primeira reparou arquivos ou não conseguiu reparar todos.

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

Cada origem vira um argumento `/Source:"..."` do DISM, e a caixa de seleção adiciona `/LimitAccess`. Formatos aceitos:

| Formato | Exemplo |
|---|---|
| Arquivo WIM e índice da imagem | `WIM:\\fileserver\images\24H2\install.wim:3` |
| Arquivo ESD e índice da imagem | `ESD:\\fileserver\images\24H2\install.esd:6` |
| Pasta Windows de uma imagem montada ou extraída | `\\fileserver\images\24H2\mount\Windows` |

A imagem precisa ser da mesma build e da mesma edição do Windows dos dispositivos. Para listar os índices de uma imagem, use `Get-WindowsImage -ImagePath \\fileserver\images\24H2\install.wim`.

## Enabled, Disabled e Not configured

**Enabled**: o DISM usa a origem de reparo. Sem marcar **Use only the repair source (never Windows Update)**, ele ainda pode recorrer ao Windows Update quando a origem não tem algum arquivo.

**Disabled** e **Not configured**: o DISM obtém o conteúdo de reparo do Windows Update, do WSUS ou da origem definida pela política do Windows *Specify settings for optional component installation and component repair* (**Computer Configuration** > **Administrative Templates** > **System**).

## Configurar no Intune

1. Abra o perfil em **Configuration settings** e vá até **Computer Configuration** > **WinAutoRepair** > **System repair (DISM and SFC)**.
2. Selecione **Enabled**.
3. Em **Repair source (optional):**, informe a origem, por exemplo `WIM:\\fileserver\images\24H2\install.wim:3`.
4. Marque **Use only the repair source (never Windows Update)** quando os dispositivos não tiverem acesso à internet ou não puderem usá-la para reparos.
5. Selecione **OK** e salve o perfil.

![Reparo do sistema com uma origem de reparo WIM em um compartilhamento de arquivos](images/intune/10-repair.png)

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

## O que aparece no dispositivo

Um reparo no log (componentes `DISM` e `SFC`):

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
| `NonRepairable` | Failed | O repositório de componentes não pode ser reparado. |

Os resultados do SFC vêm das linhas `[SR]` do CBS.log, que o agente também copia para `WinAutoRepair-SFC.log`:

| Resultado do SFC | Status da etapa | Significado |
|---|---|---|
| `NoViolations` | Success | Nenhuma violação de integridade encontrada. |
| `Repaired` | Success | Arquivos corrompidos encontrados e reparados. Uma segunda passagem é executada em seguida. |
| `Unrepaired` | Failed | Alguns arquivos não puderam ser reparados. Uma segunda passagem é executada; se ela for bem-sucedida, a primeira passa a ser um aviso (Warning) com `Fixed by the second pass.` |
| `PendingReboot` | Warning | Há um reparo do sistema pendente que exige reinicialização. |
| `Failed` | Failed | O SFC não conseguiu executar a operação solicitada. |

Um código de saída do DISM diferente de 0 faz a etapa falhar, com o código e, para códigos conhecidos, uma dica:

| Código | Dica no log |
|---|---|
| `0x800F081F` | Repair source files not found: configure 'Repair source' (WIM/ESD of the same build) or allow Windows Update. |
| `0x800F0906` | Repair content could not be downloaded: check access to Windows Update or configure a local repair source. |
| `0x800F0907` | Download blocked by Group Policy/WSUS: enable 'Specify settings for optional component installation and component repair' or use a local repair source. |
| `0x800F0950` | Repair source unavailable for this feature/build. |
| `0x800F0954` | WSUS blocked the download: allow repair content from Windows Update or use a local repair source. |
| `0x800F082F` | A restart is pending (CBS_E_SOURCE_MISSING_FROM_PSF). Restart and run again. |
| `0x800F0831` | A required package is missing from the store: use a repair source of the exact build. |
| `0x80070005` | Access denied: the tool must run as SYSTEM or an elevated administrator. |
| `0x80070057` | Invalid parameter: check the repair source format (WIM:path:index or ESD:path:index). |

O código de saída `3010` (ou `0xBC2`) do DISM não é uma falha: a etapa termina como aviso, com `Completed; a restart is required to finish.`

Quando há uma reinicialização pendente no início do reparo:

```text
A restart is pending (CBS, WindowsUpdate). DISM and SFC will run automatically after the next boot.
==== WinAutoRepair 1.1.0 maintenance started | reason: DeferredReboot | mode: RepairOnly ====
```

A primeira linha pertence ao ciclo original, que termina como aviso (Warning), com a etapa `System repair (DISM/SFC)` adiada. A segunda é o ciclo somente de reparo, cerca de 5 minutos após a próxima inicialização. Uma reinicialização é considerada pendente quando existe uma destas chaves: `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Component Based Servicing\RebootPending` (`CBS`) ou `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\WindowsUpdate\Auto Update\RebootRequired` (`WindowsUpdate`).

Quando o reparo deixa uma reinicialização pendente, o ciclo gera o evento 1004, o `status` mostra `Restart required : Yes` e o resumo traz `"rebootRequired": true`. O agente nunca reinicia o dispositivo; use sua própria política de reinicialização ou peça ao usuário que reinicie.

O log do próprio DISM é o `WinAutoRepair-DISM.log` (nível de log 3), na mesma pasta do log principal.

## Casos especiais e limites

- A origem de reparo e a opção **Use only the repair source** valem só para o `DISM /RestoreHealth`. O `/ScanHealth` no modo **Audit only** ou em rede limitada nunca as usa.
- O DISM pode rodar por até 150 minutos e cada passagem do SFC, por até 120 minutos. Ao atingir o limite, toda a árvore de processos da ferramenta é encerrada e a etapa falha com `Timed out after 150 minutes; process tree ended.`
- O DISM e o SFC rodam ocultos, com prioridade abaixo do normal, dentro de um Job Object. Um desligamento durante o reparo os encerra de forma limpa; o ciclo é retomado após a inicialização e executa de novo a etapa que não terminou. Veja [Como funciona](pt-BR-Como-Funciona#pontos-de-controle-e-retomada).
- Um token de [Run maintenance now](pt-BR-Politica-Executar-Agora) com **Ignore power and network conditions for this run** ignora o adiamento por reinicialização pendente e a verificação de espaço livre.
- No modo **Disk cleanup only** não há reparo e esta política não tem efeito.

## Páginas relacionadas

- [Enable automatic maintenance](pt-BR-Politica-Manutencao-Automatica)
- [Power and network conditions](pt-BR-Politica-Energia-e-Rede)
- [Disk cleanup](pt-BR-Politica-Limpeza-de-Disco)
- [Solução de problemas](pt-BR-Solucao-de-Problemas)
