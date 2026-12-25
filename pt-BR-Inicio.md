[English](Home) · **Português (Brasil)**

![WinAutoRepair: reparo do Windows e limpeza de disco gerenciados por política do Intune](images/cover.png)

# WinAutoRepair

O WinAutoRepair é um agente de manutenção para Windows 11 que você implanta e configura pelo Microsoft Intune ou pela Política de Grupo (GPO). No agendamento que você definir, ele libera espaço em disco em todos os perfis de usuário do dispositivo, repara o repositório de componentes do Windows com o DISM e os arquivos protegidos do sistema com o SFC, e registra o que fez em um log no formato CMTrace, em um resumo JSON e no log de eventos Application.

O agente é um único serviço do Windows, o **WinAutoRepair Maintenance Agent**, que roda como LocalSystem. Ele nunca exibe janela, nunca faz perguntas ao usuário e nunca reinicia o dispositivo. Quando um reparo deixa uma reinicialização pendente, ele gera o evento 1004 e deixa a reinicialização por conta da sua própria política de reinicialização.

Tudo o que o agente faz é controlado por dez políticas de computador em um único modelo ADMX. Sem nenhuma política, o serviço fica instalado e ocioso. Com **Enable automatic maintenance** habilitada, ele roda no agendamento, espera as condições de energia e rede que você definir e, se você quiser, até que ninguém esteja usando o dispositivo, retoma um ciclo interrompido por uma reinicialização e pode se manter atualizado pelo feed de versões ou por uma origem que você hospeda.

Esta wiki é o manual do administrador da versão 1.2.0. Comece por [Primeiros passos](pt-BR-Primeiros-Passos) e use as páginas de política como referência de cada configuração.

