[English](Policy-Reference) · **Português (Brasil)**

# Referência de políticas

Todas as configurações das dez políticas do WinAutoRepair em uma única tabela. Todos os valores são gravados em `HKLM\SOFTWARE\Policies\WinAutoRepair`; a coluna **Valor** informa a subchave e o nome do valor. Para saber o que cada configuração faz, siga o link no nome da política.

## Como os valores são lidos

- Caixas de seleção e o estado da política são REG_DWORD `1` (ativado) ou `0` (desativado). Listas suspensas e números são REG_DWORD. Texto é REG_SZ.
- Um número fora do intervalo é ajustado ao limite mais próximo. Um valor de tipo errado, ou ausente, volta ao padrão.
- O serviço monitora a chave da política e aplica uma alteração cerca de 10 segundos depois que o Intune ou a Política de Grupo (GPO) gravou o último valor; assim, ele nunca age com uma política gravada pela metade. Ele também lê a chave a cada 30 segundos.
- Nas políticas cujo valor de estado é `Configured`, **Disabled** e **Not configured** se comportam igual: valem os padrões. As demais ficam desativadas, a menos que estejam **Enabled**.
- As configurações marcadas com **1.2** precisam da versão 1.2 ou posterior do agente e dos modelos. Um agente mais antigo ignora essas configurações, e o agente 1.2 usa os padrões delas com modelos mais antigos.

## Configurações

