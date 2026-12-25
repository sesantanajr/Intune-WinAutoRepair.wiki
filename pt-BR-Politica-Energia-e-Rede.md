[English](Policy-Power-and-Network-Conditions) · **Português (Brasil)**

# Condições de energia e rede

Esta política define as condições que um notebook ou tablet precisa cumprir antes de a manutenção ou uma autoatualização agendada começar: alimentação pela tomada, carga mínima da bateria, Economia de bateria (Battery Saver) e o que o reparo pode baixar em uma rede limitada. Ela também mantém o dispositivo acordado enquanto a manutenção roda na tomada. Dispositivos sem bateria sempre cumprem as condições de energia.

## O que a política controla

- Se uma execução espera o carregador.
- A carga mínima da bateria para uma execução na bateria.
- Se uma execução espera enquanto a Economia de bateria está ativada.
- Se o DISM pode baixar conteúdo de reparo em uma conexão limitada.
- Se o Windows pode entrar em suspensão sozinho enquanto a manutenção roda na tomada.

As verificações valem para toda execução de manutenção que não as ignora: execuções agendadas, execuções de recuperação (catch-up), tokens de [Run maintenance now](pt-BR-Politica-Executar-Agora), `WinAutoRepair.exe trigger`, um ciclo retomado e um reparo que esperou uma reinicialização. Só um token com **Ignore the conditions for this run** e o `WinAutoRepair.exe run --force` pulam essas verificações. Para segurar uma execução enquanto as pessoas trabalham, veja [Wait until nobody is using the device](pt-BR-Politica-Esperar-o-Usuario).

## Onde encontrar

| Ferramenta | Caminho |
|---|---|
| Intune | **Devices** > **Configuration** > seu perfil de Modelos Administrativos importados > **Configuration settings** > **Computer Configuration** > **WinAutoRepair** > **Power and network conditions** |
| Política de Grupo (GPO) | **Computer Configuration** > **Policies** > **Administrative Templates** > **WinAutoRepair** > **Power and network conditions** |

Chave do Registro: `HKLM\SOFTWARE\Policies\WinAutoRepair\Safeguards`

## Configurações

| Configuração | Valores permitidos | Padrão | Valor do Registro |
|---|---|---|---|
| Policy state | **Enabled**, **Disabled**, **Not configured** | Not configured | `Configured` (REG_DWORD): `1` Enabled, `0` Disabled |
| Require AC power | marcada (`1`), desmarcada (`0`) | desmarcada | `RequireAcPower` (REG_DWORD) |
| Minimum battery charge on battery, % (0-100, 0 = no minimum): | 0 a 100 | `20` | `MinBatteryPercent` (REG_DWORD) |
| Pause while Battery Saver is on | marcada (`1`), desmarcada (`0`) | desmarcada | `PauseOnBatterySaver` (REG_DWORD) |
| Do not download repair files on metered networks | marcada (`1`), desmarcada (`0`) | marcada | `SkipDismOnMeteredNetwork` (REG_DWORD) |
| Keep the device awake during maintenance (on AC power) | marcada (`1`), desmarcada (`0`) | marcada | `KeepAwake` (REG_DWORD) |

**Keep the device awake during maintenance (on AC power)** precisa da versão 1.2 ou posterior do agente e dos modelos.

## Enabled, Disabled e Not configured

**Enabled**: o agente usa os valores acima.

**Disabled** e **Not configured**: valem os padrões. Um dispositivo na bateria executa quando a carga é de pelo menos 20%, não espera pela Economia de bateria e, em uma rede limitada, o DISM só faz a verificação. Enquanto a manutenção roda na tomada, o dispositivo fica acordado.

### Como funcionam as verificações de energia

As verificações de energia rodam quando um ciclo está prestes a começar, e só quando o dispositivo tem bateria e está funcionando com ela. Na tomada, ou em um dispositivo sem bateria (a maioria dos desktops e das máquinas virtuais), o ciclo começa. Quando o Windows informa o estado da bateria como desconhecido, o dispositivo é tratado como se não tivesse bateria.

Na bateria, o agente confere nesta ordem e adia a execução na primeira condição que falhar:

1. **Require AC power** marcada: a execução espera o carregador.
2. **Pause while Battery Saver is on** marcada e a Economia de bateria (Battery Saver, Energy Saver) ativada: a execução espera.
3. A carga está abaixo de **Minimum battery charge**: a execução espera. `0` desativa essa verificação.

Uma execução adiada continua pendente. Conectar o carregador, ou qualquer outra mudança de energia, acorda o serviço na hora; caso contrário, ele verifica de novo a cada 30 segundos.

### Como funciona a verificação de rede limitada

O Windows decide se uma conexão é limitada: conexões de celular e redes Wi-Fi ou Ethernet que o usuário ou um administrador marcou como limitadas. O agente lê o mesmo custo de conexão que o Windows Update usa. Com **Do not download repair files on metered networks** marcada, em uma conexão assim:

- O DISM executa `/ScanHealth` em vez de `/RestoreHealth`, então não baixa nada. Se a verificação encontra corrupção reparável, a etapa termina como aviso e o reparo completo acontece no próximo ciclo, em uma rede sem limite.
- A limpeza de disco e o SFC continuam rodando. O SFC repara a partir do repositório de componentes local.
- Uma origem de reparo definida em [System repair](pt-BR-Politica-Reparo-do-Sistema) cancela a regra: o DISM executa `/RestoreHealth` com essa origem.

### Como o dispositivo fica acordado

Um notebook que entra em suspensão depois de 15 minutos sem uso cortaria a maioria das execuções noturnas no meio do DISM. Com **Keep the device awake during maintenance (on AC power)** marcada, o agente pede ao Windows que não entre em suspensão sozinho enquanto uma execução está em andamento. O `powercfg /requests` mostra o pedido com o texto *WinAutoRepair maintenance is running*.

- O pedido termina junto com a execução e também até um minuto depois que o carregador é desconectado. Na bateria, o dispositivo entra em suspensão normalmente.
- Fechar a tampa, o botão de energia e **Suspender** no menu Iniciar sempre funcionam.
- A tela continua se apagando.
- Uma execução interrompida pela suspensão continua quando o dispositivo acorda. Os limites de tempo do DISM e do SFC não contam o tempo em suspensão.

### Autoatualização

Uma verificação agendada de [Agent self-update](pt-BR-Politica-Autoatualizacao) segue as mesmas verificações de energia, com os valores desta política, e nunca baixa em uma rede limitada, seja qual for o estado da caixa de seleção de rede limitada. Os comandos de administrador `WinAutoRepair.exe update --now` e `update --check` ignoram as duas.

## Configurar no Intune

1. Abra o perfil em **Configuration settings** e vá até **Computer Configuration** > **WinAutoRepair** > **Power and network conditions**.
2. Selecione **Enabled**.
3. Defina **Require AC power**, **Minimum battery charge on battery, % (0-100, 0 = no minimum):** e **Pause while Battery Saver is on**.
4. Mantenha **Do not download repair files on metered networks** marcada, a menos que seus dispositivos tenham planos de dados ilimitados.
5. Mantenha **Keep the device awake during maintenance (on AC power)** marcada.
6. Selecione **OK** e salve o perfil.

![Power and network conditions com os valores padrão, com os modelos da versão 1.1](images/intune/08-safeguards.png)

O mesmo formulário no editor de Política de Grupo, com a opção que a versão 1.2 acrescenta:

![Power and network conditions no editor de Política de Grupo](images/screens/gpedit-safeguards.png)

## Cenários comuns

### Notebooks: reparar só no carregador

O DISM e o SFC levam de alguns minutos a uma hora e mantêm o disco ocupado. Em notebooks, execute-os somente com o carregador conectado:

| Configuração | Valor |
|---|---|
| Require AC power | marcada |
| Minimum battery charge | `20` (não é usada enquanto a tomada for obrigatória) |
| Pause while Battery Saver is on | desmarcada |
| Do not download repair files on metered networks | marcada |

Combine com um horário diurno em [Maintenance schedule](pt-BR-Politica-Agendamento) e mantenha o catch-up ligado: um notebook que estava desconectado no horário agendado executa assim que for ligado à tomada.

### Quiosques em LTE com conexão limitada

