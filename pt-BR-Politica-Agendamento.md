[English](Policy-Maintenance-Schedule) · **Português (Brasil)**

# Agendamento da manutenção

Esta política define quando a manutenção agendada é executada: a frequência, o horário, um atraso aleatório que espalha o início pelo parque e se o dispositivo recupera uma execução perdida. Ela só vale enquanto [Enable automatic maintenance](pt-BR-Politica-Manutencao-Automatica) estiver habilitada.

## O que a política controla

- As ocorrências: diária, semanal, a cada duas semanas, mensal em uma data, mensal no N-ésimo dia da semana ou a cada N horas.
- O horário de início, no horário local do dispositivo.
- Um atraso aleatório por dispositivo, para que o parque não inicie o DISM e o SFC no mesmo minuto.
- Catch-up: se um dispositivo que estava desligado ou em suspensão no horário agendado executa assim que voltar.

## Onde encontrar

| Ferramenta | Caminho |
|---|---|
| Intune | **Devices** > **Configuration** > seu perfil de Modelos Administrativos importados > **Configuration settings** > **Computer Configuration** > **WinAutoRepair** > **Maintenance schedule** |
| Política de Grupo (GPO) | **Computer Configuration** > **Policies** > **Administrative Templates** > **WinAutoRepair** > **Maintenance schedule** |

Chave do Registro: `HKLM\SOFTWARE\Policies\WinAutoRepair\Schedule`

## Configurações

| Configuração | Valores permitidos | Padrão | Valor do Registro |
|---|---|---|---|
| Policy state | **Enabled**, **Disabled**, **Not configured** | Not configured | `Configured` (REG_DWORD): `1` Enabled, `0` Disabled |
| Frequency: | **Daily** (`1`)<br>**Weekly (on the checked days)** (`2`)<br>**Every two weeks (on the checked days)** (`3`)<br>**Monthly, on a day of the month** (`4`)<br>**Monthly, on the Nth checked weekday** (`5`)<br>**Every N hours** (`6`) | Weekly (`2`) | `Frequency` (REG_DWORD) |
| Hour (0-23, device local time): | 0 a 23 | `2` | `Hour` (REG_DWORD) |
| Minute (0-59): | 0 a 59 | `0` | `Minute` (REG_DWORD) |
| Days (Weekly, Every two weeks and Nth weekday): **Sunday**, **Monday**, **Tuesday**, **Wednesday**, **Thursday**, **Friday**, **Saturday** | marcada (`1`), desmarcada (`0`), uma caixa por dia | Wednesday marcada, as demais desmarcadas | `Sunday` ... `Saturday` (REG_DWORD, um valor por dia) |
| Day of the month (Monthly; 29-31 run on the last day in shorter months): | 1 a 31 | `15` | `DayOfMonth` (REG_DWORD) |
| Week of the month (Nth weekday): | **First** (`1`), **Second** (`2`), **Third** (`3`), **Fourth** (`4`), **Last** (`5`) | Third (`3`) | `MonthlyWeekOrdinal` (REG_DWORD) |
| Interval in hours (Every N hours, 1-168): | 1 a 168 | `24` | `IntervalHours` (REG_DWORD) |
| Random delay per device, in minutes (0-240, spreads the load): | 0 a 240 | `30` | `RandomJitterMinutes` (REG_DWORD) |
| Run as soon as possible if the device was off or asleep at the scheduled time | marcada (`1`), desmarcada (`0`) | marcada | `CatchUpIfMissed` (REG_DWORD) |

Um número fora do intervalo é ajustado ao limite mais próximo. Só os campos que pertencem à frequência selecionada são usados; os demais são ignorados.

## Enabled, Disabled e Not configured

**Enabled**: o agente usa os valores acima.

**Disabled** e **Not configured**: o agente usa os padrões, que são semanal, na quarta-feira às 02:00, com atraso aleatório de até 30 minutos e catch-up ligado.

Em qualquer estado, um agendamento novo ou alterado nunca dispara uma execução para uma ocorrência que já ficou no passado. O agente considera a ocorrência passada mais recente do novo agendamento como já coberta, e a primeira execução é a próxima ocorrência.

## Como funcionam as frequências

| Frequency | Executa em | Usa |
|---|---|---|
| Daily | Todos os dias, no horário definido. | Hour, Minute |
| Weekly (on the checked days) | Cada dia marcado. | Hour, Minute, Days |
| Every two weeks (on the checked days) | Cada dia marcado, em semanas alternadas. | Hour, Minute, Days |
| Monthly, on a day of the month | O dia definido. Os dias 29 a 31 rodam no último dia dos meses mais curtos. | Hour, Minute, Day of the month |
| Monthly, on the Nth checked weekday | A N-ésima ocorrência de cada dia marcado, por exemplo a terceira quarta-feira. **Last** é a última do mês. Com dois dias marcados, os dois rodam: a segunda segunda-feira e a segunda quinta-feira. | Hour, Minute, Days, Week of the month |
| Every N hours | A cada N horas, a partir de uma âncora na hora e no minuto definidos. | Hour, Minute, Interval in hours |

