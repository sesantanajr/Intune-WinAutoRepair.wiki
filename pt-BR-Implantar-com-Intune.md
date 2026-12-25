[English](Deploy-with-Intune) · **Português (Brasil)**

# Implantar com o Intune

Esta página cobre uma implantação em produção com o Microsoft Intune: o aplicativo Win32 que instala o agente, o modelo ADMX importado, o perfil de configuração que guarda suas configurações e os scripts opcionais de Remediations e de conformidade personalizada (custom compliance). Faça as etapas nesta ordem na primeira vez; depois disso, o aplicativo e o perfil são independentes.

| Componente | O que faz | Onde no Intune |
|---|---|---|
| Aplicativo Win32 | Instala o `WinAutoRepair.msi` | **Apps** > **Windows** |
| ADMX importado | Adiciona ao Intune as dez políticas do WinAutoRepair | **Devices** > **Configuration** > **Import ADMX** |
| Perfil de configuração | Entrega os valores das suas políticas em `HKLM\SOFTWARE\Policies\WinAutoRepair` | **Devices** > **Configuration** |
| Remediations e conformidade personalizada (opcional) | Reportam a integridade do agente e reiniciam o serviço quando necessário | **Devices** > **Scripts and remediations**, **Devices** > **Compliance** |

O agente é instalado em standby. Ele não faz nada no agendamento até que o perfil habilite a política [Enable automatic maintenance](pt-BR-Politica-Manutencao-Automatica), então a ordem em que o aplicativo e o perfil chegam ao dispositivo não importa. Atribua os dois aos mesmos grupos de dispositivos: as dez políticas são políticas de computador.

As imagens do centro de administração do Intune nesta wiki foram feitas com os modelos da versão 1.1 e, por isso, mostram oito políticas. A versão 1.2 acrescenta **Wait until nobody is using the device** e **Clean up when disk space is low** à lista, e uma opção nova em três das outras políticas. As etapas são as mesmas.

## Antes de começar

