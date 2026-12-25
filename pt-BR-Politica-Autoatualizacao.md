[English](Policy-Agent-Self-Update) · **Português (Brasil)**

# Autoatualização do agente

Esta política permite que o agente se mantenha atualizado. Em um agendamento próprio, o serviço baixa um `WinAutoRepair.msi` mais novo da origem que você escolher, verifica o pacote e o instala em modo silencioso. Sem esta política, o agente nunca se atualiza sozinho, e você implanta as builds mais novas com o Intune ou com suas próprias ferramentas.

## O que a política controla

- A **origem**: as versões oficiais no GitHub, outro repositório do GitHub, seu próprio servidor HTTPS ou um compartilhamento de arquivos.
- Uma **versão fixada** opcional, para manter um anel em uma build validada.
- Um **thumbprint do certificado do assinante** opcional, para builds que você mesmo assina.
- O **agendamento** da verificação de atualização, com os mesmos campos de [Maintenance schedule](pt-BR-Politica-Agendamento) e padrões próprios.

## Onde encontrar

| Ferramenta | Caminho |
|---|---|
| Intune | **Devices** > **Configuration** > seu perfil de Modelos Administrativos importados (**Imported Administrative templates**) > **Configuration settings** > **Computer Configuration** > **WinAutoRepair** > **Agent self-update** |
| Política de Grupo (GPO) | **Computer Configuration** > **Policies** > **Administrative Templates** > **WinAutoRepair** > **Agent self-update** |

Chave do Registro: `HKLM\SOFTWARE\Policies\WinAutoRepair\SelfUpdate`

## Configurações