Detalhes que importam na prática:

- **Nenhum dia marcado.** Um agendamento semanal, a cada duas semanas ou pelo N-ésimo dia da semana, sem nenhum dia marcado, usa a quarta-feira.
- **As semanas alternadas são as mesmas em todos os dispositivos.** As semanas começam na segunda-feira e as semanas ativas são contadas a partir da segunda-feira 1º de janeiro de 2024. Por exemplo, a semana que começa na segunda-feira 14 de dezembro de 2026 é uma semana ativa, e a semana de 7 de dezembro não é.
- **Every N hours** tem âncora na hora e no minuto definidos em 1º de janeiro de 2024, no horário do dispositivo. Com 8 horas e 02:00, as execuções são às 02:00, 10:00 e 18:00 todos os dias. Um intervalo que não divide 24 desloca o horário de início de um dia para o outro.

## Atraso aleatório

Cada dispositivo soma a cada ocorrência um atraso entre 0 e o número de minutos definido. O atraso vem do nome do dispositivo e do horário da ocorrência, então os dispositivos se espalham pela janela e o mesmo dispositivo não começa sempre no mesmo minuto. `WinAutoRepair.exe status` mostra **Next run** já com o atraso somado.

Com **Every N hours**, o atraso é limitado à metade do intervalo, para que cada execução ainda comece antes de a próxima ficar pendente. Um intervalo de 2 horas com atraso de 240 minutos usa no máximo 60 minutos.

## Recuperação da execução perdida (catch-up)

Uma execução conta como no horário por 20 minutos depois do horário de início (horário agendado mais o atraso aleatório do dispositivo). Quando o agente vê a ocorrência depois desse prazo, porque o dispositivo estava desligado, em suspensão ou em hibernação, trata-se de uma recuperação (catch-up):

- Com **Run as soon as possible if the device was off or asleep at the scheduled time** marcada, a execução começa 5 minutos depois que o dispositivo inicializa ou volta da suspensão. Só a ocorrência perdida mais recente é executada, uma vez. Uma ocorrência com mais de 30 dias é ignorada.
- Desmarcada, a ocorrência perdida é ignorada e o dispositivo espera a próxima.

Uma execução que [espera o usuário](pt-BR-Politica-Esperar-o-Usuario) não foi perdida. Ela começa quando o dispositivo fica livre, mesmo com o catch-up desmarcado, e mantém o motivo `Scheduled`. O mesmo vale para uma execução que chegou na hora enquanto o agente estava ocupado com outra: os 20 minutos contam a partir do fim desse trabalho.

## Configurar no Intune

1. Abra o perfil em **Configuration settings** e vá até **Computer Configuration** > **WinAutoRepair** > **Maintenance schedule**.
2. Selecione **Enabled**.
3. Selecione **Frequency** e defina **Hour (0-23, device local time):** e **Minute (0-59):**.
4. Para Weekly, Every two weeks ou Nth weekday, marque os dias.
5. Defina o campo da sua frequência: **Day of the month**, **Week of the month (Nth weekday):** ou **Interval in hours**.
6. Defina **Random delay per device, in minutes (0-240, spreads the load):** e a caixa de seleção do catch-up.
7. Selecione **OK** e salve o perfil.

![Maintenance schedule, parte de cima do formulário: frequência, hora, minuto e dias](images/intune/06-schedule-1.png)

![Maintenance schedule, parte de baixo do formulário: dia do mês, semana do mês, intervalo, atraso aleatório e catch-up](images/intune/07-schedule-2.png)

No editor de Política de Grupo, o mesmo formulário tem esta aparência:

![Maintenance schedule no editor de Política de Grupo](images/screens/gpedit-schedule.png)

## Cenários comuns

### A semana seguinte ao Patch Tuesday

Execute a manutenção depois que as atualizações mensais forem instaladas, quando a limpeza tem restos de atualização para remover e o reparo trabalha sobre o novo repositório de componentes.

| Configuração | Valor |
|---|---|
| Frequency | Monthly, on the Nth checked weekday |
| Week of the month | Third |
| Days | somente Wednesday |
| Hour / Minute | 2 / 0 |
| Random delay | 60 |
| Catch-up | marcada |

A terceira quarta-feira sempre cai depois da segunda terça-feira: 16 de dezembro de 2026, 20 de janeiro de 2027, 17 de fevereiro de 2027.

### Notebooks desligados à noite

