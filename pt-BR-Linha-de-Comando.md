[English](Command-Line) · **Português (Brasil)**

# Linha de comando

`WinAutoRepair.exe` é o serviço e também a sua própria ferramenta de console. Use-o em um dispositivo para verificar o agente, ler a política efetiva, iniciar uma execução ou procurar uma atualização. Ele é instalado em `C:\Program Files\WinAutoRepair` e não está no `PATH`, então chame-o pelo caminho completo ou de dentro dessa pasta.

Abra um prompt elevado (PowerShell ou Prompt de Comando como administrador). `run`, `trigger` e `update` se recusam a funcionar sem elevação e retornam o código de saída 5.

## Comandos

| Comando | O que faz |
|---|---|
| `status [--json]` | Estado do serviço, agendamento, próxima execução, última execução, espaço livre, estado da autoatualização e caminhos dos logs. Executar `WinAutoRepair.exe` sem nenhum comando em um console faz o mesmo. |
| `history [--json]` | As últimas 10 execuções, com os resultados. |
| `policy [--json]` | A política efetiva lida de `HKLM\SOFTWARE\Policies\WinAutoRepair`, depois de aplicados os padrões e as verificações de intervalo, e avisos sobre configurações sem efeito. A senha de desinstalação nunca é exibida. |
| `trigger` | Pede ao serviço que inicie um ciclo agora, como SYSTEM. |
| `run [--force] [--audit \| --repair-only \| --cleanup-only] [--verbose]` | Executa um ciclo neste console. |
| `update [--check] [--json]` | Consulta a origem da atualização, baixa e valida o pacote, e nunca o instala. |
| `update --now` | Pede ao serviço que verifique, baixe, valide e instale agora. `--install` é aceito como sinônimo. |
| `version` | Exibe a versão instalada, por exemplo `1.2.0`. |
| `help` | Exibe a lista de comandos. |

As flags aceitam `--name`, `-name` ou `/name`. Mais dois comandos, `uninstall-check` e `cleanup-uninstall`, são chamados pelo MSI durante a remoção e não foram feitos para execução manual.

## status

```powershell
& 'C:\Program Files\WinAutoRepair\WinAutoRepair.exe' status
```

```text
WinAutoRepair Maintenance Agent v1.2.0
------------------------------------------------------------------------
  Service                 : WinAutoRepair (Running)
  Automatic maintenance   : Enabled
  Operation mode          : Full
  Schedule                : Weekly (Wed) at 02:00, random delay up to 30 min
  Next run                : 2026-12-16 02:19
  State                   : Idle
  Last run                : 2026-12-09 02:11:37 -> 2026-12-09 02:32:44
  Last reason             : Scheduled
  Last result             : Success
  Last summary            : Disk cleanup (all profiles)=Success (1.42 GB) | Windows Disk Cleanup handlers=Success (87.9 MB) | DISM RestoreHealth=Success/Healthy | SFC /scannow=Success/NoViolations
  Space freed             : 1.51 GB
  Restart required        : No
  Last success            : 2026-12-09 02:32:44
  Last covered occurrence : 2026-12-09 02:00:00
  Last policy sync        : 2026-12-11 09:14:05
  Deferred                : -
  Pending OS restart      : None
  Free space              : 86.32 GB
  Low disk space cleanup  : Below 10 GB free, at most every 24 h
  Last cleanup            : 2026-12-09 02:11:37
  Uninstall protection    : On
  Log (CMTrace)           : C:\ProgramData\Microsoft\IntuneManagementExtension\Logs\WinAutoRepair.log
  JSON summary            : C:\ProgramData\Microsoft\IntuneManagementExtension\Logs\WinAutoRepair-Summary.json
------------------------------------------------------------------------
  Self-update             : Disabled
  Last check              : - (-)
  Detail                  : -
```

O que cada linha significa:

| Linha | Significado |
|---|---|
| Automatic maintenance | `Enabled` ou `Standby (policy not enabled)`. Em standby, o serviço continua atendendo tokens de execução sob demanda, solicitações de `trigger` e autoatualizações. |
| Next run | O próximo início agendado neste dispositivo, já com o atraso aleatório somado. `-` em standby. |
| State | `Idle`, `Running` (com a etapa atual) ou `Interrupted` enquanto um ciclo aguarda para ser retomado após uma reinicialização. |
| Last reason | `Scheduled`, `CatchUp`, `OnDemand`, `ServiceTrigger`, `Manual` (um `run` no console), `Resume` ou `DeferredReboot`. Uma limpeza por pouco espaço em disco não aparece aqui; veja [history](#history). |
| Last result | `Success`, `Warning`, `Failed`, `Interrupted`, `Cancelled` ou `NeverRun`. |
| Last summary | Uma entrada por etapa: o status, mais o resultado do DISM ou do SFC ou o espaço liberado. |
| Last covered occurrence | A ocorrência agendada mais recente que o agente considera concluída ou ignorada. |
| Deferred | O horário e o motivo de um ciclo que aguarda as condições de energia ou [o usuário](pt-BR-Politica-Esperar-o-Usuario). `-` quando nada está aguardando. |
| Pending OS restart | `CBS` e `WindowsUpdate` quando o Windows tem uma reinicialização pendente. |
| Free space | O espaço livre na unidade do sistema. |
| Low disk space cleanup | O limite e o intervalo de [Clean up when disk space is low](pt-BR-Politica-Pouco-Espaco-em-Disco), ou `Off`. |
| Last cleanup | A última limpeza de disco de qualquer tipo. |
| Uninstall protection | `On`, `Off` ou, sem elevação, `Unknown (open an elevated prompt to see it)`. |

Com a autoatualização ativada, o segundo bloco mostra também a origem, o agendamento da atualização, a próxima verificação, a versão disponível e o motivo, se houver, de a atualização estar em espera. Veja [Agent self-update](pt-BR-Politica-Autoatualizacao#o-que-aparece-no-dispositivo).

`status --json` exibe os mesmos dados em JSON, com nomes em camelCase (`agentEnabled`, `nextScheduledRun`, `lastRunResult`, `systemDriveFree`, `selfUpdateLastCheck` e assim por diante), para uso em scripts.

## history

```powershell
& 'C:\Program Files\WinAutoRepair\WinAutoRepair.exe' history
```

```text
WinAutoRepair - last runs on this device, newest first (3)
------------------------------------------------------------------------
  2026-12-09 02:11  Success     21m07s    Scheduled, Full, 1.51 GB freed
      Disk cleanup (all profiles)=Success (1.42 GB) | Windows Disk Cleanup handlers=Success (87.9 MB) | DISM RestoreHealth=Success/Healthy | SFC /scannow=Success/NoViolations
  2026-12-04 15:02  Success     3m12s     LowDiskSpace, CleanupOnly, 14.20 GB freed
      Disk cleanup (all profiles)=Success (13.10 GB) | Windows Disk Cleanup handlers=Success (1.10 GB) | Free space on the system drive=Success/Enough
  2026-12-02 02:24  Success     38m16s    Scheduled, Full, 640.1 MB freed, restart required
      Disk cleanup (all profiles)=Success (611.7 MB) | Windows Disk Cleanup handlers=Success (28.4 MB) | DISM RestoreHealth=Success/Repaired | SFC /scannow=Success/Repaired
```

Cada execução mostra o início, o resultado, a duração, o motivo, o modo de operação e o espaço liberado e, em seguida, o resumo das etapas. Quando uma reinicialização precisa concluir o reparo, a linha termina com `, restart required`. A lista guarda as últimas 10 execuções, inclusive as que uma reinicialização ou o Ctrl+C encerrou e as limpezas por pouco espaço em disco. Um resumo com mais de 300 caracteres é cortado.

O `history` não precisa de elevação. O `history --json` exibe os campos `startedUtc`, `endedUtc`, `reason`, `mode`, `result`, `freedBytes`, `restartRequired` e `summary`, para uso em scripts.

## policy

```powershell
& 'C:\Program Files\WinAutoRepair\WinAutoRepair.exe' policy
```

A saída começa com `Effective policy - HKLM\SOFTWARE\Policies\WinAutoRepair` e lista cada configuração como o agente a aplica, incluindo os valores padrão das políticas que não estão configuradas. Compare essa saída com o perfil de configuração quando um dispositivo não se comportar como esperado. Para a proteção de desinstalação, ela mostra se a proteção está ativa, nunca a senha.

As configurações sem efeito aparecem no final, e as mesmas linhas vão para o log (componente `Policy`) quando a política muda:

```text
WARNING: "Run maintenance now" is enabled, but its run token is empty: nothing starts until it has one.
WARNING: "Disk cleanup": 'ScanJobs' is not a full local path, so it protects nothing.
```

Com `--json`, elas ficam no campo `warnings`.

## trigger

```powershell
& 'C:\Program Files\WinAutoRepair\WinAutoRepair.exe' trigger
```

```text
Maintenance cycle requested from the WinAutoRepair service (SYSTEM).
```

Em poucos segundos, o serviço inicia um ciclo com o modo de operação de [Enable automatic maintenance](pt-BR-Politica-Manutencao-Automatica) (**Full** quando essa política não está configurada). É uma execução normal como SYSTEM: as condições de energia e rede se aplicam, ela [espera o usuário](pt-BR-Politica-Esperar-o-Usuario) quando essa política está ativada, os manipuladores da Limpeza de Disco rodam e a execução é retomada após uma reinicialização. O motivo registrado é `ServiceTrigger`. Se o serviço estiver parado, `trigger` o inicia. A solicitação sobrevive a uma reinicialização do serviço, porque é gravada no Registro antes de o serviço ser sinalizado.

Use `trigger` nos seus próprios scripts e em ferramentas remotas. O [script de remediação](pt-BR-Implantar-com-Intune#adicionar-remediações-opcional) também o utiliza.

| Código de saída | Significado |
|---|---|
| 0 | A solicitação foi gravada e o serviço foi sinalizado. |
| 1 | Não foi possível sinalizar o serviço (a mensagem informa o motivo). |
| 5 | Sem elevação. |

## run

```powershell
& 'C:\Program Files\WinAutoRepair\WinAutoRepair.exe' run --audit --force
```

`run` executa o ciclo no console e exibe o log conforme ele avança, uma linha por entrada (`[02:11:40] [DISM] Running: dism.exe ...`). Avisos aparecem em amarelo e erros em vermelho.

| Opção | Efeito |
|---|---|
| (nenhuma) | Executa com o modo de operação da política. Recusa-se a iniciar quando [Enable automatic maintenance](pt-BR-Politica-Manutencao-Automatica) não está ativada: `The 'Enable automatic maintenance' policy is not enabled. Add --force to run anyway.` |
| `--force` | Executa mesmo quando essa política não está ativada e ignora as condições de energia e rede, o adiamento por reinicialização pendente e a verificação de espaço livre. Sem essa opção, uma execução que as condições de energia seguram termina com `Maintenance not started: <reason>. Add --force to run anyway.` |
| `--audit` | **Audit only**: DISM `/ScanHealth`, SFC `/verifyonly` e uma estimativa de limpeza. Não altera nada. |
| `--repair-only` | Somente DISM e SFC, com a verificação do sistema de arquivos quando [System repair](pt-BR-Politica-Reparo-do-Sistema) pede isso. |
| `--cleanup-only` | Somente a limpeza de disco. |
| `--verbose` | Log detalhado nesta execução. |

Só uma flag de modo vale por vez: `--audit` tem precedência sobre `--cleanup-only`, que tem precedência sobre `--repair-only`.

Uma execução no console sob uma conta de administrador pula os manipuladores da Limpeza de Disco do Windows (`cleanmgr.exe`), que rodam somente como SYSTEM. Para obter uma execução completa, use `trigger`. Pressione Ctrl+C para interromper uma execução no console: a ferramenta em andamento é encerrada, o ciclo é registrado como `Cancelled` e ele não é retomado depois.

Se um ciclo já estiver em execução, `run` registra `A maintenance cycle is already running on this device.` e retorna 0.

| Código de saída | Significado |
|---|---|
| 0 | O ciclo terminou com `Success` ou `Warning`, aguardou as condições de energia ou outro ciclo já estava em execução. |
| 1 | O ciclo terminou com `Failed`, ou a política não está ativada e `--force` não foi informado. |
| 5 | Sem elevação. |
| 1223 | Cancelado com Ctrl+C. |

## update

```powershell
& 'C:\Program Files\WinAutoRepair\WinAutoRepair.exe' update --check
```

```text
Installed version : 1.2.0
Source            : GitHub sesantanajr/Intune-WinAutoRepair (latest release)
Result            : UpToDate
Detail            : Agent is already on the latest version (1.2.0).
```

`update` e `update --check` leem a origem da política [Agent self-update](pt-BR-Politica-Autoatualizacao) (as versões oficiais do GitHub quando a política não está ativada), baixam o pacote quando há um mais novo, executam todas as verificações de integridade e de identidade e param aí. Eles não instalam e não esperam pelo agendamento da atualização, pelas condições de energia nem por uma rede não limitada. Use-os para testar uma origem ou uma fixação (pin) antes de atribuir a política.

| Código de saída | Significado |
|---|---|
| 0 | Atualizado. |
| 10 | Há uma versão mais nova disponível e ela passou nas verificações. O evento 1030 é registrado. |
| 1 | A verificação falhou ou o pacote foi rejeitado. `Detail` informa o motivo. |
| 5 | Sem elevação. |

`update --json` exibe o resultado em JSON.

`update --now` pede ao serviço que execute a atualização completa imediatamente, como SYSTEM: ele ignora o agendamento e as verificações de energia e rede, aguarda enquanto um ciclo de manutenção está em andamento e instala o pacote se ele for aprovado. Um ciclo que só aguarda as condições dele não segura a atualização. Também limpa o estado "skipped" (ignorada) de uma versão que falhou duas vezes. Acompanhe com `status` e com o log.

```text
Immediate update requested from the WinAutoRepair service. Follow it with 'WinAutoRepair.exe status' and the CMTrace log.
```

## Executar remotamente

Os comandos funcionam por meio do PowerShell remoting:

```powershell
Invoke-Command -ComputerName PC-0142 -ScriptBlock {
    & 'C:\Program Files\WinAutoRepair\WinAutoRepair.exe' status --json | ConvertFrom-Json |
        Select-Object lastRunResult, lastRunEnd, lastRunSummary
}
```

No acesso remoto, prefira `trigger` a `run`, para que o ciclo não dependa da sessão remota.

## Páginas relacionadas

- [Logs, eventos e monitoramento](pt-BR-Logs-Eventos-e-Monitoramento)
- [Solução de problemas](pt-BR-Solucao-de-Problemas)
- [Referência de políticas](pt-BR-Referencia-de-Politicas)
