[English](Logs-Events-and-Monitoring) · **Português (Brasil)**

# Logs, eventos e monitoramento

O agente registra informações em quatro lugares: um log CMTrace ao lado dos logs da Intune Management Extension, o log de eventos Application do Windows, um resumo em JSON das últimas execuções e alguns valores no Registro. As remediações do Intune e a conformidade personalizada (custom compliance) leem o Registro, então você acompanha o parque de dispositivos sem precisar coletar arquivos.

## Arquivos de log

Todos os arquivos ficam em `C:\ProgramData\Microsoft\IntuneManagementExtension\Logs`. Essa pasta é incluída quando você coleta o diagnóstico de um dispositivo no Intune (**Devices** > selecione o dispositivo > **Collect diagnostics**), então os logs do WinAutoRepair vão junto.

| Arquivo | Conteúdo |
|---|---|
| `WinAutoRepair.log` | O log principal, em formato CMTrace. Cada execução, alteração de política, adiamento e verificação de autoatualização. |
| `WinAutoRepair-YYYYMMDD-HHMMSS.log` | Arquivos do log principal. O log é rotacionado aos 5 MB e os quatro arquivos mais recentes são mantidos. |
| `WinAutoRepair-DISM.log` | O log do próprio DISM nas últimas execuções (`/LogLevel:3`). Rotacionado para `WinAutoRepair-DISM.lo_` aos 10 MB. |
| `WinAutoRepair-SFC.log` | As linhas `[SR]` que o SFC gravou em `CBS.log` durante a última execução. Rotacionado para `WinAutoRepair-SFC.lo_` aos 10 MB. |
| `WinAutoRepair-Summary.json` | O resultado da última execução concluída e as últimas 10 execuções. Veja [JSON de resumo](#json-de-resumo). |
| `WinAutoRepair-SelfUpdate-msiexec.log` | O log detalhado do Windows Installer da última autoatualização. |

Os logs permanecem no dispositivo quando o agente é desinstalado.

## Ler o log com o CMTrace

Abra o `WinAutoRepair.log` com o CMTrace (`CMTrace.exe`, das ferramentas do cliente do Configuration Manager) ou com o **Support Center Log File Viewer**. Cada linha traz um horário, um componente, o contexto `SYSTEM` e uma severidade que o CMTrace destaca com cores: avisos em amarelo, erros em vermelho.

| Componente | Linhas sobre |
|---|---|
| `Service` | Início e parada do serviço, eventos de energia, wake-ups. |
| `Policy` | Alterações de política que o serviço identificou e avisos sobre configurações sem efeito. |
| `Engine` | Início e fim de cada ciclo, o resumo das etapas, o plano. |
| `Schedule` | Ocorrências perdidas, recuperação (catch-up) e o tempo de espera dela, um relógio do dispositivo que estava errado. |
| `Resilience`, `Checkpoint` | Ciclos interrompidos, retomada, pontos de controle. |
| `Safeguards` | Adiamentos por condições de energia e por causa de quem está usando o dispositivo. |
| `Cleanup`, `Cleanmgr` | O limpador nativo e os manipuladores da Limpeza de Disco. |
| `ChkDsk`, `DISM`, `SFC` | As ferramentas de reparo: linha de comando, resultado, duração. |
| `SelfUpdate` | Verificações de atualização, downloads, validação e instalação. |
| `Uninstall` | Verificações da proteção de desinstalação e hardening das chaves. |

Um ciclo completo tem esta aparência (uma linha por entrada, sem as colunas do CMTrace):

```text
==== WinAutoRepair 1.2.0 maintenance started | reason: Scheduled | mode: Full ====
Scheduled occurrence: 2026-12-09 02:00
Disk cleanup (all profiles): Freed 1.42 GB in 9184 files across 3 profile(s) (TempFiles 611.7 MB; BrowserCaches 488.3 MB; ErrorReportsAndLogs 196.4 MB; SystemCaches 84.6 MB; RecycleBin 71.4 MB); 41 in use/skipped. (52s)
Windows Disk Cleanup handlers: Success - Freed 87.9 MB (14 handlers). (1m48s)
Running: dism.exe /Online /Cleanup-Image /RestoreHealth /NoRestart /English /LogPath:"C:\ProgramData\Microsoft\IntuneManagementExtension\Logs\WinAutoRepair-DISM.log" /LogLevel:3 (timeout 150 min)
DISM RestoreHealth: Success - No component store corruption detected. (11m26s)
Running: sfc.exe /scannow (timeout 120 min)
SFC: Success - No integrity violations found. (7m58s)
Summary: Disk cleanup (all profiles)=Success (1.42 GB) | Windows Disk Cleanup handlers=Success (87.9 MB) | DISM RestoreHealth=Success/Healthy | SFC /scannow=Success/NoViolations
Total space freed: 1.51 GB
==== Maintenance finished: Success | duration 21m07s ====
```

Com o [log detalhado](pt-BR-Politica-Manutencao-Automatica) ativado, o log também contém a saída do DISM e do SFC, uma linha por pasta limpa e os wake-ups do serviço.

## Eventos

O agente grava no log **Application** com a origem **WinAutoRepair**.

| ID | Nível | Quando | A mensagem começa com |
|---|---|---|---|
| 1000 | Informações | Um ciclo terminou com `Success`. | `WinAutoRepair 1.2.0: maintenance finished - Success (reason: ...` seguido de uma linha por etapa, o espaço liberado e o caminho do log. |
| 1001 | Aviso | Um ciclo terminou com `Warning`, por exemplo uma limpeza depois da qual o [espaço em disco continua baixo](pt-BR-Politica-Pouco-Espaco-em-Disco). | `... maintenance finished - Warning ...` |
| 1002 | Erro | Um ciclo terminou com `Failed`, ou um ciclo anterior não pôde ser concluído e foi marcado como falho. | `... maintenance finished - Failed ...` ou `WinAutoRepair: the previous maintenance cycle was interrupted by restarts 3 times.` / `ended unexpectedly without a system restart.` |
| 1003 | Aviso | Um ciclo aguarda as condições de energia ou [o usuário](pt-BR-Politica-Esperar-o-Usuario). Registrado uma vez para cada novo motivo. | `WinAutoRepair: maintenance deferred - <reason>.` |
| 1004 | Aviso | Um ciclo deixou uma reinicialização pendente. | `WinAutoRepair: a restart is required to finish the repair. The agent never restarts the device; use your Intune restart policy or ask the user.` |
| 1010 | Informações | Um ciclo foi iniciado. | `WinAutoRepair 1.2.0: maintenance started (reason: Scheduled, mode: Full).` |
| 1011 | Aviso | Um desligamento ou a parada do serviço interrompeu um ciclo. | `WinAutoRepair: Shutdown or restart during '<step>'. Checkpoint saved (N step(s) done); the cycle resumes after the next boot.` |
| 1020 | Informações | O serviço foi iniciado. | `WinAutoRepair 1.2.0 service started (SYSTEM).` |
| 1021 | Informações | O agente foi desinstalado. | `WinAutoRepair 1.2.0 uninstalled (MSI).` |
| 1022 | Aviso | A proteção de desinstalação bloqueou uma remoção. | `WinAutoRepair: uninstall blocked by the 'Uninstall protection' policy (<why>).` |
| 1023 | Informações | Uma remoção foi autorizada com a senha. | `WinAutoRepair: uninstall authorized with the policy password.` |
| 1024 | Erro | Um erro inesperado encerrou o serviço. O Windows o inicia de novo depois de 60 segundos. | `WinAutoRepair 1.2.0: the service ended because of an unexpected error.`, seguido do erro e do ponto do código. |
| 1030 | Informações | `update --check` encontrou uma versão mais nova. | `WinAutoRepair: Update available: 1.2.0 -> <version> (...).` |
| 1031 | Informações | Uma autoatualização foi concluída. | `WinAutoRepair: Self-update completed: 1.2.0 -> <version>.` |
| 1032 | Informações | A instalação de uma autoatualização foi iniciada. | `WinAutoRepair: Installing <version> (...; SHA-256 verified). The service will be restarted by Windows Installer.` |
| 1033 | Aviso ou Erro | A verificação ou o download de uma atualização falhou após as novas tentativas (Aviso), inclusive porque a origem na política não é válida; ou a instalação falhou (Erro). | `WinAutoRepair: Failed to check/download the update: ...` ou `WinAutoRepair: Self-update to <version> failed (...)` |
| 1034 | Erro | Um pacote foi rejeitado por uma verificação de confiança. | `WinAutoRepair: Update package REJECTED: ...` |

Filtre os eventos no PowerShell:

```powershell
Get-WinEvent -FilterHashtable @{ LogName = 'Application'; ProviderName = 'WinAutoRepair' } -MaxEvents 20 |
    Format-Table TimeCreated, Id, LevelDisplayName, Message -Wrap
```

## JSON de resumo

O `WinAutoRepair-Summary.json` é reescrito ao final de cada execução concluída. Scripts e coletores de log podem lê-lo em vez de analisar o log.

```json
{
  "schemaVersion": "1.1",
  "generatedUtc": "2026-12-09T05:32:44.5173291Z",
  "computerName": "PC-0142",
  "osVersion": "10.0.26100.2894",
  "agentVersion": "1.2.0",
  "lastRun": {
    "startedUtc": "2026-12-09T05:11:37.0412688Z",
    "endedUtc": "2026-12-09T05:32:44.5173291Z",
    "durationSec": 1267,
    "durationFormatted": "21m07s",
    "reason": "Scheduled",
    "operationMode": "Full",
    "result": "Success",
    "summary": "Disk cleanup (all profiles)=Success (1.42 GB) | ...",
    "freedBytes": 1621350000,
    "freedFormatted": "1.51 GB",
    "rebootRequired": false,
    "steps": [
      {
        "stepId": "DISM_RestoreHealth",
        "name": "DISM RestoreHealth",
        "status": "Success",
        "exitCode": 0,
        "healthCode": "Healthy",
        "freedBytes": 0,
        "freedFormatted": "0 bytes",
        "rebootRequired": false,
        "durationSec": 686,
        "detail": "No component store corruption detected."
      }
    ]
  },
  "history": [ { "...": "the last 10 runs, newest first, with the same fields as history --json" } ],
  "status": { "...": "the same fields as status --json" }
}
```

| Campo | Valores |
|---|---|
| `lastRun.reason` | `Scheduled`, `CatchUp`, `OnDemand`, `ServiceTrigger`, `Manual`, `Resume`, `DeferredReboot` |
| `lastRun.operationMode` | `Full`, `RepairOnly`, `CleanupOnly`, `AuditOnly` |
| `lastRun.result` | `Success`, `Warning`, `Failed` |
| `steps[].stepId` | `FileCleanup`, `FileCleanup_Estimate`, `Cleanmgr`, `DISM_RestoreHealth`, `DISM_ScanHealth`, `SFC_Pass1`, `SFC_Pass2`, `SFC_VerifyOnly`, `CheckDisk`, `ComponentCleanup`, `RepairDeferred`, `DiskSpaceCheck`, `CycleTimeout` |
| `steps[].status` | `Success`, `Warning`, `Failed`, `Deferred`, `Skipped`, `Interrupted` |
| `steps[].healthCode` | DISM: `Healthy`, `Repaired`, `Unrepaired`, `Completed`, `Repairable`, `NonRepairable`. SFC: `NoViolations`, `Repaired`, `Unrepaired`, `CorruptionFound`, `StoreCorrupt`, `Busy`, `PendingReboot`, `Failed`, `Unknown`. chkdsk: `Healthy`, `Repaired`, `NeedsAttention`. Vazio nas outras etapas. |
| `history[]` | `startedUtc`, `endedUtc`, `reason`, `mode`, `result`, `freedBytes`, `restartRequired`, `summary`. Aqui, `reason` também pode ser `LowDiskSpace`, e `result` pode ser `Interrupted` ou `Cancelled`. |

Horários terminados em `Z` estão em UTC. `osVersion` é a versão do Windows com a revisão de build da atualização (major.minor.build.UBR), lida de `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion`. O bloco `status` contém os mesmos campos de `WinAutoRepair.exe status`, incluindo o estado da autoatualização no momento em que o arquivo foi gravado.

Um ciclo cancelado, interrompido ou em espera não reescreve o arquivo, e uma limpeza por [pouco espaço em disco](pt-BR-Politica-Pouco-Espaco-em-Disco) também não: `lastRun` é sempre a última manutenção. Em todos esses casos, o Registro guarda o estado mais recente.

## Estado no Registro

O agente mantém seu estado em `HKLM\SOFTWARE\WinAutoRepair`. Estes valores são úteis em scripts e são os que os scripts do Intune leem:

| Valor | Conteúdo |
|---|---|
| `Version` | A versão do agente. |
| `RunState` | `Idle`, `Running` ou `Interrupted`. |
| `LastRunResult` | `Success`, `Warning`, `Failed`, `Interrupted`, `Cancelled`. Ausente antes da primeira execução. |
| `LastRunSummary` | O resumo das etapas em uma linha. |
| `LastRunStartUtc`, `LastRunEndUtc`, `LastSuccessUtc` | Horários em UTC. |
| `LastRunRebootRequired` | `1` quando a última execução deixou uma reinicialização pendente. |
| `FirstStartUtc` | Quando o serviço foi iniciado pela primeira vez neste dispositivo. |
| `LastProcessedToken` | O último [token de execução sob demanda](pt-BR-Politica-Executar-Agora) que este dispositivo executou. |
| `LastCleanupUtc` | A última limpeza de disco de qualquer tipo, em UTC. |
| `RunHistory` | As últimas 10 execuções em JSON, com os mesmos dados do `history --json`. |

Trate o restante da chave como interno. Não grave nada nela.

## Remediações do Intune

A versão traz um script de detecção e um de remediação em `WinAutoRepair-IntuneScripts.zip`. Configure-os como descrito em [Implantar com o Intune](pt-BR-Implantar-com-Intune#adicionar-remediações-opcional).

O `Detect-WinAutoRepairHealth.ps1` grava uma linha que aparece na coluna **Pre-remediation detection output** do relatório de status do dispositivo:

```text
OK | v1.2.0 | Service=Running | Policy=On | State=Idle | Last=2026-12-09 02:11 Success | Disk cleanup (all profiles)=Success (1.42 GB) | ...
```

O dispositivo é reportado como **With issues** (código de saída 1) quando a linha começa com:

| Prefixo | Causa |
|---|---|
| `NOT INSTALLED` | O programa ou o serviço está ausente. |
| `SERVICE STOPPED` (ou outro estado) | O serviço não está em execução. |
| `LAST RUN FAILED`, `LAST RUN INTERRUPTED` | O último ciclo falhou ou foi marcado como interrompido após três reinicializações. |
| `NO SUCCESS IN 35 DAYS` | A manutenção automática está ativada e não houve nenhuma execução bem-sucedida em 35 dias. Antes do primeiro sucesso, os dias são contados a partir da primeira inicialização do serviço. |
| `ERROR` | O próprio script falhou; a mensagem vem a seguir. |

O `Remediate-WinAutoRepairHealth.ps1` configura o serviço para iniciar automaticamente, inicia o serviço e, quando a manutenção automática está ativada, executa `WinAutoRepair.exe trigger` para que um novo ciclo comece. Ele não reinstala um agente ausente; isso é tarefa do aplicativo Win32.

## Conformidade personalizada

O `Discover-WinAutoRepairCompliance.ps1` e o `WinAutoRepair-ComplianceRules.json` adicionam uma verificação de conformidade personalizada (custom compliance). O script retorna:

| Configuração | Tipo | Conforme quando |
|---|---|---|
| `AgentInstalled` | Boolean | `True`: `WinAutoRepair.exe` existe. |
| `ServiceRunning` | Boolean | `True`: o serviço está em execução. |
| `LastRunHealthy` | Boolean | `True`: o último resultado não é `Failed` nem `Interrupted`. |
| `DaysSinceLastSuccess` | Int64 | 35 ou menos. Antes do primeiro sucesso, a contagem parte da primeira inicialização do serviço; `999` quando nenhuma das duas datas é conhecida. |

O arquivo de regras tem textos de remediação voltados ao usuário em inglês e em português do Brasil. Atribua a política de conformidade somente aos dispositivos que têm a manutenção automática ativada. Caso contrário, o `DaysSinceLastSuccess` deixa os dispositivos em standby não conformes após 35 dias.

## Páginas relacionadas

- [Linha de comando](pt-BR-Linha-de-Comando)
- [Solução de problemas](pt-BR-Solucao-de-Problemas)
- [Implantar com o Intune](pt-BR-Implantar-com-Intune)