Se você já usa a versão 1.1.0, leia [o que mudou](https://github.com/sesantanajr/Intune-WinAutoRepair/blob/main/CHANGELOG.pt-BR.md#120---2026-12-25) e [Atualizar os modelos](pt-BR-Implantar-com-Intune#atualizar-os-modelos). O agente se atualiza sozinho quando a política [Agent self-update](pt-BR-Politica-Autoatualizacao) está habilitada e continua funcionando com os modelos da versão 1.1.

## Download (versão 1.2.0)

| Arquivo | Para que serve |
|---|---|
| [WinAutoRepair.msi](https://github.com/sesantanajr/Intune-WinAutoRepair/releases/latest/download/WinAutoRepair.msi) | O agente, em um pacote do Windows Installer de 64 bits. Use com a GPO, em um dispositivo de laboratório ou com a sua própria ferramenta de implantação. |
| [WinAutoRepair.intunewin](https://github.com/sesantanajr/Intune-WinAutoRepair/releases/latest/download/WinAutoRepair.intunewin) | O aplicativo Win32 do Intune. Contém o `WinAutoRepair.msi` e o `Uninstall-WinAutoRepair.ps1`. |
| [WinAutoRepair.admx](https://github.com/sesantanajr/Intune-WinAutoRepair/releases/latest/download/WinAutoRepair.admx) | Definições de política. Importe no Intune ou copie para o Repositório Central (Central Store) da Política de Grupo. |
| [WinAutoRepair.adml](https://github.com/sesantanajr/Intune-WinAutoRepair/releases/latest/download/WinAutoRepair.adml) | Texto das políticas em inglês (en-US). Acompanha o ADMX. |
| [WinAutoRepair-ADMX.zip](https://github.com/sesantanajr/Intune-WinAutoRepair/releases/latest/download/WinAutoRepair-ADMX.zip) | Os dois arquivos do modelo no layout do Repositório Central: `WinAutoRepair.admx` e `en-US\WinAutoRepair.adml`. |
| [WinAutoRepair-IntuneScripts.zip](https://github.com/sesantanajr/Intune-WinAutoRepair/releases/latest/download/WinAutoRepair-IntuneScripts.zip) | Scripts de detecção e desinstalação do aplicativo Win32, o par de scripts de Remediations e o script de conformidade personalizada (custom compliance) com o arquivo de regras. |
| [SHA256SUMS.txt](https://github.com/sesantanajr/Intune-WinAutoRepair/releases/latest/download/SHA256SUMS.txt) | Hash SHA-256 de cada arquivo da versão. |

A versão também inclui o `WinAutoRepair-update.json`, o manifesto que os agentes leem quando a política [Agent self-update](pt-BR-Politica-Autoatualizacao) está habilitada. Você não precisa baixá-lo.

Para conferir um download, compare o hash dele com a linha do mesmo arquivo em `SHA256SUMS.txt`:

```powershell
(Get-FileHash .\WinAutoRepair.intunewin -Algorithm SHA256).Hash.ToLower()
Select-String -Path .\SHA256SUMS.txt -Pattern 'WinAutoRepair.intunewin'
```

Os arquivos da versão também têm um atestado de procedência do build (build provenance attestation). Ele prova que o fluxo de publicação deste repositório os gerou a partir do código marcado com a tag. Confira com a [GitHub CLI](https://cli.github.com):

```powershell
gh attestation verify .\WinAutoRepair.intunewin --repo sesantanajr/Intune-WinAutoRepair
```

## Requisitos

- Windows 11, versão 24H2 (build 26100) ou posterior, 64 bits (x64). O MSI se recusa a instalar em uma build anterior e retorna o erro 1603.
- .NET Framework 4.8 ou posterior. O Windows 11 24H2 já inclui o 4.8.1.
- Microsoft Intune (aplicativos Win32 e Imported Administrative templates) ou Política de Grupo do Active Directory.

## Como esta wiki está organizada

**Implantar**

- [Primeiros passos](pt-BR-Primeiros-Passos): instale o agente em um dispositivo de teste, importe o modelo e confira uma primeira execução de auditoria.
- [Implantar com o Intune](pt-BR-Implantar-com-Intune): o aplicativo Win32, a importação do ADMX, o perfil de configuração, as atribuições, as Remediations e a conformidade personalizada.
- [Implantar com Política de Grupo (GPO)](pt-BR-Implantar-com-GPO): Repositório Central (Central Store), configurações da GPO e implantação do MSI.

**Configurar** (uma página por política)

| Política | O que controla |
|---|---|
| [Enable automatic maintenance](pt-BR-Politica-Manutencao-Automatica) | Ativa a manutenção agendada e seleciona o modo de operação. |
| [Maintenance schedule](pt-BR-Politica-Agendamento) | Quando a manutenção agendada roda, o atraso aleatório por dispositivo e a recuperação da execução perdida (catch-up). |
| [Run maintenance now (on demand)](pt-BR-Politica-Executar-Agora) | Uma execução nos dispositivos de destino para cada novo token de execução. |
| [Power and network conditions](pt-BR-Politica-Energia-e-Rede) | Energia da tomada, nível da bateria, Economia de bateria, redes limitadas e manter o dispositivo acordado. |
| [Wait until nobody is using the device](pt-BR-Politica-Esperar-o-Usuario) | Segura uma execução enquanto alguém está usando o dispositivo. |
| [System repair (DISM and SFC)](pt-BR-Politica-Reparo-do-Sistema) | De onde o DISM obtém os arquivos de reparo e uma verificação do sistema de arquivos antes do reparo. |
| [Disk cleanup](pt-BR-Politica-Limpeza-de-Disco) | O que a limpeza remove, qual idade os arquivos precisam ter e em quais pastas ela não mexe. |
| [Clean up when disk space is low](pt-BR-Politica-Pouco-Espaco-em-Disco) | Uma limpeza fora do agendamento quando a unidade do sistema fica sem espaço. |
| [Agent self-update](pt-BR-Politica-Autoatualizacao) | De onde o agente obtém novas versões, fixação de versão, assinante e agendamento. |
| [Uninstall protection](pt-BR-Politica-Protecao-de-Desinstalacao) | Uma senha para remover o agente. |

A [Referência de políticas](pt-BR-Referencia-de-Politicas) lista todas as configurações das dez políticas em uma única tabela.

**Operar**

- [Logs, eventos e monitoramento](pt-BR-Logs-Eventos-e-Monitoramento): arquivos de log, IDs de evento, o JSON de resumo, Remediations e conformidade.
- [Linha de comando](pt-BR-Linha-de-Comando): comandos e códigos de saída do `WinAutoRepair.exe`.
- [Solução de problemas](pt-BR-Solucao-de-Problemas): sintomas, causas e correções, com o texto exato dos logs e eventos.
- [Perguntas frequentes](pt-BR-Perguntas-Frequentes)

**Entender**

- [Como funciona](pt-BR-Como-Funciona): o serviço, a ordem de um ciclo, pontos de controle e retomada, regras de proteção e o fluxo da autoatualização.
- [Segurança](pt-BR-Seguranca): em que o agente confia e como ele se protege.
- [Compilar o código-fonte](pt-BR-Compilar-o-Codigo)
