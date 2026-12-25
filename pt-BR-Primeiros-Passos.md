[English](Getting-Started) · **Português (Brasil)**

# Primeiros passos

Esta página leva um dispositivo de teste do zero até a primeira execução de manutenção. Você instala o agente manualmente, importa o modelo no Intune, habilita duas políticas e lê o resultado no dispositivo. Reserve cerca de 15 minutos, a maior parte gasta esperando a sincronização do Intune e os dois scans.

## Requisitos

| Item | Requisito |
|---|---|
| Windows | Windows 11, versão 24H2 (build 26100) ou posterior, 64 bits (x64). Confira com `winver` ou `[Environment]::OSVersion.Version` no PowerShell. |
| .NET Framework | 4.8 ou posterior. O Windows 11 24H2 inclui o 4.8.1. |
| Gerenciamento | Uma função do Intune que possa importar arquivos ADMX e criar perfis de configuração de dispositivo. Para a Política de Grupo, veja [Implantar com Política de Grupo (GPO)](pt-BR-Implantar-com-GPO). |
| Rede | Nada para a limpeza de disco. O `DISM /RestoreHealth` baixa o conteúdo de reparo do Windows Update, a menos que você defina uma origem de reparo local em [System repair](pt-BR-Politica-Reparo-do-Sistema). A autoatualização, quando habilitada, precisa de acesso HTTPS à origem dela. |
| Dispositivo de teste | Registrado no Intune, membro de um grupo de dispositivos que você consiga usar como destino e com uma conta de administrador local para os comandos abaixo. |

## Etapa 1: Baixar e conferir os arquivos

Baixe estes arquivos da versão mais recente:

- [WinAutoRepair.msi](https://github.com/sesantanajr/Intune-WinAutoRepair/releases/latest/download/WinAutoRepair.msi)
- [WinAutoRepair-ADMX.zip](https://github.com/sesantanajr/Intune-WinAutoRepair/releases/latest/download/WinAutoRepair-ADMX.zip)
- [SHA256SUMS.txt](https://github.com/sesantanajr/Intune-WinAutoRepair/releases/latest/download/SHA256SUMS.txt)

Compare os hashes antes de usar os arquivos:

```powershell
Get-FileHash .\WinAutoRepair.msi, .\WinAutoRepair-ADMX.zip -Algorithm SHA256 |
    ForEach-Object { '{0}  {1}' -f $_.Hash.ToLower(), (Split-Path $_.Path -Leaf) }
Get-Content .\SHA256SUMS.txt
```

Cada linha calculada precisa aparecer em `SHA256SUMS.txt`. Extraia o ZIP; ele contém `WinAutoRepair.admx` e `en-US\WinAutoRepair.adml`.

## Etapa 2: Instalar o agente no dispositivo de teste

Copie o `WinAutoRepair.msi` para o dispositivo de teste e execute o seguinte em uma janela elevada do PowerShell:

```powershell
$msi = Start-Process msiexec.exe -Wait -PassThru -ArgumentList @(
    '/i', "`"$PWD\WinAutoRepair.msi`"", '/qn', '/norestart', '/l*v', "`"$env:TEMP\WinAutoRepair-install.log`"")
$msi.ExitCode
```

O código de saída `0` indica que o agente foi instalado. O MSI copia o agente para `C:\Program Files\WinAutoRepair`, registra o serviço **WinAutoRepair Maintenance Agent** (LocalSystem, início automático atrasado, reinício após 60 segundos em caso de falha), registra a origem de eventos `WinAutoRepair` e inicia o serviço. Em uma build anterior à 26100, a instalação termina com o código de saída `1603` e o log do MSI contém *WinAutoRepair requires 64-bit Windows 11, version 24H2 (build 26100) or later.*

![O serviço WinAutoRepair Maintenance Agent no console Serviços e a entrada WinAutoRepair em Programas e Recursos](images/screens/services-msi.png)

Confira o serviço e o estado do agente:

```powershell
Get-Service WinAutoRepair
& "$env:ProgramFiles\WinAutoRepair\WinAutoRepair.exe" status
```

Enquanto nenhuma política chega, o `status` mostra `Automatic maintenance   : Standby (policy not enabled)`. O serviço está em execução, mas não faz nada no agendamento.

> [!NOTE]
> A instalação manual é só para este teste. Para o piloto e para o parque, implante o `WinAutoRepair.intunewin` como aplicativo Win32, conforme [Implantar com o Intune](pt-BR-Implantar-com-Intune). O script de detecção do aplicativo reporta este dispositivo de teste como já instalado.

## Etapa 3: Importar o modelo no Intune

1. No centro de administração do Intune, acesse **Devices** > **Configuration** > **Import ADMX** e selecione **Import**.
2. Em **ADMX file**, selecione `WinAutoRepair.admx`. Em **ADML file**, selecione `en-US\WinAutoRepair.adml`.
3. Selecione **Next** e depois **Create**.
4. Selecione **Refresh** até que o status de `WinAutoRepair.admx` seja **Available**.

![Página Import ADMX com o WinAutoRepair.admx listado](images/intune/01-import-admx.png)

## Etapa 4: Criar um perfil de teste

O perfil de teste executa um ciclo **Audit only**. O modo Audit only roda `DISM /ScanHealth`, `SFC /verifyonly` e uma estimativa do espaço que a limpeza liberaria. Ele não altera nada no dispositivo.

1. Acesse **Devices** > **Configuration** > **Create** > **New policy**.
2. Em **Platform**, selecione **Windows 10 and later**. Em **Profile type**, selecione **Templates**, depois **Imported Administrative templates**, e selecione **Create**.
3. Em **Basics**, informe um nome como `WinAutoRepair - Test` e selecione **Next**.
4. Em **Configuration settings**, abra **Computer Configuration** > **WinAutoRepair**.
5. Abra **Enable automatic maintenance**, selecione **Enabled**, defina **Operation mode** como **Audit only (report, change nothing)** e selecione **OK**.
6. Abra **Run maintenance now (on demand)**, selecione **Enabled**, informe `test-01` em **Run token (change it to run again)**, defina **Scope** como **Audit only (report, change nothing)** e selecione **OK**.
7. Em **Assignments**, adicione o grupo de dispositivos que contém o dispositivo de teste.
8. Em **Review + create**, selecione **Create**.

O token de execução inicia uma execução por dispositivo. O agendamento em si continua no padrão (quarta-feira às 02:00) e a primeira execução agendada acontece na próxima quarta-feira, nunca como uma recuperação imediata (catch-up).

## Etapa 5: Conferir o resultado no dispositivo

1. Sincronize o dispositivo: no próprio dispositivo, abra **Settings** > **Accounts** > **Access work or school**, selecione a conta corporativa e depois **Info** > **Sync**. Você também pode selecionar **Sync** na página do dispositivo no centro de administração do Intune.
2. Confira se a política chegou:

   ```powershell
   Get-ItemProperty HKLM:\SOFTWARE\Policies\WinAutoRepair, HKLM:\SOFTWARE\Policies\WinAutoRepair\OnDemand
   ```

   Você vê `Enabled : 1` e `OperationMode : 4` na primeira chave, e `RunToken : test-01` e `Scope : 4` na segunda.

3. O serviço monitora a chave de política e aplica uma mudança cerca de 10 segundos depois que o último valor foi gravado. Confira o `status` de novo:

   ```powershell
   & "$env:ProgramFiles\WinAutoRepair\WinAutoRepair.exe" status
   ```

   `Automatic maintenance` agora mostra `Enabled`, `Operation mode` mostra `AuditOnly` e, enquanto a execução está em andamento, `State` mostra `Running` com a etapa atual, por exemplo `Running (DISM_ScanHealth)`.

4. Acompanhe o log. Ele está no formato CMTrace; abra-o com o CMTrace (`C:\Windows\CCM\CMTrace.exe` em dispositivos com o cliente do Configuration Manager) ou leia as linhas brutas no PowerShell:

   ```powershell
   Get-Content "$env:ProgramData\Microsoft\IntuneManagementExtension\Logs\WinAutoRepair.log" -Tail 30 -Wait
   ```

   As linhas a procurar:

   ```text
   Maintenance enabled. The first run is the next occurrence: Weekly (Wed) at 02:00, random delay up to 30 min.
   ==== WinAutoRepair 1.2.0 maintenance started | reason: OnDemand | mode: AuditOnly ====
   Disk cleanup estimate (all profiles): Would free ...
   Running: dism.exe /Online /Cleanup-Image /ScanHealth /English /LogPath:"..." /LogLevel:3 (timeout 150 min)
   Running: sfc.exe /verifyonly (timeout 120 min)
   ==== Maintenance finished: Success | duration ... ====
   ```

5. Quando a execução terminar, leia o resultado:

   ```powershell
   & "$env:ProgramFiles\WinAutoRepair\WinAutoRepair.exe" history
   Get-Content "$env:ProgramData\Microsoft\IntuneManagementExtension\Logs\WinAutoRepair-Summary.json"
   Get-WinEvent -FilterHashtable @{ LogName = 'Application'; ProviderName = 'WinAutoRepair' } -MaxEvents 5 |
       Format-List TimeCreated, Id, Message
   ```

   O `history` lista as últimas 10 execuções, da mais nova para a mais antiga. O evento 1010 marca o início, e o evento 1000 (sucesso), 1001 (aviso) ou 1002 (falha) marca o fim. Uma auditoria que encontra corrupção termina com um aviso: o `DISM ScanHealth` reporta `Repairable` ou o `SFC /verifyonly` reporta violações de integridade. É esse o resultado que você procura em um dispositivo que precisa de reparo.

![WinAutoRepair.exe status em um dispositivo configurado](images/screens/console-status.png)

## Próximas etapas

1. Altere **Operation mode** para **Full: disk cleanup, then repair (DISM + SFC)** e volte **Run maintenance now (on demand)** para **Not configured**. Veja [Enable automatic maintenance](pt-BR-Politica-Manutencao-Automatica) e [Run maintenance now](pt-BR-Politica-Executar-Agora).
2. Escolha um agendamento que combine com seus dispositivos: [Maintenance schedule](pt-BR-Politica-Agendamento).
3. Implante o aplicativo Win32 e o perfil em um anel piloto: [Implantar com o Intune](pt-BR-Implantar-com-Intune).
4. Adicione relatórios de integridade com Remediations ou conformidade personalizada: [Logs, eventos e monitoramento](pt-BR-Logs-Eventos-e-Monitoramento).
