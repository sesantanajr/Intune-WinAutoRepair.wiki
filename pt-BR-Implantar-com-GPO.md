[English](Deploy-with-Group-Policy) · **Português (Brasil)**

# Implantar com Política de Grupo (GPO)

Esta página cobre dispositivos ingressados no domínio e gerenciados pela Política de Grupo (GPO) do Active Directory: os modelos no Repositório Central (Central Store), uma GPO com as configurações do WinAutoRepair e a instalação do `WinAutoRepair.msi`. O agente lê os mesmos valores do Registro, sejam eles entregues pela Política de Grupo ou pelo Intune, então todas as páginas de política desta wiki se aplicam.

## Adicionar os modelos ao Repositório Central

O Group Policy Management Editor lê os modelos do Repositório Central, `\\<domain>\SYSVOL\<domain>\Policies\PolicyDefinitions`. Copie para lá os dois arquivos do `WinAutoRepair-ADMX.zip`:

```powershell
$store = "\\$env:USERDNSDOMAIN\SYSVOL\$env:USERDNSDOMAIN\Policies\PolicyDefinitions"
Expand-Archive .\WinAutoRepair-ADMX.zip -DestinationPath .\WinAutoRepair-ADMX -Force
Copy-Item .\WinAutoRepair-ADMX\WinAutoRepair.admx $store
Copy-Item .\WinAutoRepair-ADMX\en-US\WinAutoRepair.adml (Join-Path $store 'en-US')
```

O modelo não precisa de nenhum outro arquivo ADMX. Só o ADML en-US é fornecido; o editor recorre a ele em estações de trabalho com outro idioma de exibição. Se o seu domínio não tem um Repositório Central, o editor lê `C:\Windows\PolicyDefinitions` no computador em que você o executa, e é nesse caminho que você precisa copiar os arquivos.

Para atualizar os modelos, copie os dois arquivos da versão nova por cima dos antigos. As GPOs existentes mantêm as configurações, e as políticas e opções novas aparecem na próxima vez que o editor for aberto.

## Configurar as políticas em uma GPO

1. No **Group Policy Management** (Console de Gerenciamento de Política de Grupo, GPMC), crie uma GPO como `WinAutoRepair - Pilot` e vincule-a à UO que contém as contas de computador do piloto.
2. Edite a GPO e acesse **Computer Configuration** > **Policies** > **Administrative Templates** > **WinAutoRepair**.
3. Abra cada política de que você precisa, selecione **Enabled**, defina as opções e selecione **OK**.

![Editor de Política de Grupo com a categoria WinAutoRepair e suas dez políticas](images/screens/gpedit-tree.png)

As opções, os padrões e o texto de ajuda são os mesmos do Intune. As páginas de política mostram a caixa de diálogo do editor da maioria das políticas.

Quando a GPO chega a um computador (na próxima atualização em segundo plano ou depois de `gpupdate /target:computer`), a Política de Grupo grava os valores em `HKLM\SOFTWARE\Policies\WinAutoRepair`. O agente monitora essa chave e aplica uma mudança cerca de 10 segundos depois que o último valor foi gravado; assim, ele nunca age com uma política gravada pela metade. Não é preciso reiniciar o computador nem o serviço.

## Instalar o MSI

O `WinAutoRepair.msi` é um pacote de 64 bits, por computador (per-machine), que instala em modo silencioso:

```bat
msiexec /i "\\fileserver\Software\WinAutoRepair\WinAutoRepair.msi" /qn /norestart /l*v "C:\Windows\Temp\WinAutoRepair-install.log"
```

| Propriedade | Valor | Efeito |
|---|---|---|
| `INSTALL_LOCAL_ADMX` | `1` | Também copia `WinAutoRepair.admx` e `en-US\WinAutoRepair.adml` para `C:\Windows\PolicyDefinitions`, para que o `gpedit.msc` no dispositivo mostre as políticas. A escolha fica armazenada em `HKLM\SOFTWARE\WinAutoRepair\InstallLocalAdmx` e é reaproveitada por builds posteriores, inclusive nas autoatualizações; um valor na linha de comando tem precedência. |
| `UNINSTALL_PASSWORD` | A senha em texto simples | Necessária para remover o agente enquanto a política [Uninstall protection](pt-BR-Politica-Protecao-de-Desinstalacao) está ativa. A propriedade fica oculta no log do MSI. |

