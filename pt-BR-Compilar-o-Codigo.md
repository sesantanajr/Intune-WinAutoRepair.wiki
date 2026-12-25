[English](Building-from-Source) · **Português (Brasil)**

# Compilar o código-fonte

Esta página é para quem contribui com o projeto e para organizações que compilam e assinam a própria cópia do agente. Ela cobre as ferramentas necessárias, o script de compilação, os testes e como uma versão é publicada.

## Requisitos

- Windows 10 ou 11, ou Windows Server, com o Windows PowerShell 5.1.
- O [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0). Os assemblies de referência do .NET Framework 4.8 e o SDK do WiX Toolset v5 vêm do NuGet durante a compilação; você não precisa instalá-los separadamente.
- Acesso à internet na primeira compilação, para restaurar os pacotes NuGet e baixar o `IntuneWinAppUtil.exe`.

Os testes de unidade também rodam no Linux e no macOS com o mesmo SDK, somente no .NET 10.

## Estrutura do repositório

| Pasta | Conteúdo |
|---|---|
| `src/WinAutoRepair.Core` | O mecanismo: modelo de política, agendador, limpeza, reparo, autoatualização e log. Tem como alvo o .NET Framework 4.8 e o .NET 10, este somente para os testes. |
| `src/WinAutoRepair.Agent` | `WinAutoRepair.exe`: o serviço do Windows e a linha de comando (.NET Framework 4.8, x64). |
| `installer` | O projeto WiX v5 que gera o `WinAutoRepair.msi`. |
| `ADMX` | `WinAutoRepair.admx` e `en-US\WinAutoRepair.adml`. |
| `Intune` | Scripts de detecção, desinstalação, Remediations e conformidade. |
| `tests` | Testes xUnit (`WinAutoRepair.Core.Tests`) e testes de ponta a ponta em Pester (`Integration.Windows.Tests.ps1`). |
| `tools` | `Build-Release.ps1`, `New-ReleaseNotes.ps1`, `New-PolicyReference.py` e as ferramentas de captura de tela. |
| `docs` | Arquitetura, referência de políticas e, em `docs/decisions`, os motivos das decisões maiores. |

A versão do produto é definida uma só vez, em `WarVersion` no `Directory.Build.props`. O executável, a DLL e o MSI a herdam de lá.

## Compilar

```powershell
git clone https://github.com/sesantanajr/Intune-WinAutoRepair.git
cd Intune-WinAutoRepair
.\tools\Build-Release.ps1
```

O script executa quatro etapas:

1. Compila o `WinAutoRepair.Agent` (Release, net48, x64).
2. Compila o `WinAutoRepair.msi` com o WiX v5.
3. Baixa o `IntuneWinAppUtil.exe` versão 1.8.7 do repositório da Microsoft, confere o arquivo com um hash fixado e empacota o MSI e o `Uninstall-WinAutoRepair.ps1` em `WinAutoRepair.intunewin`.
4. Grava `WinAutoRepair-update.json`, `WinAutoRepair-ADMX.zip`, `WinAutoRepair-IntuneScripts.zip` e `SHA256SUMS.txt`.

Os arquivos vão para `.\dist`, que o script esvazia antes.

| Parâmetro | Uso |
|---|---|
| `-OutputDirectory <path>` | Outra pasta de saída. |
| `-SkipIntuneWin` | Pula a etapa 3, para compilações só do MSI mais rápidas. |
| `-Repository <owner/name>` | O repositório gravado na URL de download do `WinAutoRepair-update.json`. Por padrão, usa `GITHUB_REPOSITORY` no GitHub Actions; fora dele, `sesantanajr/Intune-WinAutoRepair`. |
| `-Version <x.y.z>` | Compila uma versão diferente sem editar o `Directory.Build.props`, por exemplo um pacote de teste para a autoatualização. |

## Testar

```powershell
dotnet test WinAutoRepair.sln -c Release
```

No Windows, os testes rodam duas vezes: no .NET Framework 4.8, o runtime do agente, e no .NET 10. Eles cobrem o modelo de política e o ADMX, o agendador e o relógio do dispositivo, a limpeza e a proteção de desinstalação, os resultados do DISM, do SFC e do chkdsk em vários idiomas, a autoatualização e as verificações de energia e de uso do dispositivo. Eles não alteram a máquina.

O `tests\Integration.Windows.Tests.ps1` instala o MSI, aplica políticas, executa reparos reais de DISM e SFC, interrompe e retoma um ciclo, atualiza a versão 1.1.0 publicada para a build nova, atualiza a build nova a partir de uma origem local e testa a proteção de desinstalação. Ele altera a máquina em que roda e precisa ser executado como SYSTEM. Execute-o somente em uma máquina virtual descartável. O pipeline de CI o executa em runners novos hospedados pelo GitHub: o Windows Server 2025, que tem o número de build do Windows 11 24H2, e o Windows 11 em Arm, onde o Windows emula o agente x64.

Os scripts do PowerShell precisam passar no PSScriptAnalyzer com as configurações do repositório:

```powershell
Invoke-ScriptAnalyzer -Path . -Recurse -Settings .\PSScriptAnalyzerSettings.psd1
```

## Compilar e assinar a sua própria cópia

Para distribuir uma build assinada pela sua organização:

1. Troque `-Repository` pelo seu fork ou hospede os arquivos na sua própria origem.
2. Execute `Build-Release.ps1 -SkipIntuneWin`.
3. Assine o `WinAutoRepair.msi` com o seu certificado de assinatura de código, por exemplo com `signtool sign /fd SHA256 /tr <timestamp URL> /td SHA256`.
4. Recalcule os hashes depois de assinar: a assinatura altera o arquivo, então o `sha256` no `WinAutoRepair-update.json` e a linha no `SHA256SUMS.txt` precisam ser atualizados.
5. Gere o `.intunewin` a partir do MSI assinado com o `IntuneWinAppUtil.exe`.
6. Defina **Signer certificate thumbprint (optional):** na política [Agent self-update](pt-BR-Politica-Autoatualizacao) para os dispositivos que usam a sua origem.

Não altere o `UpgradeCode` em `installer\Package.wxs`. A autoatualização do agente e o script de desinstalação do Intune identificam o produto por ele.

## Publicar uma versão

As versões são geradas pelo GitHub Actions. Enviar uma tag `v<version>` que corresponda a `WarVersion` executa os testes, compila os arquivos, atesta a procedência deles e os publica como uma versão no GitHub, incluindo o `WinAutoRepair-update.json` da autoatualização. As notas da versão vêm da seção dela em `CHANGELOG.md` e `CHANGELOG.pt-BR.md`. Uma tag que não corresponde a `WarVersion`, ou uma versão sem seção nos dois arquivos, faz o workflow falhar.

## Páginas relacionadas

- [Como funciona](pt-BR-Como-Funciona)
- [Como contribuir](https://github.com/sesantanajr/Intune-WinAutoRepair/blob/main/CONTRIBUTING.pt-BR.md)
