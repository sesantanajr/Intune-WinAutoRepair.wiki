[English](Policy-Enable-Automatic-Maintenance) · **Português (Brasil)**

# Ativar a manutenção automática

Esta política liga a manutenção agendada e define o que cada ciclo faz. É a chave geral do agente: enquanto ela não for habilitada, o serviço fica instalado, mas não executa nada no agendamento.

## O que a política controla

- Se o agente executa a manutenção no agendamento definido em [Maintenance schedule](pt-BR-Politica-Agendamento), incluindo as execuções de recuperação (catch-up) depois que o dispositivo ficou desligado.
- O **operation mode** (modo de operação) das execuções agendadas, das execuções de recuperação e das execuções iniciadas com `WinAutoRepair.exe trigger`.
- O log detalhado, para solução de problemas.

| Operation mode | O que o ciclo faz |
|---|---|
| **Full** | Limpeza de disco primeiro, para que o reparo tenha espaço para trabalhar. Depois `DISM /Online /Cleanup-Image /RestoreHealth`, `SFC /scannow` (e uma segunda passagem do SFC quando necessário) e a limpeza do repositório de componentes, no máximo a cada 7 dias. |
| **Repair only** | DISM e SFC. Sem limpeza de disco e sem limpeza do repositório de componentes. |
| **Disk cleanup only** | Limpeza de disco e limpeza do repositório de componentes. Sem reparo com DISM ou SFC. |
| **Audit only** | Uma estimativa do que a limpeza liberaria, `DISM /ScanHealth` e `SFC /verifyonly`. Nada muda no dispositivo. |

**Full** e **Repair only** também verificam o sistema de arquivos antes do DISM quando a política [System repair](pt-BR-Politica-Reparo-do-Sistema) pede isso.

## Onde encontrar

| Ferramenta | Caminho |
|---|---|
| Intune | **Devices** > **Configuration** > seu perfil de Modelos Administrativos importados > **Configuration settings** > **Computer Configuration** > **WinAutoRepair** > **Enable automatic maintenance** |
| Política de Grupo (GPO) | **Computer Configuration** > **Policies** > **Administrative Templates** > **WinAutoRepair** > **Enable automatic maintenance** |

Chave do Registro: `HKLM\SOFTWARE\Policies\WinAutoRepair`

## Configurações

| Configuração | Valores permitidos | Padrão | Valor do Registro |
|---|---|---|---|
| Policy state | **Enabled**, **Disabled**, **Not configured** | Not configured | `Enabled` (REG_DWORD): `1` Enabled, `0` Disabled, ausente em Not configured |
| Operation mode: | **Full: disk cleanup, then repair (DISM + SFC)** (`1`)<br>**Repair only (DISM + SFC)** (`2`)<br>**Disk cleanup only** (`3`)<br>**Audit only (report, change nothing)** (`4`) | Full (`1`) | `OperationMode` (REG_DWORD) |
| Verbose logging (troubleshooting) | marcada (`1`), desmarcada (`0`) | desmarcada | `VerboseLogging` (REG_DWORD) |

## Enabled, Disabled e Not configured

**Enabled**: o agente executa no agendamento de [Maintenance schedule](pt-BR-Politica-Agendamento). Com essa política não configurada, ele executa toda quarta-feira às 02:00 (horário do dispositivo), com atraso aleatório de até 30 minutos por dispositivo, e recupera a execução perdida quando o dispositivo estava desligado ou em suspensão. A primeira execução é sempre a próxima ocorrência depois que a política chega: habilitar a política numa quinta-feira nunca dispara uma recuperação da quarta-feira que já passou.

**Disabled** e **Not configured** têm o mesmo efeito: nenhuma execução agendada e nenhuma execução de recuperação. O serviço continua funcionando para todo o resto:

- um novo token em [Run maintenance now](pt-BR-Politica-Executar-Agora);
- uma limpeza de [Clean up when disk space is low](pt-BR-Politica-Pouco-Espaco-em-Disco);
- `WinAutoRepair.exe trigger`, que então executa no modo **Full**, porque o valor do modo de operação é removido junto com a política;
- a retomada de um ciclo interrompido por uma reinicialização e o reparo que aguarda uma reinicialização pendente;
- [Agent self-update](pt-BR-Politica-Autoatualizacao) e [Uninstall protection](pt-BR-Politica-Protecao-de-Desinstalacao).

## Configurar no Intune

1. Abra o perfil e selecione **Configuration settings** (ou **Properties** > **Configuration settings** > **Edit**, em um perfil existente).
2. Vá até **Computer Configuration** > **WinAutoRepair** e abra **Enable automatic maintenance**.
3. Selecione **Enabled**.
4. Em **Operation mode**, selecione o modo. **Full** é a escolha certa para produção.
5. Deixe **Verbose logging (troubleshooting)** desmarcada, a menos que você esteja investigando um problema.
6. Selecione **OK** e salve o perfil.

![Enable automatic maintenance definida como Enabled, com Operation mode Full](images/intune/04-maintenance.png)

![A lista Operation mode: Full, Repair only, Disk cleanup only e Audit only](images/intune/05-maintenance-modes.png)

## Cenários comuns

### Auditar o piloto antes do primeiro reparo