O MSI sempre mantém uma cópia de referência dos modelos em `C:\Program Files\WinAutoRepair\PolicyDefinitions`. Ele se recusa a instalar em builds anteriores à 26100 (código de saída `1603`) e nunca reinicia o dispositivo.

### Instalar com um script de inicialização do computador

Um script de inicialização roda como SYSTEM e acessa o compartilhamento com a conta do computador; por isso, conceda acesso de leitura a **Domain Computers** no compartilhamento e na pasta. Este script de inicialização em PowerShell instala o agente quando ele não existe ou está mais antigo que a versão definida:

```powershell
$source  = '\\fileserver\Software\WinAutoRepair\WinAutoRepair.msi'
$minimum = [version]'1.2.0.0'
$exe = Join-Path $env:ProgramFiles 'WinAutoRepair\WinAutoRepair.exe'
$installed = if (Test-Path -LiteralPath $exe) { [version](Get-Item -LiteralPath $exe).VersionInfo.FileVersion } else { $null }
if (-not $installed -or $installed -lt $minimum) {
    $log = Join-Path $env:windir 'Temp\WinAutoRepair-install.log'
    Start-Process msiexec.exe -Wait -ArgumentList "/i `"$source`" /qn /norestart /l*v `"$log`""
}
```

Adicione-o em **Computer Configuration** > **Policies** > **Windows Settings** > **Scripts (Startup/Shutdown)** > **Startup** > **PowerShell Scripts**, na mesma GPO ou em outra. O Configuration Manager ou qualquer outra ferramenta que instale pacotes MSI como SYSTEM funciona do mesmo jeito.

> [!IMPORTANT]
> A instalação de software da Política de Grupo (Group Policy Software Installation) acompanha um pacote pelo código de produto, e cada build do `WinAutoRepair.msi` tem um novo. Depois que um dispositivo passa para uma build mais nova pela política [Agent self-update](pt-BR-Politica-Autoatualizacao), a atribuição de software deixa de reconhecê-lo e pode tentar instalar de novo o pacote original, que o Windows Installer recusa como downgrade. Se você habilitar a autoatualização, instale o MSI com uma verificação de versão, como no script acima.

## Testar em um computador com a Política de Grupo local

Para um dispositivo de laboratório sem domínio:

1. Instale o MSI com `INSTALL_LOCAL_ADMX=1`.
2. Abra o `gpedit.msc` e acesse **Computer Configuration** > **Administrative Templates** > **WinAutoRepair**.
3. Configure as políticas. A Política de Grupo local as grava na mesma chave do Registro.

## Conferir se as políticas são aplicadas

Execute estes comandos em um prompt elevado em um computador de destino:

```powershell
gpupdate /target:computer /force
gpresult /scope computer /h "$env:TEMP\gpresult.html"
Get-ItemProperty HKLM:\SOFTWARE\Policies\WinAutoRepair
& "$env:ProgramFiles\WinAutoRepair\WinAutoRepair.exe" policy
```

A GPO precisa aparecer em **Applied GPOs** no relatório. O `policy` imprime os valores que o agente usa depois dos padrões e das verificações de intervalo; a senha de desinstalação nunca é impressa.

![HKLM\SOFTWARE\Policies\WinAutoRepair no Editor do Registro](images/screens/regedit.png)

## Proteger a senha de desinstalação

A Política de Grupo armazena cada valor de política no arquivo `Registry.pol` da GPO, no SYSVOL, que usuários autenticados podem ler com as permissões padrão de GPO. Grave a senha de desinstalação como hash SHA-256 (`sha256:<64 hex characters>`) para que a senha em texto simples não fique armazenada ali. A política [Uninstall protection](pt-BR-Politica-Protecao-de-Desinstalacao) mostra como calculá-lo.

## Páginas relacionadas

- [Referência de políticas](pt-BR-Referencia-de-Politicas)
- [Implantar com o Intune](pt-BR-Implantar-com-Intune)
- [Linha de comando](pt-BR-Linha-de-Comando)
- [Solução de problemas](pt-BR-Solucao-de-Problemas)