| Política | Configuração | Valor | Tipo | Intervalo | Padrão |
|---|---|---|---|---|---|
| [Enable automatic maintenance](pt-BR-Politica-Manutencao-Automatica) | Estado da política | `Enabled` | REG_DWORD | 0, 1 | 0 |
| | Operation mode: | `OperationMode` | REG_DWORD | 1 Full, 2 Repair only, 3 Disk cleanup only, 4 Audit only | 1 |
| | Verbose logging (troubleshooting) | `VerboseLogging` | REG_DWORD | 0, 1 | 0 |
| [Maintenance schedule](pt-BR-Politica-Agendamento) | Estado da política (valor de estado `Configured`) | `Schedule\Configured` | REG_DWORD | 0, 1 | não definido |
| | Frequency: | `Schedule\Frequency` | REG_DWORD | 1 Daily, 2 Weekly, 3 Every two weeks, 4 Monthly on a day, 5 Monthly on the Nth weekday, 6 Every N hours | 2 |
| | Hour (0-23, device local time): | `Schedule\Hour` | REG_DWORD | 0-23 | 2 |
| | Minute (0-59): | `Schedule\Minute` | REG_DWORD | 0-59 | 0 |
| | Sunday ... Saturday | `Schedule\Sunday` ... `Schedule\Saturday` | REG_DWORD | 0, 1 | Wednesday 1, as demais 0 |
| | Day of the month (Monthly; 29-31 run on the last day in shorter months): | `Schedule\DayOfMonth` | REG_DWORD | 1-31 | 15 |
| | Week of the month (Nth weekday): | `Schedule\MonthlyWeekOrdinal` | REG_DWORD | 1 First, 2 Second, 3 Third, 4 Fourth, 5 Last | 3 |
| | Interval in hours (Every N hours, 1-168): | `Schedule\IntervalHours` | REG_DWORD | 1-168 | 24 |
| | Random delay per device, in minutes (0-240, spreads the load): | `Schedule\RandomJitterMinutes` | REG_DWORD | 0-240 | 30 |
| | Run as soon as possible if the device was off or asleep at the scheduled time | `Schedule\CatchUpIfMissed` | REG_DWORD | 0, 1 | 1 |
| [Run maintenance now (on demand)](pt-BR-Politica-Executar-Agora) | Estado da política | `OnDemand\Enabled` | REG_DWORD | 0, 1 | 0 |
| | Run token (change it to run again): | `OnDemand\RunToken` | REG_SZ | até 128 caracteres | vazio |
| | Scope: | `OnDemand\Scope` | REG_DWORD | 1 Full, 2 Repair only, 3 Disk cleanup only, 4 Audit only | 1 |
| | Ignore the conditions for this run (power, network, device in use) | `OnDemand\BypassSafeguards` | REG_DWORD | 0, 1 | 0 |
| [Power and network conditions](pt-BR-Politica-Energia-e-Rede) | Estado da política (valor de estado `Configured`) | `Safeguards\Configured` | REG_DWORD | 0, 1 | não definido |
| | Require AC power | `Safeguards\RequireAcPower` | REG_DWORD | 0, 1 | 0 |
| | Minimum battery charge on battery, % (0-100, 0 = no minimum): | `Safeguards\MinBatteryPercent` | REG_DWORD | 0-100 | 20 |
| | Pause while Battery Saver is on | `Safeguards\PauseOnBatterySaver` | REG_DWORD | 0, 1 | 0 |
| | Do not download repair files on metered networks | `Safeguards\SkipDismOnMeteredNetwork` | REG_DWORD | 0, 1 | 1 |
| | Keep the device awake during maintenance (on AC power) **1.2** | `Safeguards\KeepAwake` | REG_DWORD | 0, 1 | 1 |
| [Wait until nobody is using the device](pt-BR-Politica-Esperar-o-Usuario) **1.2** | Estado da política | `UserActivity\Enabled` | REG_DWORD | 0, 1 | 0 |
| | Longest wait, in hours (0-168, 0 = no limit): | `UserActivity\MaxWaitHours` | REG_DWORD | 0-168 | 24 |
| [System repair (DISM and SFC)](pt-BR-Politica-Reparo-do-Sistema) | Estado da política (valor de estado `Configured`) | `Repair\Configured` | REG_DWORD | 0, 1 | não definido |
| | Repair source (optional): | `Repair\RepairSource` | REG_SZ | até 1024 caracteres, `;` entre as origens | vazio |
| | Use only the repair source (never Windows Update) | `Repair\LimitAccess` | REG_DWORD | 0, 1 | 0 |
| | Check the file system first (chkdsk /scan on the system drive) **1.2** | `Repair\CheckFileSystem` | REG_DWORD | 0, 1 | 0 |
| [Disk cleanup](pt-BR-Politica-Limpeza-de-Disco) | Estado da política (valor de estado `Configured`) | `Cleanup\Configured` | REG_DWORD | 0, 1 | não definido |
| | Temporary files | `Cleanup\TempFiles` | REG_DWORD | 0, 1 | 1 |
| | Browser caches | `Cleanup\BrowserCaches` | REG_DWORD | 0, 1 | 1 |
| | Windows Update files and component store cleanup | `Cleanup\WindowsUpdateFiles` | REG_DWORD | 0, 1 | 1 |
| | Error reports, crash dumps and setup logs | `Cleanup\ErrorReportsAndLogs` | REG_DWORD | 0, 1 | 1 |
| | System caches (thumbnails, shaders, Defender history) | `Cleanup\SystemCaches` | REG_DWORD | 0, 1 | 1 |
| | Recycle Bin | `Cleanup\RecycleBin` | REG_DWORD | 0, 1 | 1 |
| | Recycle Bin: remove items deleted more than N days ago (0-365, 0 = all): | `Cleanup\RecycleBinMinAgeDays` | REG_DWORD | 0-365 | 30 |
| | Previous Windows installation (Windows.old; removes rollback) | `Cleanup\PreviousWindowsInstallation` | REG_DWORD | 0, 1 | 0 |
| | Old driver packages | `Cleanup\DriverPackages` | REG_DWORD | 0, 1 | 0 |
| | Reset base of the component store (updates can no longer be uninstalled) | `Cleanup\ResetBase` | REG_DWORD | 0, 1 | 0 |
| | Keep temporary, cache and log files newer than N days (0-30): | `Cleanup\MinFileAgeDays` | REG_DWORD | 0-30 | 2 |
| | Never clean these folders or files (full paths separated by ;): **1.2** | `Cleanup\ExcludedPaths` | REG_SZ | até 1024 caracteres, `;` entre os caminhos | vazio |
| [Clean up when disk space is low](pt-BR-Politica-Pouco-Espaco-em-Disco) **1.2** | Estado da política | `LowDiskSpace\Enabled` | REG_DWORD | 0, 1 | 0 |
| | Free space threshold on the system drive, in GB (1-500): | `LowDiskSpace\FreeSpaceThresholdGB` | REG_DWORD | 1-500 | 10 |
| | Minimum time between cleanups, in hours (1-720): | `LowDiskSpace\MinIntervalHours` | REG_DWORD | 1-720 | 24 |
| [Agent self-update](pt-BR-Politica-Autoatualizacao) | Estado da política | `SelfUpdate\Enabled` | REG_DWORD | 0, 1 | 0 |
| | Source (empty = official GitHub releases): | `SelfUpdate\Source` | REG_SZ | até 1024 caracteres | vazio |
| | Pin to version (empty = latest): | `SelfUpdate\TargetVersion` | REG_SZ | até 32 caracteres | vazio |
| | Signer certificate thumbprint (optional): | `SelfUpdate\SignerThumbprint` | REG_SZ | até 128 caracteres | vazio |
| | Frequency: | `SelfUpdate\Frequency` | REG_DWORD | 1-6, como em Maintenance schedule | 2 |
| | Hour (0-23, device local time): | `SelfUpdate\Hour` | REG_DWORD | 0-23 | 12 |
| | Minute (0-59): | `SelfUpdate\Minute` | REG_DWORD | 0-59 | 0 |
| | Sunday ... Saturday | `SelfUpdate\Sunday` ... `SelfUpdate\Saturday` | REG_DWORD | 0, 1 | Tuesday 1, as demais 0 |
| | Day of the month (Monthly; 29-31 run on the last day in shorter months): | `SelfUpdate\DayOfMonth` | REG_DWORD | 1-31 | 1 |
| | Week of the month (Nth weekday): | `SelfUpdate\MonthlyWeekOrdinal` | REG_DWORD | 1-5 | 2 |
| | Interval in hours (Every N hours, 1-168): | `SelfUpdate\IntervalHours` | REG_DWORD | 1-168 | 24 |
| | Random delay per device, in minutes (0-240, spreads the load): | `SelfUpdate\RandomJitterMinutes` | REG_DWORD | 0-240 | 120 |
| | Run as soon as possible if the device was off or asleep at the scheduled time | `SelfUpdate\CatchUpIfMissed` | REG_DWORD | 0, 1 | 1 |
| [Uninstall protection](pt-BR-Politica-Protecao-de-Desinstalacao) | Estado da política | `UninstallProtection\Enabled` | REG_DWORD | 0, 1 | 0 |
| | Uninstall password (or sha256:&lt;hex&gt;): | `UninstallProtection\Password` | REG_SZ | até 128 caracteres | vazio |

