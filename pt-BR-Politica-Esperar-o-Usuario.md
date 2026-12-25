[English](Policy-Wait-for-the-User) · **Português (Brasil)**

# Esperar até que ninguém esteja usando o dispositivo

Esta política segura a manutenção enquanto alguém está usando o dispositivo, para que o DISM, o SFC e a limpeza de disco não atrapalhem o trabalho. Ela precisa da versão 1.2 ou posterior do agente e dos modelos. No Intune e no editor de Política de Grupo, o nome dela é **Wait until nobody is using the device**.

## O que a política controla

- Se uma execução que chegou na hora espera enquanto um usuário está com a sessão aberta e desbloqueada.
- Por quanto tempo ela pode esperar antes de começar de qualquer jeito.

| Vale para | Não vale para |
|---|---|
| Execuções agendadas e de recuperação (catch-up) | Um token de [Run maintenance now](pt-BR-Politica-Executar-Agora) com **Ignore the conditions for this run** |
| Tokens de [Run maintenance now](pt-BR-Politica-Executar-Agora) | `WinAutoRepair.exe run` em um console |
| `WinAutoRepair.exe trigger` | [Agent self-update](pt-BR-Politica-Autoatualizacao) |
| Execuções retomadas depois de uma reinicialização e reparos que esperaram por uma | |
| [Clean up when disk space is low](pt-BR-Politica-Pouco-Espaco-em-Disco) | |

## Onde encontrar

| Ferramenta | Caminho |
|---|---|
| Intune | **Devices** > **Configuration** > seu perfil de Modelos Administrativos importados > **Configuration settings** > **Computer Configuration** > **WinAutoRepair** > **Wait until nobody is using the device** |
| Política de Grupo (GPO) | **Computer Configuration** > **Policies** > **Administrative Templates** > **WinAutoRepair** > **Wait until nobody is using the device** |

Chave do Registro: `HKLM\SOFTWARE\Policies\WinAutoRepair\UserActivity`