Quiosques e sinalização digital que só têm conexão celular ficam em rede limitada o tempo todo. Em geral não têm bateria, então as verificações de energia não importam.

| Configuração | Valor |
|---|---|
| Do not download repair files on metered networks | marcada |
| Demais configurações | padrões |

A limpeza e o SFC rodam normalmente, e o DISM só faz a verificação. Como uma autoatualização agendada nunca baixa em uma rede limitada, defina [Agent self-update](pt-BR-Politica-Autoatualizacao) como **Not configured** para esses dispositivos e implante as versões mais novas pelo aplicativo Win32 do Intune. Quando um quiosque precisar mesmo de um reparo completo com o DISM, envie um token de [Run maintenance now](pt-BR-Politica-Executar-Agora) com **Ignore the conditions for this run** e aceite o consumo de dados.

### Notebooks de campo que raramente veem um carregador

Os notebooks dos técnicos passam dias inteiros na bateria. Esperar pela tomada deixaria esses dispositivos sem manutenção, então defina um piso de carga mais alto:

| Configuração | Valor |
|---|---|
| Require AC power | desmarcada |
| Minimum battery charge | `50` |
| Pause while Battery Saver is on | marcada |

## O que aparece no dispositivo

Uma execução adiada é registrada uma vez por motivo (componente `Safeguards`), com a carga naquele momento, e gera o evento 1003:

```text
Maintenance deferred: battery below the 50% minimum (battery at 38%). It starts automatically when the condition clears.
Maintenance deferred: waiting for AC power (Require AC power is enabled) (battery at 71%). It starts automatically when the condition clears.
Maintenance deferred: Battery Saver is on (battery at 18%). It starts automatically when the condition clears.
```

Com o catch-up desligado, a última frase de uma execução agendada é `It starts if the condition clears within 20 minutes of the start time (catch-up is off).`

| ID do evento | Nível | Mensagem |
|---|---|---|
| 1003 | Warning | `WinAutoRepair: maintenance deferred - battery below the 50% minimum.` |

`WinAutoRepair.exe status` mostra o último adiamento com o horário:

```text
  Deferred                : 2026-12-16 02:17 - waiting for AC power (Require AC power is enabled)
```

Em uma rede limitada, a etapa de reparo registra (componente `DISM`):

```text
Metered network: running DISM /ScanHealth only (no repair download).
DISM ScanHealth: Warning - Component store corruption detected (repairable). (3m12s)
```

Quando a verificação encontra corrupção reparável, o detalhe da etapa no evento 1001 e no `WinAutoRepair-Summary.json` termina com `The repair download waits for a non-metered network.`

Uma autoatualização agendada que fica esperando registra `Self-update deferred: metered network (limited/cellular connection) — waiting for an unmetered network.`, e o `status` mostra isso na linha `Update deferred`.

## Casos específicos e limites

- As condições são verificadas quando um ciclo começa. Desconectar o carregador durante um ciclo não o interrompe.
- Com o catch-up desligado em [Maintenance schedule](pt-BR-Politica-Agendamento), um adiamento que passa de 20 minutos depois do horário de início (horário agendado mais o atraso aleatório) descarta essa ocorrência.
- Uma origem de reparo sem **Use only the repair source (never Windows Update)** ainda deixa o DISM recorrer ao Windows Update, inclusive em uma rede limitada. Marque essa opção se a conexão nunca deve ser usada para conteúdo de reparo.
- Duas outras proteções pertencem ao reparo e não fazem parte desta política: uma reinicialização pendente adia o DISM e o SFC para a próxima inicialização, e o reparo precisa de 1 GB livre na unidade do sistema. Veja [System repair](pt-BR-Politica-Reparo-do-Sistema).
- A limpeza roda normalmente em uma rede limitada; ela não baixa nada.

## Páginas relacionadas

- [Maintenance schedule](pt-BR-Politica-Agendamento)
- [Wait until nobody is using the device](pt-BR-Politica-Esperar-o-Usuario)
- [System repair (DISM and SFC)](pt-BR-Politica-Reparo-do-Sistema)
- [Run maintenance now](pt-BR-Politica-Executar-Agora)
- [Agent self-update](pt-BR-Politica-Autoatualizacao)
