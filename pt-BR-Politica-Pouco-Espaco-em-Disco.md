[English](Policy-Low-Disk-Space) · **Português (Brasil)**

# Limpar quando há pouco espaço em disco

Esta política inicia uma limpeza de disco fora do agendamento quando a unidade do sistema está ficando sem espaço. Um dispositivo que enche na quinta-feira não precisa esperar a manutenção da próxima quarta. Ela precisa da versão 1.2 ou posterior do agente e dos modelos. No Intune e no editor de Política de Grupo, o nome dela é **Clean up when disk space is low**.

## O que a política controla

- O espaço livre na unidade do sistema abaixo do qual uma limpeza começa.
- O tempo mínimo entre duas limpezas, para que uma unidade que continua cheia não seja limpa sem parar.

A limpeza remove os grupos marcados em [Disk cleanup](pt-BR-Politica-Limpeza-de-Disco), ou os padrões dela. Nunca executa reparos com o DISM ou o SFC. A política funciona mesmo quando [Enable automatic maintenance](pt-BR-Politica-Manutencao-Automatica) não está habilitada.

## Onde encontrar

| Ferramenta | Caminho |
|---|---|
| Intune | **Devices** > **Configuration** > seu perfil de Modelos Administrativos importados > **Configuration settings** > **Computer Configuration** > **WinAutoRepair** > **Clean up when disk space is low** |
| Política de Grupo (GPO) | **Computer Configuration** > **Policies** > **Administrative Templates** > **WinAutoRepair** > **Clean up when disk space is low** |

Chave do Registro: `HKLM\SOFTWARE\Policies\WinAutoRepair\LowDiskSpace`