| Configuração | Valores permitidos | Padrão | Valor do Registro |
|---|---|---|---|
| Estado da política | **Enabled**, **Disabled**, **Not configured** | Not configured | `Enabled` (REG_DWORD): `1` Enabled, `0` Disabled |
| Source (empty = official GitHub releases): | Texto de até 1024 caracteres. Veja [Origens](#origens) | vazio | `Source` (REG_SZ) |
| Pin to version (empty = latest): | Uma versão como `1.2.1`, com até 32 caracteres; um `v` inicial é ignorado | vazio | `TargetVersion` (REG_SZ) |
| Signer certificate thumbprint (optional): | O thumbprint SHA-1 do certificado de assinatura de código, com 40 dígitos hexadecimais; espaços e dois-pontos são ignorados | vazio | `SignerThumbprint` (REG_SZ) |
| Frequency: | **Daily** (`1`), **Weekly (on the checked days)** (`2`), **Every two weeks (on the checked days)** (`3`), **Monthly, on a day of the month** (`4`), **Monthly, on the Nth checked weekday** (`5`), **Every N hours** (`6`) | Weekly (`2`) | `Frequency` (REG_DWORD) |
| Hour (0-23, device local time): | 0 a 23 | `12` | `Hour` (REG_DWORD) |
| Minute (0-59): | 0 a 59 | `0` | `Minute` (REG_DWORD) |
| Days (Weekly, Every two weeks and Nth weekday): **Sunday** ... **Saturday** | marcada (`1`), desmarcada (`0`), uma caixa por dia | Tuesday marcada, as demais desmarcadas | `Sunday` ... `Saturday` (REG_DWORD) |
| Day of the month (Monthly; 29-31 run on the last day in shorter months): | 1 a 31 | `1` | `DayOfMonth` (REG_DWORD) |
| Week of the month (Nth weekday): | **First** (`1`), **Second** (`2`), **Third** (`3`), **Fourth** (`4`), **Last** (`5`) | Second (`2`) | `MonthlyWeekOrdinal` (REG_DWORD) |
| Interval in hours (Every N hours, 1-168): | 1 a 168 | `24` | `IntervalHours` (REG_DWORD) |
| Random delay per device, in minutes (0-240, spreads the load): | 0 a 240 | `120` | `RandomJitterMinutes` (REG_DWORD) |
| Run as soon as possible if the device was off or asleep at the scheduled time | marcada (`1`), desmarcada (`0`) | marcada | `CatchUpIfMissed` (REG_DWORD) |

Os campos de agendamento funcionam como em [Maintenance schedule](pt-BR-Politica-Agendamento#como-funcionam-as-frequências), com duas diferenças: um agendamento semanal ou do N-ésimo dia da semana sem nenhum dia marcado usa a terça-feira, e uma verificação conta como pontual por 60 minutos depois do horário de início, já com o atraso aleatório aplicado. Com **Every N hours**, o atraso aleatório é limitado à metade do intervalo.

## Enabled, Disabled e Not configured

**Enabled**: o serviço consulta a origem conforme o agendamento (padrão: semanalmente às terças, às 12:00, com atraso aleatório de até 120 minutos e recuperação da execução perdida (catch-up) ativada). A primeira verificação ocorre no próximo horário agendado, nunca de imediato.

**Disabled** e **Not configured**: sem atualizações automáticas. Um administrador ainda pode executar `WinAutoRepair.exe update --check` ou `update --now` em um dispositivo; sem a política, esses comandos usam a origem oficial do GitHub e a versão mais recente.

## Origens

| Valor de origem | O que o agente lê |
|---|---|
| vazio | `https://github.com/sesantanajr/Intune-WinAutoRepair/releases/latest/download/WinAutoRepair-update.json` |
| `owner/repository` ou `https://github.com/owner/repository` | O mesmo manifesto na versão mais recente desse repositório, por exemplo o seu fork |
| `https://server/path/WinAutoRepair-update.json` | Seu manifesto |
| `https://server/path/WinAutoRepair.msi` | O MSI. O hash vem de `SHA256SUMS.txt` ou de `WinAutoRepair.msi.sha256` na mesma pasta. |
| `\\server\share\WinAutoRepair` ou `D:\Packages` | `WinAutoRepair.msi` nessa pasta (ou no caminho `.msi` que você informar), com `SHA256SUMS.txt` ou `WinAutoRepair.msi.sha256` ao lado |

Qualquer outro texto não é uma origem. Nesse caso, o agente não se atualiza de lugar nenhum: ele nunca recorre às versões oficiais quando a sua própria origem tem um erro de digitação. O `WinAutoRepair.exe policy` mostra um aviso, e a verificação termina com o evento 1033.

Com uma versão fixada e uma origem do GitHub, o agente lê o manifesto dessa versão (`releases/download/v1.2.1/WinAutoRepair-update.json`). Nas outras origens, o pacote encontrado precisa ser a versão fixada. As origens do GitHub usam somente downloads de versões publicadas, não a API do GitHub; assim, um parque atrás de um único endereço IP público não esbarra no limite de requisições da API.

Um manifesto é um arquivo JSON pequeno. O `url` pode ser relativo ao manifesto e precisa usar HTTPS:

```json
{
  "version": "1.2.1",
  "url": "WinAutoRepair.msi",
  "sha256": "<64 hexadecimal characters>"
}
```

Os downloads usam somente HTTPS, seguem no máximo cinco redirecionamentos (todos HTTPS) e são interrompidos após 5 minutos. O agente usa o proxy WinHTTP do dispositivo (`netsh winhttp set proxy`) com as credenciais da conta de computador. Sem um proxy WinHTTP, ele usa as configurações de proxy da conta SYSTEM, o que normalmente significa detecção automática (WPAD). Um compartilhamento de arquivos é lido como SYSTEM, ou seja, com a conta de computador em dispositivos ingressados no domínio e em dispositivos ingressados no Microsoft Entra híbrido.

## Como o pacote é verificado

Antes de o `msiexec` rodar, o pacote precisa passar por todas as verificações abaixo. A primeira que falhar interrompe a atualização.

1. **Download.** O MSI é salvo em `C:\Program Files\WinAutoRepair\Updates`, uma pasta em que somente SYSTEM e Administrators podem gravar. Uma junction no lugar dela é recusada. Pacotes maiores que 100 MB são recusados.
2. **Integridade.** Se a origem publica um SHA-256 para o pacote (no manifesto, em `SHA256SUMS.txt` ou em um arquivo `.sha256`), o arquivo precisa corresponder a ele. Se não publica nenhum, a política precisa fixar o thumbprint de um assinante. Um pacote sem nenhum dos dois é rejeitado: uma assinatura válida sozinha não basta, porque qualquer pessoa pode assinar um MSI.
3. **Assinante.** Quando há um thumbprint definido, o MSI precisa ter uma assinatura Authenticode válida desse certificado exato (a cadeia precisa ser confiável no dispositivo; a revogação não é verificada). Essa verificação vale além do hash quando os dois existem. Um valor que não é um thumbprint bloqueia todas as atualizações até que você o corrija ou remova.
4. **Identidade.** O `UpgradeCode` do MSI precisa ser `{7E6A94D8-4C3B-49A2-9E15-8D2B1F54C201}`, o `ProductName` precisa ser `WinAutoRepair` e o `ProductVersion` precisa ser igual à versão anunciada pelo manifesto.
5. **Versão.** O pacote precisa ser mais novo que o agente instalado e igual à versão fixada, quando houver uma. Um downgrade nunca é instalado.

Em seguida, o serviço executa `msiexec /i <package> /qn /norestart REBOOT=ReallySuppress MSIRESTARTMANAGERCONTROL=Disable` com um log detalhado, `WinAutoRepair-SelfUpdate-msiexec.log`, na pasta de logs. O Windows Installer interrompe o serviço, atualiza o agente e inicia o serviço de novo. A nova versão confirma a atualização com o evento 1031 e exclui o pacote baixado.

As versões oficiais não são assinadas com Authenticode. Com a origem padrão, a evidência é o SHA-256 do `WinAutoRepair-update.json` da versão. Não defina um thumbprint com a origem oficial: os pacotes oficiais seriam rejeitados.

## Quando uma verificação roda, espera ou tenta de novo

- Uma verificação espera enquanto um ciclo de manutenção está em execução, e nenhum ciclo começa enquanto o `msiexec` roda.
- Ela segue as regras de bateria de [Power and network conditions](pt-BR-Politica-Energia-e-Rede) e nunca baixa em rede limitada, qualquer que seja a configuração dessa política.
- Um erro de rede ou de servidor é repetido duas vezes, com 60 minutos de intervalo. Após a terceira falha, o agente gera o evento 1033 e espera o próximo horário agendado.
- Um pacote rejeitado (hash, assinante, identidade) gera o evento 1034 e não é repetido até o próximo horário agendado.
- Quando o `msiexec` retorna `1618` (outra instalação em andamento), a atualização é repetida após 30 minutos.
- Uma instalação com falha gera o evento 1033 e é repetida após 60 minutos. Uma versão que falha duas vezes em um dispositivo é ignorada até que uma mais nova seja publicada ou até que um administrador execute `WinAutoRepair.exe update --now`.
- Se a nova versão não confirmar em até 45 minutos, sem contar o tempo em suspensão, a atualização é marcada como falha.

## Configurar no Intune

1. Abra o perfil em **Configuration settings** e vá até **Computer Configuration** > **WinAutoRepair** > **Agent self-update**.
2. Selecione **Enabled**.
3. Deixe **Source (empty = official GitHub releases):** vazio ou informe a sua origem.
4. Informe uma versão em **Pin to version (empty = latest):** para anéis que precisam ficar em uma build validada.
5. Informe **Signer certificate thumbprint (optional):** somente para pacotes que você mesmo assina.
6. Defina os campos de agendamento, selecione **OK** e salve o perfil.

![Agent self-update, parte superior do formulário: origem, versão fixada, thumbprint do assinante e frequência](images/intune/12-self-update-1.png)

![Agent self-update, parte inferior do formulário: dias, atraso aleatório e recuperação da execução perdida](images/intune/13-self-update-2.png)

O mesmo formulário no editor de Política de Grupo:

![Agent self-update no editor de Política de Grupo](images/screens/gpedit-selfupdate.png)

## Cenários

### O piloto acompanha a build mais recente, a produção fica fixada

| Configuração | Perfil piloto | Perfil de produção |
|---|---|---|
| Source | vazio | vazio |
| Pin to version | vazio | `1.2.0` (a build validada pelo piloto) |
| Frequency / Days | Weekly / Tuesday | Weekly / Thursday |
| Hour | 12 | 12 |

Quando o piloto executar uma build nova por uma ou duas semanas sem problemas, altere a versão fixada da produção para essa versão. Os dispositivos de produção passam para ela na próxima verificação de quinta-feira.

### Servidor HTTPS interno

Dispositivos que não podem acessar o GitHub podem se atualizar a partir de um servidor web sob seu controle:

1. Da versão publicada, copie `WinAutoRepair.msi` e `WinAutoRepair-update.json` para `https://intranet.contoso.com/winautorepair/`.
2. Edite o `url` no manifesto para `WinAutoRepair.msi`. Mantenha `version` e `sha256`; eles descrevem o mesmo arquivo.
3. Defina **Source** como `https://intranet.contoso.com/winautorepair/WinAutoRepair-update.json`.

O certificado do servidor precisa ser confiável para os dispositivos.

### Compartilhamento de arquivos em uma rede isolada

1. Copie `WinAutoRepair.msi` e o `SHA256SUMS.txt` da versão para `\\fileserver\Software\WinAutoRepair`.
2. Conceda acesso de leitura a **Domain Computers** no compartilhamento e na pasta, e acesso de gravação somente aos administradores.
3. Defina **Source** como `\\fileserver\Software\WinAutoRepair`.

Substitua os dois arquivos juntos a cada build nova. Dispositivos ingressados no Microsoft Entra não conseguem se autenticar no compartilhamento como SYSTEM; use uma origem HTTPS para eles.

### Sua própria build assinada

Se você compila a partir de um fork e assina o MSI com o certificado de assinatura de código da sua organização, fixe o certificado:

1. Publique o `WinAutoRepair.msi` assinado, com ou sem hash, em uma origem sob seu controle.
2. Leia o thumbprint: `(Get-AuthenticodeSignature .\WinAutoRepair.msi).SignerCertificate.Thumbprint`.
3. Defina **Source** e **Signer certificate thumbprint (optional):**.

A cadeia de assinatura precisa ser confiável nos dispositivos.

## O que aparece no dispositivo

`WinAutoRepair.exe status`:

```text
  Self-update             : Enabled
  Source                  : GitHub sesantanajr/Intune-WinAutoRepair (latest release)
  Update schedule         : Weekly (Tue) at 12:00, random delay up to 120 min
  Next check              : 2026-12-15 13:07
  Last check              : 2026-12-08 12:44:10 (UpToDate)
  Detail                  : Agent is already on the latest version (1.2.0).
```

Linhas de log (componente `SelfUpdate`):

```text
Self-update schedule: Weekly (Tue) at 12:00, random delay up to 120 min (source GitHub sesantanajr/Intune-WinAutoRepair (latest release)).
Checking for agent update (reason: Scheduled, current version 1.2.0, source GitHub sesantanajr/Intune-WinAutoRepair (latest release)).
Installing 1.2.1 (GitHub sesantanajr/Intune-WinAutoRepair (v1.2.1); SHA-256 verified). The service will be restarted by Windows Installer.
Self-update completed: 1.2.0 -> 1.2.1.
Update package REJECTED: no integrity evidence: the source publishes no SHA-256 for the package (manifest, SHA256SUMS.txt or a .sha256 file) and the policy sets no signer thumbprint.
Self-update deferred: metered network (limited/cellular connection) — waiting for an unmetered network.
```

| ID do evento | Nível | Significado |
|---|---|---|
| 1030 | Information | `update --check` encontrou uma versão mais nova (nada foi instalado). |
| 1031 | Information | Autoatualização concluída, com as versões antiga e nova. |
| 1032 | Information | Instalação iniciada, com a origem e a evidência de integridade. |
| 1033 | Warning ou Error | A verificação, o download ou a instalação falhou. |
| 1034 | Error | O pacote foi rejeitado por uma verificação de confiança. |

## Casos especiais e limites

- Uma versão fixada mais antiga que a instalada nunca é instalada; o log informa que a versão da origem é mais antiga e que o downgrade não é suportado.
- Uma versão fixada igual à instalada não faz nada.
- A política Uninstall protection nunca bloqueia uma atualização.
- Se o aplicativo Win32 do Intune detecta o agente pelo código de produto MSI, o Intune o reporta como ausente após uma autoatualização. Use o script de detecção pela versão; veja [Implantar com o Intune](pt-BR-Implantar-com-Intune#sobre-a-detecção-pela-versão).
- `update --now` ignora o agendamento e as verificações de energia e rede, mas espera enquanto um ciclo de manutenção está em execução. Um ciclo que só aguarda as condições dele não segura a atualização.
- Uma atualização substitui o agente, não os modelos no Intune ou no Repositório Central. Uma versão nova funciona com os modelos antigos; veja [Atualizar os modelos](pt-BR-Implantar-com-Intune#atualizar-os-modelos).

## Páginas relacionadas

- [Power and network conditions](pt-BR-Politica-Energia-e-Rede)
- [Linha de comando](pt-BR-Linha-de-Comando)
- [Segurança](pt-BR-Seguranca)
- [Como funciona](pt-BR-Como-Funciona#fluxo-da-autoatualização)