Baixe a [versão mais recente](https://github.com/sesantanajr/Intune-WinAutoRepair/releases/latest) e confira os arquivos com o `SHA256SUMS.txt` (veja [Primeiros passos](pt-BR-Primeiros-Passos#etapa-1-baixar-e-conferir-os-arquivos)):

| Arquivo | Conteúdo |
|---|---|
| `WinAutoRepair.intunewin` | `WinAutoRepair.msi` e `Uninstall-WinAutoRepair.ps1` |
| `WinAutoRepair-ADMX.zip` | `WinAutoRepair.admx` e `en-US\WinAutoRepair.adml` |
| `WinAutoRepair-IntuneScripts.zip` | `Win32App\Detect-WinAutoRepair.ps1`, `Win32App\Uninstall-WinAutoRepair.ps1`, a pasta `Remediation` e a pasta `Compliance` |

Crie grupos de dispositivos do Microsoft Entra para a implantação, por exemplo:

- `WinAutoRepair - Pilot`: alguns dispositivos de TI, com pelo menos um notebook.
- `WinAutoRepair - Production`: o restante do parque, adicionado depois do piloto.
- `WinAutoRepair - Exclusions` (opcional): dispositivos que nunca devem executar a manutenção.

Dispositivos anteriores ao Windows 11, versão 24H2 (build 26100), não executam o agente. O requisito do aplicativo, mais abaixo, evita que o Intune tente instalá-lo.

## Criar o aplicativo Win32

1. Acesse **Apps** > **Windows** > **Create**. Em **App type**, selecione **Windows app (Win32)** e depois **Select**.
2. Selecione **Select app package file**, envie o `WinAutoRepair.intunewin` e selecione **OK**.
3. Em **App information**, informe um nome (`WinAutoRepair`), uma descrição e um publicador, e selecione **Next**.
4. Em **Program**, substitua os comandos que o Intune preencheu a partir do MSI por estes valores:

   | Configuração | Valor |
   |---|---|
   | **Install command** | `msiexec /i "WinAutoRepair.msi" /qn /norestart` |
   | **Uninstall command** | `powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Uninstall-WinAutoRepair.ps1` |
   | **Installation time required (mins)** | `60` |
   | **Allow available uninstall** | **No** |
   | **Install behavior** | **System** |
   | **Device restart behavior** | **No specific action** |

   Quando a política [Uninstall protection](pt-BR-Politica-Protecao-de-Desinstalacao) estiver habilitada, acrescente `-Password "<password>"` ao comando de desinstalação. Adicione `INSTALL_LOCAL_ADMX=1` ao comando de instalação somente se os administradores abrirem o `gpedit.msc` nos dispositivos; o Intune não precisa disso.

5. Mantenha os **Return codes** padrão (`0` sucesso, `1707` sucesso, `3010` reinicialização suave, `1641` reinicialização forçada, `1618` nova tentativa) e selecione **Next**.
6. Em **Requirements**, defina **Operating system architecture** como 64-bit (x64) e **Minimum operating system** como **Windows 11 24H2**. Selecione **Next**.
7. Em **Detection rules**, defina **Rules format** como **Use a custom detection script** e envie o `Win32App\Detect-WinAutoRepair.ps1` do ZIP de scripts. Defina **Run script as 32-bit process on 64-bit clients** como **No** e **Enforce script signature check and run script silently** como **No**. Selecione **Next**.
8. Pule **Dependencies** e **Supersedence**.
9. Em **Assignments**, adicione `WinAutoRepair - Pilot` em **Required**. Selecione **Next** e depois **Create**.

### Sobre o comando de desinstalação

Cada build do `WinAutoRepair.msi` tem o próprio ProductCode, e uma build mais nova substitui a anterior como uma atualização principal (major upgrade). Um comando como `msiexec /x {ProductCode}` deixa de corresponder ao produto instalado assim que um dispositivo passa para uma build mais nova, seja pela política [Agent self-update](pt-BR-Politica-Autoatualizacao) ou por um pacote de aplicativo mais novo. O `Uninstall-WinAutoRepair.ps1` localiza todos os produtos WinAutoRepair instalados pelo UpgradeCode fixo `{7E6A94D8-4C3B-49A2-9E15-8D2B1F54C201}` e os remove silenciosamente.

| Código de saída | Significado |
|---|---|
| `0` | Removido ou não instalado. |
| `3010` | Removido; é preciso reiniciar (também retornado quando o `msiexec` reportou `1641`). |
| `1603` | A proteção de desinstalação bloqueou a remoção (`-Password` incorreta ou ausente) ou a instalação falhou. O dispositivo registra o evento 1022 quando a senha foi a causa. |
| `87` | A senha contém aspas duplas. |
| `1` | O próprio script falhou. A mensagem é gravada na saída padrão. |
| Outro | O código de erro do `msiexec`. |

Adicione `-LogDirectory C:\Windows\Temp\WinAutoRepair` para manter um log detalhado do `msiexec` por produto (`WinAutoRepair-Uninstall-<ProductCode>.log`).

### Sobre a detecção pela versão

Uma regra de detecção por código de produto MSI detecta uma build exata. Depois que o agente se atualiza sozinho, esse código de produto deixa de existir: o Intune reportaria o aplicativo como ausente e tentaria instalar o pacote mais antigo, que o MSI recusa como downgrade. O `Detect-WinAutoRepair.ps1` reporta o aplicativo como instalado quando as duas condições abaixo são verdadeiras:

- O `C:\Program Files\WinAutoRepair\WinAutoRepair.exe` existe e a versão do arquivo é `1.2.0.0` ou posterior (`$RequiredVersion` no início do script).
- O serviço `WinAutoRepair` está registrado.

Em seguida, o script grava uma linha como `WinAutoRepair 1.2.0.0 installed (Service: Running)` e encerra com `0`. Eleve o `$RequiredVersion` somente quando quiser que o Intune, e não a autoatualização, leve os dispositivos para uma build mais nova. Um aplicativo de linha de negócios (MSI) não serve: ele sempre detecta pelo código de produto e não consegue executar o script de desinstalação.

## Importar o modelo ADMX

1. Acesse **Devices** > **Configuration** > **Import ADMX** e selecione **Import**.
2. Em **ADMX file**, selecione `WinAutoRepair.admx`. Em **ADML file**, selecione `en-US\WinAutoRepair.adml`.
3. Selecione **Next** e depois **Create**.
4. Selecione **Refresh** até que o `WinAutoRepair.admx` apareça como **Available**.

![Página Import ADMX com o WinAutoRepair.admx listado](images/intune/01-import-admx.png)

O modelo é independente e não precisa de nenhum outro arquivo ADMX. Só um ADML em inglês é fornecido, então os nomes das políticas e das opções no Intune aparecem em inglês.

## Criar o perfil de configuração

1. Acesse **Devices** > **Configuration** > **Create** > **New policy**.
2. Em **Platform**, selecione **Windows 10 and later**. Em **Profile type**, selecione **Templates**, depois **Imported Administrative templates**, e selecione **Create**.

   ![Criação do perfil: Windows 10 and later, Templates, Imported Administrative templates](images/intune/02-create-profile.png)

3. Em **Basics**, dê ao perfil o nome do anel que ele atende, por exemplo `WinAutoRepair - Pilot`, e selecione **Next**.
4. Em **Configuration settings**, abra **Computer Configuration** > **WinAutoRepair**. As dez configurações começam como **Not configured**.

   ![As configurações da categoria WinAutoRepair, com os modelos da versão 1.1](images/intune/03-settings-list.png)

5. Abra cada configuração de que você precisa, selecione **Enabled**, defina as opções e selecione **OK**. As páginas de política explicam cada opção:

   | Configuração | Escolha típica em produção | Página |
   |---|---|---|
   | Enable automatic maintenance | Enabled, **Full** | [Enable automatic maintenance](pt-BR-Politica-Manutencao-Automatica) |
   | Maintenance schedule | Enabled, com um horário adequado aos dispositivos | [Maintenance schedule](pt-BR-Politica-Agendamento) |
   | Run maintenance now (on demand) | Not configured; habilite só durante um incidente | [Run maintenance now](pt-BR-Politica-Executar-Agora) |
   | Power and network conditions | Not configured, a menos que os padrões não sirvam | [Power and network conditions](pt-BR-Politica-Energia-e-Rede) |
   | Wait until nobody is using the device | Enabled nos dispositivos que as pessoas usam no horário agendado | [Wait until nobody is using the device](pt-BR-Politica-Esperar-o-Usuario) |
   | System repair (DISM and SFC) | Enabled somente com uma origem de reparo local | [System repair](pt-BR-Politica-Reparo-do-Sistema) |
   | Disk cleanup | Not configured, a menos que você mude um grupo ou exclua uma pasta | [Disk cleanup](pt-BR-Politica-Limpeza-de-Disco) |
   | Clean up when disk space is low | Enabled, de 10 a 20 GB | [Clean up when disk space is low](pt-BR-Politica-Pouco-Espaco-em-Disco) |
   | Agent self-update | Enabled, ou Not configured se o Intune implanta cada build nova | [Agent self-update](pt-BR-Politica-Autoatualizacao) |
   | Uninstall protection | Enabled com um valor `sha256:` | [Uninstall protection](pt-BR-Politica-Protecao-de-Desinstalacao) |

   ![As configurações da versão 1.1 definidas como Enabled](images/intune/15-settings-enabled.png)

6. Selecione **Next**. Ignore **Scope tags**, a menos que você as use.
7. Em **Assignments**, selecione **Add groups** em **Included groups** e adicione `WinAutoRepair - Pilot`. Adicione `WinAutoRepair - Exclusions` em **Excluded groups**, se você criou esse grupo.

   ![Atribuições com grupos incluídos e excluídos](images/intune/16-assignments.png)

8. Em **Review + create**, confira o resumo e selecione **Create**.

   ![Resumo de Review + create do perfil](images/intune/17-review-create.png)

### Anéis e conflitos

Use um perfil por anel quando os anéis precisarem de valores diferentes, por exemplo uma versão de autoatualização fixada em produção. Um dispositivo que recebe a mesma configuração de dois perfis com valores diferentes mostra um conflito no Intune, e você não consegue prever qual valor o dispositivo mantém. Separe os anéis por associação a grupos ou com **Excluded groups**, não empilhando perfis.

## Conferir o piloto

1. Sincronize um dispositivo piloto e abra o perfil no Intune: **Device status** precisa mostrar **Succeeded** para ele.
2. No dispositivo, em um prompt elevado:

   ```powershell
   $war = "$env:ProgramFiles\WinAutoRepair\WinAutoRepair.exe"
   & $war policy    # effective values after defaults and range checks
   & $war status    # Automatic maintenance: Enabled, and the next run with its random delay
   ```

3. Antes de passar o piloto para **Full**, execute um ciclo **Audit only** com um token de [Run maintenance now](pt-BR-Politica-Executar-Agora) e leia o `WinAutoRepair-Summary.json`. Veja [Logs, eventos e monitoramento](pt-BR-Logs-Eventos-e-Monitoramento).
4. Quando o piloto estiver limpo, adicione `WinAutoRepair - Production` ao aplicativo e ao perfil (ou a um perfil de produção).

## Adicionar remediações (opcional)

O par de scripts de Remediations reporta a integridade do agente no Intune e reinicia o serviço quando ele está parado.

1. Acesse **Devices** > **Scripts and remediations** > **Remediations** e selecione **Create**.
2. Em **Basics**, informe um nome como `WinAutoRepair health`.
3. Em **Settings**, envie o `Remediation\Detect-WinAutoRepairHealth.ps1` como **Detection script file** e o `Remediation\Remediate-WinAutoRepairHealth.ps1` como **Remediation script file**. Defina **Run this script using the logged-on credentials** como **No**, **Enforce script signature check** como **No** e **Run script in 64-bit PowerShell** como **Yes**.
4. Em **Assignments**, adicione os grupos de dispositivos e defina o agendamento como **Daily**.
5. Selecione **Create**.

| Script | O que faz |
|---|---|
| Detecção | Sai com `1` (remediar) quando o `WinAutoRepair.exe` ou o serviço não existe, quando o serviço não está em execução, quando o último ciclo terminou como `Failed` ou `Interrupted`, ou quando a manutenção automática está habilitada e nenhum ciclo teve sucesso nos últimos 35 dias. Antes do primeiro ciclo bem-sucedido, os 35 dias contam a partir da primeira inicialização do serviço no dispositivo. Nos demais casos, sai com `0`. |
| Remediação | Define o serviço para início automático e o inicia. Quando a manutenção automática está habilitada, executa `WinAutoRepair.exe trigger` para que o serviço inicie um ciclo. Sai com `1` quando o agente não está instalado. |

O script de detecção grava uma linha que o Intune mostra na coluna **Pre-remediation detection output**:

```text
OK | v1.2.0 | Service=Running | Policy=On | State=Idle | Last=2026-12-16 02:19 Success | Disk cleanup (all profiles)=Success (1.42 GB) | ...
LAST RUN FAILED | v1.2.0 | Service=Running | Policy=On | State=Idle | Last=2026-12-16 02:19 Failed | ...
NO SUCCESS IN 35 DAYS | v1.2.0 | Service=Running | Policy=On | State=Idle | Last=- NeverRun | 
```

Os outros prefixos são `SERVICE STOPPED` (ou outro estado do serviço), `LAST RUN INTERRUPTED`, `NOT INSTALLED` e `ERROR`.

## Adicionar conformidade personalizada (opcional)

1. Acesse **Devices** > **Compliance** > **Scripts** e selecione **Add** > **Windows 10 and later**.
2. Dê o nome `WinAutoRepair`, cole o conteúdo de `Compliance\Discover-WinAutoRepairCompliance.ps1`, defina **Run this script using the logged on credentials** como **No**, **Enforce script signature check** como **No** e **Run script in 64 bit PowerShell Host** como **Yes**, e selecione **Create**.
3. Crie ou edite uma política de conformidade do Windows. Em **Custom Compliance**, defina **Require** como **Require**, selecione o script de descoberta `WinAutoRepair` e envie o `Compliance\WinAutoRepair-ComplianceRules.json`.

| Configuração | Regra | Origem no dispositivo |
|---|---|---|
| `AgentInstalled` | igual a `true` | O `C:\Program Files\WinAutoRepair\WinAutoRepair.exe` existe |
| `ServiceRunning` | igual a `true` | O serviço `WinAutoRepair` está em execução |
| `LastRunHealthy` | igual a `true` | `LastRunResult` não é `Failed` nem `Interrupted` |
| `DaysSinceLastSuccess` | menor ou igual a `35` | Dias desde o `LastSuccessUtc`, ou desde o `FirstStartUtc` antes do primeiro sucesso; `999` quando nenhum dos dois existe |

Um dispositivo não conforme mostra no Company Portal o texto de remediação em inglês ou em português do Brasil que consta no arquivo JSON.

## Implantar uma versão mais nova pelo Intune

Se você não usa a autoatualização, ou quer que o Intune defina a build mínima de um anel:

1. Abra o aplicativo, acesse **Properties** > **App information** > **Edit**, selecione o novo `WinAutoRepair.intunewin` e salve.
2. Edite **Detection rules** e envie o `Detect-WinAutoRepair.ps1` com o `$RequiredVersion` definido para a nova versão, por exemplo `[version]'1.2.1.0'`. O script de cada versão publicada já vem com o número dela.

Os dispositivos abaixo dessa versão executam o novo MSI, que atualiza o agente no lugar e preserva o estado dele. Os dispositivos que já estão em uma versão mais nova permanecem como estão. Você pode combinar isso com a autoatualização: o Intune garante o piso e a autoatualização leva os dispositivos acima dele.

## Atualizar os modelos

O agente e os modelos não precisam mudar ao mesmo tempo. O agente 1.2 funciona com um perfil feito com os modelos da versão 1.1 e usa os padrões para as configurações que esse perfil não tem. Você só precisa dos modelos novos para mudar uma das configurações novas:

| Novidade da versão 1.2 | Padrão sem os modelos novos |
|---|---|
| [Wait until nobody is using the device](pt-BR-Politica-Esperar-o-Usuario) | Desligada |
| [Clean up when disk space is low](pt-BR-Politica-Pouco-Espaco-em-Disco) | Desligada |
| **Keep the device awake during maintenance (on AC power)** em [Power and network conditions](pt-BR-Politica-Energia-e-Rede) | Ligada |
| **Check the file system first** em [System repair](pt-BR-Politica-Reparo-do-Sistema) | Desligada |
| **Never clean these folders or files** em [Disk cleanup](pt-BR-Politica-Limpeza-de-Disco) | Vazia |

O Intune não substitui um ADMX importado. Ele recusa um arquivo alterado com o mesmo namespace; por isso, é preciso excluir antes o modelo antigo e, antes dele, os perfis que o usam. A documentação da Microsoft descreve isso em [Import custom ADMX and ADML administrative templates](https://learn.microsoft.com/intune/device-configuration/settings-catalog/import-custom-admx-templates). Por isso, a atualização é uma sequência curta:

1. Anote os valores e as atribuições dos seus perfis do WinAutoRepair. `WinAutoRepair.exe policy --json` em um dispositivo de cada anel imprime todos os valores, menos a senha de desinstalação.
2. Exclua os perfis que usam o modelo.
3. Acesse **Devices** > **Configuration** > **Import ADMX** e exclua o `WinAutoRepair.admx`. Selecione **Refresh** até ele sair da lista.
4. Importe o `WinAutoRepair.admx` e o `en-US\WinAutoRepair.adml` da versão nova, como em [Importar o modelo ADMX](#importar-o-modelo-admx).
5. Crie os perfis de novo com os mesmos valores e atribuições e defina as opções novas.

Um dispositivo que sincroniza entre as etapas 2 e 5 fica sem os valores das políticas por um tempo. Ele espera em standby: sem execução agendada, sem autoatualização e sem proteção de desinstalação. Quando o perfil novo chega, o agendamento continua na próxima ocorrência. Nenhuma execução perdida começa, e um token que o dispositivo já processou não roda de novo.

Com a Política de Grupo não existe essa sequência: copie os arquivos novos por cima dos antigos. Veja [Implantar com Política de Grupo (GPO)](pt-BR-Implantar-com-GPO#adicionar-os-modelos-ao-repositório-central).

## Remover o agente

Atribua o aplicativo como **Uninstall** ao grupo de dispositivos. Se a política [Uninstall protection](pt-BR-Politica-Protecao-de-Desinstalacao) estiver habilitada, o comando de desinstalação precisa incluir `-Password "<password>"`; caso contrário, a desinstalação termina com `1603` e o evento 1022. Outra opção é definir **Uninstall protection** como **Disabled** para o grupo, esperar a política ser aplicada e então desinstalar.

A desinstalação remove o programa, o serviço, o estado do agente em `HKLM\SOFTWARE\WinAutoRepair` e qualquer pacote de autoatualização que sobrar em `C:\Program Files\WinAutoRepair\Updates`. Os logs na pasta de logs da Intune Management Extension permanecem, assim como os valores de política, que pertencem ao Intune.

## Páginas relacionadas

- [Primeiros passos](pt-BR-Primeiros-Passos)
- [Referência de políticas](pt-BR-Referencia-de-Politicas)
- [Logs, eventos e monitoramento](pt-BR-Logs-Eventos-e-Monitoramento)
- [Solução de problemas](pt-BR-Solucao-de-Problemas)