Se a política não aparece na lista, o console ainda está com os modelos da versão 1.1. Veja [Atualizar os modelos](pt-BR-Implantar-com-Intune#atualizar-os-modelos) para o Intune ou [Adicionar os modelos ao Repositório Central](pt-BR-Implantar-com-GPO#adicionar-os-modelos-ao-repositório-central) para a Política de Grupo.

## Configurações

| Configuração | Valores permitidos | Padrão | Valor do Registro |
|---|---|---|---|
| Policy state | **Enabled**, **Disabled**, **Not configured** | Not configured | `Enabled` (REG_DWORD): `1` Enabled, `0` Disabled |
| Free space threshold on the system drive, in GB (1-500): | 1 a 500 | `10` | `FreeSpaceThresholdGB` (REG_DWORD) |
| Minimum time between cleanups, in hours (1-720): | 1 a 720 | `24` | `MinIntervalHours` (REG_DWORD) |

## Enabled, Disabled e Not configured

**Enabled**: o serviço olha o espaço livre a cada 30 segundos, aproximadamente. Uma limpeza começa quando tudo isto é verdade:

1. O espaço livre está abaixo do limite.
2. O tempo mínimo já passou desde a última limpeza de qualquer tipo, inclusive a de uma manutenção. Outra limpeza logo em seguida não encontraria nada.
3. O dispositivo foi iniciado ou acordou há pelo menos 5 minutos.
4. [Power and network conditions](pt-BR-Politica-Energia-e-Rede) e [Wait until nobody is using the device](pt-BR-Politica-Esperar-o-Usuario) permitem uma execução.

Um ciclo que chegou na hora pelo agendamento, um token sob demanda ou um `trigger` vem primeiro.

**Disabled** e **Not configured**: a limpeza de disco roda só como parte da manutenção.

A política não faz nada enquanto o modo de operação é **Audit only**, nem quando todos os grupos estão desmarcados em **Disk cleanup**. O agente avisa no log e em `WinAutoRepair.exe policy`.

### O que é executado

A limpeza tem as mesmas três partes de uma execução **Disk cleanup only**: o limpador nativo, os manipuladores da Limpeza de Disco do Windows e, no máximo uma vez a cada 7 dias, a limpeza do repositório de componentes. No fim, o agente mede o espaço livre de novo. Se ele continua abaixo do limite, outra coisa está ocupando o espaço: a execução termina como aviso, com o evento 1001, uma vez por limpeza.

### O que os scripts do Intune enxergam

Essa limpeza não conta como manutenção. Ela nunca altera o último resultado, o último sucesso nem o `WinAutoRepair-Summary.json`; assim, não consegue esconder um reparo que falhou dos scripts de Remediations e de conformidade. Ela aparece no log, no log de eventos e em `WinAutoRepair.exe history`.

## Configurar no Intune

1. Abra o perfil em **Configuration settings** e vá até **Computer Configuration** > **WinAutoRepair** > **Clean up when disk space is low**.
2. Selecione **Enabled**.
3. Defina **Free space threshold on the system drive, in GB (1-500):** e **Minimum time between cleanups, in hours (1-720):**.
4. Selecione **OK** e salve o perfil.

O mesmo formulário no editor de Política de Grupo:

![Clean up when disk space is low no editor de Política de Grupo](images/screens/gpedit-lowdiskspace.png)

## Cenários comuns

### Espaço para a próxima atualização de recursos

Atualizações de recursos precisam de espaço livre e falham em dispositivos quase cheios. Mantenha uma reserva em todo o parque:

| Configuração | Valor |
|---|---|
| Free space threshold on the system drive, in GB | `20` |
| Minimum time between cleanups, in hours | `24` |

### Notebooks com unidades de 128 GB

Essas unidades ficam perto do limite a maior parte do tempo. Um limite alto iniciaria uma limpeza sem resultado todos os dias; por isso, use um limite baixo e um intervalo maior:

| Configuração | Valor |
|---|---|
| Free space threshold on the system drive, in GB | `5` |
| Minimum time between cleanups, in hours | `72` |

Reduza também a retenção em [Disk cleanup](pt-BR-Politica-Limpeza-de-Disco) para os mesmos dispositivos: Lixeira em `7` dias e idade mínima dos arquivos em `1` dia.

### Encontrar os dispositivos que a limpeza não resolve

Um dispositivo que gera o evento 1001 com o motivo `LowDiskSpace` repetidas vezes está cheio por outro motivo: arquivos grandes do usuário, uma máquina virtual, um banco de dados. Colete esse evento no seu monitoramento e veja esses casos com o usuário.

## O que aparece no dispositivo

O log de uma limpeza que não foi suficiente:

```text
==== WinAutoRepair 1.2.0 maintenance started | reason: LowDiskSpace | mode: CleanupOnly ====
Disk cleanup (all profiles): Freed 1.42 GB in 9184 files across 3 profile(s) (...); 41 in use/skipped. (52s)
Windows Disk Cleanup handlers: Success - Freed 87.9 MB (14 handlers). (1m48s)
Free space on the system drive: 8.00 GB free after the cleanup; the threshold is 10 GB. Something else is using the space.
==== Maintenance finished: Warning | duration 2m44s ====
```

`WinAutoRepair.exe status`:

```text
  Free space              : 8.00 GB
  Low disk space cleanup  : Below 10 GB free, at most every 24 h
  Last cleanup            : 2026-12-10 15:02:11
```

| ID do evento | Nível | Significado |
|---|---|---|
| 1010 | Information | A limpeza começou, com o motivo `LowDiskSpace`. |
| 1000 | Information | A limpeza terminou, e o espaço livre está acima do limite. |
| 1001 | Warning | O espaço livre continua abaixo do limite, ou uma etapa terminou com aviso. |
| 1002 | Error | Uma etapa da limpeza falhou. |

## Casos específicos e limites

- Só a unidade do sistema conta. As Lixeiras das outras unidades fixas também são limpas, como em toda limpeza.
- Uma limpeza cortada por um desligamento ou pela parada do serviço não é retomada como uma manutenção. Ela começa de novo se ainda houver pouco espaço.
- Se o dispositivo cair durante a limpeza, sem um desligamento normal, a próxima limpeza espera o tempo mínimo; assim, ela nunca derruba o dispositivo repetidas vezes.
- **Previous Windows installation** e **Old driver packages** só são removidos quando estão marcados em [Disk cleanup](pt-BR-Politica-Limpeza-de-Disco). O pouco espaço nunca liga esses grupos.
- Os arquivos do próprio usuário nunca são removidos, por mais cheia que a unidade esteja.

## Páginas relacionadas

- [Disk cleanup](pt-BR-Politica-Limpeza-de-Disco)
- [Wait until nobody is using the device](pt-BR-Politica-Esperar-o-Usuario)
- [Logs, eventos e monitoramento](pt-BR-Logs-Eventos-e-Monitoramento)
- [Linha de comando](pt-BR-Linha-de-Comando#history)