## Observações sobre valores específicos

- O `OperationMode` é lido mesmo quando a manutenção automática não está ativada, porque o `WinAutoRepair.exe trigger` usa esse valor.
- Os valores de `OnDemand`, `UserActivity`, `LowDiskSpace` e `SelfUpdate` só são lidos quando a respectiva política está ativada.
- Os modelos da versão 1.1 chamam o `BypassSafeguards` de *Ignore power and network conditions for this run*. O valor é o mesmo.
- O `TargetVersion` ignora um `v` inicial. O `SignerThumbprint` ignora os espaços, os dois-pontos e as marcas invisíveis que vêm junto com uma cópia da caixa de diálogo do certificado. O que sobra precisa ter 40 dígitos hexadecimais; com qualquer outra coisa, nenhuma atualização é aceita.
- O `Source` aceita um repositório do GitHub, um endereço `https://` ou uma pasta. Com qualquer outro texto, nenhuma atualização é aceita.
- O `ExcludedPaths` aceita caminhos locais completos, `*` e `?` dentro de um nome e variáveis de ambiente. Veja [Deixar pastas fora da limpeza](pt-BR-Politica-Limpeza-de-Disco#deixar-pastas-fora-da-limpeza).
- O `Password` tem os espaços das extremidades removidos. Um valor que começa com `sha256:` é comparado como hash.

## Ler a política efetiva em um dispositivo

`WinAutoRepair.exe policy` imprime a política como o agente a entende, depois de aplicar os padrões, o ajuste aos limites e a volta ao padrão para valores inválidos. `WinAutoRepair.exe policy --json` imprime a mesma informação em JSON. Nenhum dos dois imprime a senha de desinstalação. As configurações sem efeito, como uma política sob demanda sem token, aparecem no final em linhas `WARNING:`.

Para ver os valores brutos que o Intune ou a Política de Grupo gravou:

```powershell
Get-ChildItem HKLM:\SOFTWARE\Policies\WinAutoRepair -Recurse | ForEach-Object { $_.Name; $_ | Get-ItemProperty | Format-List }
```

A subchave `UninstallProtection` só pode ser lida por administradores enquanto a política está ativada.

## Páginas relacionadas

- [Implantar com o Intune](pt-BR-Implantar-com-Intune)
- [Implantar com Política de Grupo (GPO)](pt-BR-Implantar-com-GPO)
- [Linha de comando](pt-BR-Linha-de-Comando)