Notebooks que vão para casa na mochila perdem o horário das 02:00 todas as vezes e só executam como recuperação (catch-up), 5 minutos depois da primeira inicialização do dia. Mude o horário para um período em que eles estejam ligados e na dock:

| Configuração | Valor |
|---|---|
| Frequency | Weekly (on the checked days) |
| Days | Tuesday e Thursday |
| Hour / Minute | 12 / 30 |
| Random delay | 30 |
| Catch-up | marcada |

O DISM e o SFC rodam ocultos, com prioridade abaixo do normal, mas usam disco e CPU. Combine com **Require AC power** em [Power and network conditions](pt-BR-Politica-Energia-e-Rede), para que rodem com o notebook na tomada, e com [Wait until nobody is using the device](pt-BR-Politica-Esperar-o-Usuario), para que comecem quando a pessoa se afastar.

### Dispositivos compartilhados toda noite, nunca durante o dia

Dispositivos compartilhados ou de balcão ficam ligados à noite, e você não quer que uma recuperação (catch-up) comece enquanto um cliente está no balcão.

| Configuração | Valor |
|---|---|
| Frequency | Daily |
| Hour / Minute | 1 / 0 |
| Random delay | 240 |
| Catch-up | desmarcada |

Os dispositivos começam entre 01:00 e 05:00. Uma noite em que o dispositivo estava desligado é ignorada, e ele executa na noite seguinte.

## O que aparece no dispositivo

`WinAutoRepair.exe status` descreve o agendamento em uma linha e mostra a próxima execução com o atraso deste dispositivo:

```text
  Schedule                : Monthly (3rd Wed) at 02:00, random delay up to 60 min
  Next run                : 2026-12-16 02:41
  Last covered occurrence : 2026-11-18 02:00:00
```

As demais descrições seguem o mesmo padrão: `Daily at 01:00`, `Weekly (Tue, Thu) at 12:30`, `Every two weeks (Mon) at 01:00`, `Monthly (day 31 or the last day of the month) at 02:00`, `Monthly (last Fri) at 02:00`, `Every 8 h (anchor 02:00)`.

Linhas do log (componentes `Policy`, `Schedule` e `Engine`):

```text
Schedule changed: Monthly (3rd Wed) at 02:00, random delay up to 60 min.
==== WinAutoRepair 1.2.0 maintenance started | reason: CatchUp | mode: Full ====
Scheduled occurrence: 2026-12-16 02:00
Occurrence 2026-12-16 02:00 was missed and catch-up is off. Waiting for the next one.
Occurrence 2026-10-21 02:00 is older than 30 days. Skipped.
```

O motivo (`reason`) é `Scheduled` para uma execução no horário e `CatchUp` para uma execução depois que o dispositivo ficou desligado. Com o log detalhado, uma recuperação que espera o atraso pós-inicialização registra `Catch-up of 2026-12-16 02:00 waits for the post-boot delay (3m40s left).`

## Casos específicos e limites

- O agendamento é ignorado enquanto **Enable automatic maintenance** não estiver habilitada. [Run maintenance now](pt-BR-Politica-Executar-Agora) e `WinAutoRepair.exe trigger` não dependem dela.
- Uma execução adiada por [Power and network conditions](pt-BR-Politica-Energia-e-Rede) continua pendente. Com o catch-up desmarcado, um adiamento que passa de 20 minutos depois desse horário de início descarta a ocorrência.
- Alterar só a caixa de seleção do catch-up não zera o agendamento. Alterar qualquer outro campo zera, e a primeira execução é a próxima ocorrência.
- Os horários seguem o relógio e o fuso horário do dispositivo. Um dispositivo que muda de fuso horário executa no horário definido no novo fuso, e uma ocorrência que já foi executada não se repete nele.
- Quando o horário de verão pula o horário definido, a execução começa no horário deslocado: 02:30 vira 03:30. Quando o horário de verão repete o horário definido, a execução começa uma vez só, na segunda passagem.
- Se o relógio do dispositivo estava adiantado quando uma execução foi registrada, o agendamento continua pelo relógio corrigido depois que o dispositivo fica duas horas ligado com ele. O log mostra, então, `The device clock was ahead when the last run was recorded (2027-03-14). The schedule goes on from the current clock.`
- Um ciclo interrompido por uma reinicialização é retomado depois da próxima inicialização; ele não espera a próxima ocorrência. Veja [Como funciona](pt-BR-Como-Funciona#pontos-de-controle-e-retomada).

## Páginas relacionadas

- [Enable automatic maintenance](pt-BR-Politica-Manutencao-Automatica)
- [Power and network conditions](pt-BR-Politica-Energia-e-Rede)
- [Agent self-update](pt-BR-Politica-Autoatualizacao), que tem o próprio agendamento com os mesmos campos
- [Referência de políticas](pt-BR-Referencia-de-Politicas)