Você quer saber quantos dispositivos têm corrupção no repositório de componentes, e quanto espaço a limpeza liberaria, antes de qualquer alteração.

1. No perfil do piloto, defina **Operation mode** como **Audit only (report, change nothing)**.
2. Aguarde uma execução agendada ou inicie uma com um token de [Run maintenance now](pt-BR-Politica-Executar-Agora).
3. Leia o `WinAutoRepair-Summary.json` ou a saída das Remediations: `DISM ScanHealth` com `Repairable`, `SFC /verifyonly` com `CorruptionFound` e a etapa `Disk cleanup estimate (all profiles)` com o espaço que seria liberado.
4. Mude o perfil para **Full**.

### Ativar o log detalhado em alguns dispositivos

O log detalhado grava no log cada linha da saída do DISM e do SFC, cada pasta limpa, os eventos de energia e os despertares do serviço. Ative em alguns dispositivos, não no parque inteiro.

1. Crie um grupo `WinAutoRepair - Troubleshooting` com os dispositivos afetados.
2. Duplique o perfil de produção, marque **Verbose logging (troubleshooting)** na cópia e atribua a cópia ao novo grupo.
3. Adicione o novo grupo em **Excluded groups** do perfil de produção, para que os dispositivos não recebam dois valores conflitantes.
4. Ao terminar, remova os dispositivos do grupo.

### Somente limpeza em dispositivos de laboratório restaurados com imagem

Dispositivos de salas de aula e de laboratório, restaurados com imagem a cada semestre, ganham pouco com o reparo, mas os discos enchem de perfis e caches. Defina **Operation mode** como **Disk cleanup only** em um perfil para esses dispositivos e combine com um agendamento diário em [Maintenance schedule](pt-BR-Politica-Agendamento).

## O que aparece no dispositivo

`WinAutoRepair.exe status` mostra a chave geral e o modo:

```text
  Automatic maintenance   : Enabled
  Operation mode          : Full
  Schedule                : Weekly (Wed) at 02:00, random delay up to 30 min
  Next run                : 2026-12-16 02:17
```

Sem a política, a primeira linha mostra `Standby (policy not enabled)`.

Quando a política chega ou muda, o log (componente `Policy`) registra:

```text
Maintenance enabled. The first run is the next occurrence: Weekly (Wed) at 02:00, random delay up to 30 min.
Policy applied (maintenance enabled, mode Full, schedule Weekly (Wed) at 02:00, random delay up to 30 min, cleanup [TempFiles, BrowserCaches, WindowsUpdateFiles, ErrorReportsAndLogs, SystemCaches, RecycleBin], wait for the user off, low disk space cleanup off, self-update off, uninstall protection off).
```

Cada ciclo começa e termina com estas linhas (componente `Engine`):

```text
==== WinAutoRepair 1.2.0 maintenance started | reason: Scheduled | mode: Full ====
==== Maintenance finished: Success | duration 21m07s ====
```

| ID do evento | Nível | Significado |
|---|---|---|
| 1010 | Information | Manutenção iniciada, com o motivo e o modo. |
| 1000 | Information | Manutenção concluída com `Success`. A mensagem lista cada etapa, o espaço liberado e o caminho do log. |
| 1001 | Warning | Manutenção concluída com `Warning`: uma etapa precisa de atenção ou foi adiada. |
| 1002 | Error | Manutenção concluída com `Failed`, ou um ciclo anterior não pôde ser concluído. |
| 1004 | Warning | É preciso reiniciar o dispositivo para concluir o reparo. O agente não reinicia o dispositivo. |

O log detalhado adiciona linhas que começam com `  > ` (saída das ferramentas, até 350 linhas por ferramenta) e linhas de limpeza por pasta, como `C:\Users\anna\AppData\Local\Temp\*: 1240 files, 312.4 MB, 3 in use/skipped`.

## Casos específicos e limites

- Só um ciclo roda por vez em um dispositivo. Um ciclo que começa enquanto outro está em execução registra `A maintenance cycle is already running on this device.` e termina.
- Mudar o modo não afeta um ciclo em andamento. Um ciclo retomado depois de uma reinicialização mantém o modo com o qual começou.
- Desabilitar a política não interrompe um ciclo que já começou; ela impede o próximo.
- **Audit only** também desliga [Clean up when disk space is low](pt-BR-Politica-Pouco-Espaco-em-Disco), porque nada pode mudar no dispositivo.
- `WinAutoRepair.exe run` em um console elevado se recusa a iniciar enquanto esta política não estiver habilitada, a menos que você adicione `--force`. Veja [Linha de comando](pt-BR-Linha-de-Comando).
- Um ciclo tem limite rígido de 480 minutos. Cada ferramenta tem seu próprio tempo limite; veja [Como funciona](pt-BR-Como-Funciona#tempos-limite-e-valores-fixos).
- O log é rotacionado em 5 MB e mantém quatro arquivos. O log detalhado em um parque inteiro enche esse espaço rapidamente.

## Páginas relacionadas

- [Maintenance schedule](pt-BR-Politica-Agendamento)
- [Run maintenance now](pt-BR-Politica-Executar-Agora)
- [Como funciona](pt-BR-Como-Funciona)
- [Logs, eventos e monitoramento](pt-BR-Logs-Eventos-e-Monitoramento)