Se a política não aparece na lista, o console ainda está com os modelos da versão 1.1. Veja [Atualizar os modelos](pt-BR-Implantar-com-Intune#atualizar-os-modelos) para o Intune ou [Adicionar os modelos ao Repositório Central](pt-BR-Implantar-com-GPO#adicionar-os-modelos-ao-repositório-central) para a Política de Grupo.

## Configurações

| Configuração | Valores permitidos | Padrão | Valor do Registro |
|---|---|---|---|
| Policy state | **Enabled**, **Disabled**, **Not configured** | Not configured | `Enabled` (REG_DWORD): `1` Enabled, `0` Disabled |
| Longest wait, in hours (0-168, 0 = no limit): | 0 a 168 | `24` | `MaxWaitHours` (REG_DWORD) |

## Enabled, Disabled e Not configured

**Enabled**: uma execução que chegou na hora espera enquanto o dispositivo está em uso. Ela começa quando o dispositivo fica 5 minutos sem uso ou quando a espera máxima termina.

**Disabled** e **Not configured**: a execução começa na hora marcada, mesmo com alguém usando o dispositivo. A versão 1.1 sempre funcionou assim.

### O que conta como em uso

| Sessão | Em uso |
|---|---|
| Aberta no próprio dispositivo e desbloqueada | Sim, mesmo que ninguém toque no teclado ou no mouse |
| Aberta pela Área de Trabalho Remota, conectada e desbloqueada | Sim |
| Bloqueada | Não |
| Desconectada, por exemplo depois de fechar a janela da Área de Trabalho Remota | Não |
| Tela de entrada, sem ninguém com sessão aberta | Não |

O agente olha o bloqueio, não o teclado, porque quem assiste a uma apresentação ou a um vídeo de treinamento está usando o dispositivo. Uma sessão que ninguém bloqueia conta, portanto, como em uso até a espera máxima terminar. Combine esta política com um bloqueio automático, como a política do Windows *Interactive logon: Machine inactivity limit*.

### Como funciona a espera máxima

A espera começa quando a execução é segurada pela primeira vez e continua valendo se o serviço for reiniciado. Quando a espera máxima termina, a execução começa mesmo com o dispositivo em uso. O valor `0` tira o limite: um dispositivo que nunca fica sozinho nunca recebe a manutenção, e o `status` continua mostrando **Deferred**.

Uma execução que já começou continua quando alguém volta. O DISM e o SFC rodam com prioridade abaixo do normal, e interrompê-los no meio só deixaria a próxima execução mais longa.

## Configurar no Intune

1. Abra o perfil em **Configuration settings** e vá até **Computer Configuration** > **WinAutoRepair** > **Wait until nobody is using the device**.
2. Selecione **Enabled**.
3. Defina **Longest wait, in hours (0-168, 0 = no limit):**.
4. Selecione **OK** e salve o perfil.

O mesmo formulário no editor de Política de Grupo:

![Wait until nobody is using the device no editor de Política de Grupo](images/screens/gpedit-useractivity.png)

## Cenários comuns

### Notebooks do escritório: no almoço ou depois do expediente, nunca em uma reunião

Os notebooks ficam ligados e na base durante o dia, então o horário escolhido é o do almoço. Quem trabalha no almoço não é interrompido, e a execução começa quando a pessoa bloqueia o dispositivo.

| Política | Valor |
|---|---|
| [Maintenance schedule](pt-BR-Politica-Agendamento) | Semanal, quarta-feira, 12:30, catch-up ligado |
| Wait until nobody is using the device | Enabled, espera máxima `48` |
| [Power and network conditions](pt-BR-Politica-Energia-e-Rede) | **Require AC power** marcada |

### Quiosques e sinalização digital

Um quiosque fica com a sessão aberta e desbloqueada o dia inteiro, então sempre conta como em uso. Deixe esta política como **Not configured** nesses dispositivos e escolha um horário de madrugada, ou defina uma espera máxima de poucas horas.

### Dispositivos compartilhados em uma recepção

As pessoas se revezam o dia todo, e a recepção fecha à noite. Agende para as 19:00 e defina a espera máxima como `10`: a execução começa quando a última pessoa bloqueia o dispositivo ou sai da sessão e, no máximo, por volta das 05:00, antes de a recepção abrir.

## O que aparece no dispositivo

Uma execução que espera é registrada uma vez (componente `Safeguards`) e gera o evento 1003:

```text
Maintenance deferred: somebody is using the device. It starts when the device has been left alone for 5 minutes, or on 2026-12-17 02:17 at the latest.
```

Quando a espera máxima termina:

```text
The device is still in use after 24 hours, the longest wait of the policy. Maintenance starts anyway.
```

| ID do evento | Nível | Mensagem |
|---|---|---|
| 1003 | Warning | `WinAutoRepair: maintenance deferred - somebody is using the device.` |

`WinAutoRepair.exe status` mostra o motivo com o horário:

```text
  Deferred                : 2026-12-16 02:17 - somebody is using the device
```

## Casos específicos e limites

- Uma execução agendada que espera o usuário não é uma execução perdida. Ela mantém o motivo `Scheduled` e começa mesmo com o catch-up desligado em [Maintenance schedule](pt-BR-Politica-Agendamento).
- As condições de energia vêm primeiro. Um notebook na bateria abaixo da carga mínima mostra o motivo da bateria, e a espera máxima só começa quando as condições de energia permitem a execução.
- Basta uma sessão desbloqueada. Em um dispositivo com vários usuários conectados, todos precisam estar com a sessão bloqueada ou desconectada.
- Depois dos 5 minutos, a execução começa na próxima verificação do serviço, em até 30 segundos.
- O log e o evento nunca dizem quem está usando o dispositivo. O agente pergunta ao Windows o estado das sessões e não registra nomes.

## Páginas relacionadas

- [Maintenance schedule](pt-BR-Politica-Agendamento)
- [Power and network conditions](pt-BR-Politica-Energia-e-Rede)
- [Run maintenance now](pt-BR-Politica-Executar-Agora)
- [Solução de problemas](pt-BR-Solucao-de-Problemas)
