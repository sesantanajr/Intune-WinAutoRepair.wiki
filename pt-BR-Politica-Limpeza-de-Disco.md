[English](Policy-Disk-Cleanup) · **Português (Brasil)**

# Limpeza de disco

Esta política define o que a limpeza de disco remove e qual deve ser a idade mínima de um arquivo para ser apagado. A limpeza roda nos ciclos **Full** e **Disk cleanup only**, abrange todos os perfis de usuário do dispositivo e apaga somente de uma lista fixa de locais de arquivos temporários, caches, dumps e logs, descrita nesta página.

## O que a política controla

- Quais grupos de limpeza são executados: arquivos temporários, caches de navegador, arquivos do Windows Update, relatórios de erro e dumps, caches do sistema e a Lixeira vêm ativados por padrão; a instalação anterior do Windows, os pacotes de drivers antigos e a redefinição da base do repositório de componentes vêm desativados.
- Por quanto tempo os itens ficam na Lixeira.
- A idade mínima dos arquivos temporários, de cache e de log.
- Pastas e arquivos em que a limpeza não mexe.

A limpeza tem três partes:

1. **O limpador nativo** percorre as pastas de cada grupo em todos os perfis de usuário listados no Registro (contas locais, de domínio e do Microsoft Entra ID, com sessão iniciada ou não), as pastas temporárias do Windows e das contas de serviço e a Lixeira de todas as unidades fixas.
2. **Os manipuladores da Limpeza de Disco do Windows** dos grupos selecionados são executados por `cleanmgr.exe /sagerun:4242`, somente dentro do serviço SYSTEM.
3. **A limpeza do repositório de componentes**, `DISM /Online /Cleanup-Image /StartComponentCleanup`, roda após o reparo, no máximo uma vez a cada 7 dias.

## Onde encontrar

| Ferramenta | Caminho |
|---|---|
| Intune | **Devices** > **Configuration** > seu perfil de Modelos Administrativos importados (**Imported Administrative templates**) > **Configuration settings** > **Computer Configuration** > **WinAutoRepair** > **Disk cleanup** |
| Política de Grupo (GPO) | **Computer Configuration** > **Policies** > **Administrative Templates** > **WinAutoRepair** > **Disk cleanup** |

Chave do Registro: `HKLM\SOFTWARE\Policies\WinAutoRepair\Cleanup`

## Configurações

| Configuração | Valores permitidos | Padrão | Valor do Registro |
|---|---|---|---|
| Estado da política | **Enabled**, **Disabled**, **Not configured** | Not configured | `Configured` (REG_DWORD): `1` Enabled, `0` Disabled |
| Temporary files | marcada (`1`), desmarcada (`0`) | marcada | `TempFiles` (REG_DWORD) |
| Browser caches | marcada, desmarcada | marcada | `BrowserCaches` (REG_DWORD) |
| Windows Update files and component store cleanup | marcada, desmarcada | marcada | `WindowsUpdateFiles` (REG_DWORD) |
| Error reports, crash dumps and setup logs | marcada, desmarcada | marcada | `ErrorReportsAndLogs` (REG_DWORD) |
| System caches (thumbnails, shaders, Defender history) | marcada, desmarcada | marcada | `SystemCaches` (REG_DWORD) |
| Recycle Bin | marcada, desmarcada | marcada | `RecycleBin` (REG_DWORD) |
| Recycle Bin: remove items deleted more than N days ago (0-365, 0 = all): | 0 a 365 | `30` | `RecycleBinMinAgeDays` (REG_DWORD) |
| Previous Windows installation (Windows.old; removes rollback) | marcada, desmarcada | desmarcada | `PreviousWindowsInstallation` (REG_DWORD) |
| Old driver packages | marcada, desmarcada | desmarcada | `DriverPackages` (REG_DWORD) |
| Reset base of the component store (updates can no longer be uninstalled) | marcada, desmarcada | desmarcada | `ResetBase` (REG_DWORD) |
| Keep temporary, cache and log files newer than N days (0-30): | 0 a 30 | `2` | `MinFileAgeDays` (REG_DWORD) |
| Never clean these folders or files (full paths separated by ;): | Texto de até 1024 caracteres. Veja [Deixar pastas fora da limpeza](#deixar-pastas-fora-da-limpeza). | vazio | `ExcludedPaths` (REG_SZ) |

## Enabled, Disabled e Not configured

**Enabled**: a limpeza usa as caixas de seleção e os valores acima. Com todos os grupos desmarcados, o limpador nativo e os manipuladores não fazem nada.

**Disabled** e **Not configured**: todos os grupos ficam ativos, exceto **Previous Windows installation**, **Old driver packages** e **Reset base**. Os itens da Lixeira são removidos após 30 dias e os demais arquivos, após 2 dias. Nenhuma pasta fica de fora.

## O que cada grupo remove

`%SystemRoot%` normalmente é `C:\Windows`. *Cada perfil* significa todas as pastas sob o caminho de perfil de cada conta em `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProfileList`.

| Grupo | Limpador nativo | Manipuladores da Limpeza de Disco |
|---|---|---|
| Temporary files | `%SystemRoot%\Temp`, `%SystemRoot%\SystemTemp`, as pastas Temp dos perfis SYSTEM, LocalService e NetworkService e `AppData\Local\Temp` de cada perfil | Temporary Files, Temporary Setup Files, Active Setup Temp Folders, Old ChkDsk Files, Temporary Sync Files, Downloaded Program Files |
| Browser caches | Em cada perfil: `Cache`, `Code Cache`, `GPUCache` e os caches do Dawn de todos os perfis do Microsoft Edge, Google Chrome e Brave, além de `ShaderCache`, `GrShaderCache` e `GraphiteDawnCache` deles; as mesmas pastas do novo Microsoft Teams e do novo Outlook; `cache2` do Firefox; `AppData\Local\Microsoft\Windows\INetCache` | Internet Cache Files, Offline Pages Files |
| Windows Update files and component store cleanup | `%SystemRoot%\SoftwareDistribution\Download`, somente enquanto o Windows Update não estiver instalando nada e não houver reinicialização pendente, e somente arquivos com pelo menos 3 dias | Delivery Optimization Files, BranchCache. Também habilita a limpeza do repositório de componentes. |
| Error reports, crash dumps and setup logs | `ReportArchive`, `ReportQueue` e `Temp` do Windows Error Reporting em `%ProgramData%\Microsoft\Windows\WER`, `ReportArchive` e `ReportQueue` de cada perfil, `AppData\Local\CrashDumps` de cada perfil, `%SystemRoot%\Minidump`, `*.dmp` em `%SystemRoot%\LiveKernelReports`, `%SystemRoot%\MEMORY.DMP` e logs `CbsPersist_*` com pelo menos 7 dias em `%SystemRoot%\Logs\CBS` | Windows Error Reporting Files, System error memory dump files, System error minidump files, Setup Log Files, Windows Upgrade Log Files, Feedback Hub Archive log files, Diagnostic Data Viewer database files |
| System caches | Em cada perfil: `thumbcache_*.db` e `iconcache_*.db` (de qualquer idade; o Windows os recria), `D3DSCache` e os caches de shader da NVIDIA, AMD e Intel em `AppData\Local` | D3D Shader Cache, Windows Defender, RetailDemo Offline Content |
| Recycle Bin | `$Recycle.Bin` de cada usuário em cada unidade fixa: itens excluídos há mais de N dias, pela data de exclusão | Nenhum |
| Previous Windows installation | Nenhum | Previous Installations, Upgrade Discarded Files, Windows ESD installation files |
| Old driver packages | Nenhum | Device Driver Packages |
| Reset base | Adiciona `/ResetBase` à limpeza do repositório de componentes | Nenhum |

A limpeza de navegadores remove somente pastas de cache. Cookies, senhas salvas, histórico, favoritos e extensões ficam em outros locais do perfil do navegador e nunca são alterados.

A idade mínima dos arquivos vale para o limpador nativo. Um arquivo é considerado antigo o bastante quando a data de criação e a data da última gravação são mais antigas que o limite. Os manipuladores da Limpeza de Disco aplicam as próprias regras do Windows. Uma pasta vazia também só é removida quando é mais antiga que o limite; assim, uma pasta que um instalador acabou de criar permanece.

## Deixar pastas fora da limpeza

Alguns aplicativos guardam arquivos de trabalho em uma pasta temporária e esperam encontrá-los dias depois. Liste essas pastas ou arquivos em **Never clean these folders or files (full paths separated by ;):**. A configuração precisa da versão 1.2 ou posterior do agente e dos modelos.

| Entrada | O que ela protege |
|---|---|
| `C:\Windows\Temp\Contoso` | A pasta e tudo o que está dentro dela |
| `%LOCALAPPDATA%\Temp\ContosoApp` | Essa pasta em todos os perfis de usuário |
| `C:\Windows\Temp\*.trace` | Os arquivos com essa extensão diretamente em `C:\Windows\Temp` |
| `C:\Users\kiosk*` | Os perfis cujo nome de pasta começa com `kiosk` |

- Cada entrada é um caminho local completo que começa com a letra da unidade. `*` e `?` valem dentro de um nome, nunca atravessam uma `\`.
- `%USERPROFILE%`, `%LOCALAPPDATA%`, `%APPDATA%`, `%USERNAME%` e `%TEMP%` representam as pastas de todos os usuários, porque o agente roda como SYSTEM. `%TEMP%` também cobre `C:\Windows\Temp`. Variáveis da máquina, como `%SystemRoot%` e `%ProgramData%`, funcionam normalmente.
- Uma entrada que não é um caminho local completo não protege nada. O agente avisa no log e em `WinAutoRepair.exe policy`.
- Os manipuladores da Limpeza de Disco do Windows não conseguem pular uma única pasta. Quando um caminho excluído fica dentro de uma pasta que um manipulador limpa, o manipulador inteiro é ignorado, e o limpador nativo faz a parte que consegue.
- A limpeza do repositório de componentes não é afetada.

## Regras de segurança

O agente roda como SYSTEM, mas a maioria dessas pastas pertence a usuários; por isso, o limpador nativo segue regras rígidas:

- Apaga somente dentro das pastas e dos padrões de arquivo acima. Remove subpastas que ficaram vazias, mas nunca a pasta que está sendo limpa.
- Nunca segue um link simbólico nem uma junction. Um link dentro de uma pasta de limpeza não é aberto. O próprio link é removido quando tem idade suficiente, e o destino nunca é tocado.
- Cada arquivo é aberto, verificado e excluído pelo mesmo handle. Um arquivo que é um reparse point, ou que tem mais de um hard link, é ignorado.
- Uma pasta de limpeza redirecionada, por uma junction na própria pasta ou em uma pasta pai, como `AppData`, é ignorada, com um aviso no log.
- Arquivos em uso ou bloqueados são ignorados e contados como `in use/skipped`.
- No modo **Audit only**, ele mede o que apagaria e não apaga nada.

## Onde cada parte é executada

| Parte | Execuções agendadas, sob demanda e `trigger` (serviço SYSTEM) | `WinAutoRepair.exe run` em um console elevado |
|---|---|---|
| Limpador nativo | Sim | Sim |
| Manipuladores da Limpeza de Disco | Sim, por até 60 minutos | Ignorados |
| Limpeza do repositório de componentes | Sim | Sim |

O `cleanmgr.exe` foi feito para uma sessão interativa e pode travar em uma janela oculta fora do serviço SYSTEM; por isso, uma execução pelo console o ignora. **Previous Windows installation** e **Old driver packages** existem somente como manipuladores: só têm efeito nas execuções do serviço.

A limpeza do repositório de componentes roda após o reparo, nos ciclos **Full** e **Disk cleanup only**, quando **Windows Update files and component store cleanup** ou **Reset base** está marcada. Ela roda no máximo uma vez a cada 7 dias, nunca com uma reinicialização pendente, e pode levar até 120 minutos.

## Configurar no Intune

1. Abra o perfil em **Configuration settings** e vá até **Computer Configuration** > **WinAutoRepair** > **Disk cleanup**.
2. Selecione **Enabled**.
3. Marque os grupos desejados. O formulário abre com os padrões.
4. Defina **Recycle Bin: remove items deleted more than N days ago (0-365, 0 = all):** e **Keep temporary, cache and log files newer than N days (0-30):**.
5. Marque **Previous Windows installation**, **Old driver packages** ou **Reset base** somente depois de ler os cenários abaixo.
6. Se um aplicativo precisar, informe a pasta dele em **Never clean these folders or files (full paths separated by ;):**.
7. Selecione **OK** e salve o perfil.

![Limpeza de disco com os grupos e os valores padrão, com os modelos da versão 1.1](images/intune/09-cleanup.png)

O mesmo formulário no editor de Política de Grupo, com a configuração que a versão 1.2 acrescenta:

![Limpeza de disco no editor de Política de Grupo](images/screens/gpedit-cleanup.png)

## Cenários

### Notebooks com SSDs pequenos

Mantenha os padrões e reduza a retenção:

| Configuração | Valor |
|---|---|
| Recycle Bin: remove items deleted more than N days ago | `7` |
| Keep temporary, cache and log files newer than N days | `1` |

### Recuperar o espaço do Windows.old após uma atualização de recursos

O `Windows.old` pode ocupar vários gigabytes e é o único caminho de volta para a versão anterior do Windows. Depois que a atualização for validada em um anel:

1. Crie um grupo com os dispositivos desse anel.
2. Em um perfil para esse grupo, ative **Disk cleanup** com os padrões mais **Previous Windows installation (Windows.old; removes rollback)**.
3. Após um ciclo, confira a etapa `Windows Disk Cleanup handlers` no resumo e depois reverta o perfil.

Depois disso, **Settings** > **System** > **Recovery** > **Go back** deixa de estar disponível nesses dispositivos.

### Um aplicativo que guarda o trabalho em uma pasta temporária

Um aplicativo de digitalização guarda trabalhos inacabados em `AppData\Local\Temp\ScanJobs` de cada usuário, e a limpeza padrão os remove depois de dois dias. Exclua essa pasta da limpeza em vez de desligar **Temporary files** para todo mundo:

| Configuração | Valor |
|---|---|
| Never clean these folders or files | `%LOCALAPPDATA%\Temp\ScanJobs` |

### Desenvolvedores que dependem de caches de navegador

Quem desenvolve aplicativos web locais pode não querer que os caches sejam limpos toda semana. Desmarque **Browser caches** em um perfil para os dispositivos dessas pessoas e mantenha os outros grupos.

## O que aparece no dispositivo

Uma limpeza no log (componentes `Cleanup`, `Cleanmgr` e `DISM`):

```text
Disk cleanup (all profiles): Freed 1.42 GB in 9184 files across 3 profile(s) (TempFiles 611.7 MB; BrowserCaches 488.3 MB; ErrorReportsAndLogs 196.4 MB; SystemCaches 84.6 MB; RecycleBin 71.4 MB); 41 in use/skipped. (52s)
Handlers (14): Active Setup Temp Folders; BranchCache; D3D Shader Cache; ...
Windows Disk Cleanup handlers: Success - Freed 87.9 MB (14 handlers). (1m48s)
Component store cleanup (WinSxS): Success - Superseded components removed (431.6 MB freed). (6m05s)
Total space freed: 1.93 GB
```

Outras linhas que podem aparecer:

```text
Windows Update download cache skipped: servicing is busy or a restart is pending.
Cleanup folder skipped: C:\Users\anna\AppData\Local\Temp (it is a junction or symbolic link); links are never followed.
Disk Cleanup handlers run only in the SYSTEM service (use 'WinAutoRepair.exe trigger').
Handlers skipped because they work in an excluded folder: Temporary Files
```

No modo **Audit only**, a etapa é `Disk cleanup estimate (all profiles)` e o detalhe começa com `Would free`. Com log detalhado, cada pasta ganha uma linha própria com o número de arquivos, o tamanho e os arquivos ignorados.

![Uma execução pelo console de WinAutoRepair.exe run --cleanup-only --force](images/screens/console-run.png)

## Casos especiais e limites

- A estimativa da auditoria cobre somente o limpador nativo. Os manipuladores e a limpeza do repositório de componentes são medidos pela variação do espaço livre na unidade do sistema enquanto rodam; portanto, outra atividade de disco ao mesmo tempo afeta os números deles.
- Arquivos com caminho de mais de 260 caracteres são limpos como qualquer outro.
- A Lixeira de unidades removíveis não é limpa. Somente as unidades fixas são.
- **Reset base** não pode ser desfeito: as atualizações instaladas naquele momento não podem mais ser desinstaladas.
- Os manipuladores são interrompidos após 60 minutos; a etapa então termina como aviso, com o espaço liberado até aquele ponto.
- O `cleanmgr.exe` não existe em algumas edições. A etapa é então ignorada com `cleanmgr.exe is not present on this edition.`
- O agente marca seus manipuladores com o valor `StateFlags4242` em `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\VolumeCaches`. A desinstalação do agente remove esses valores.

## Páginas relacionadas

- [Enable automatic maintenance](pt-BR-Politica-Manutencao-Automatica)
- [Clean up when disk space is low](pt-BR-Politica-Pouco-Espaco-em-Disco)
- [System repair (DISM and SFC)](pt-BR-Politica-Reparo-do-Sistema)
- [Como funciona](pt-BR-Como-Funciona)
- [Solução de problemas](pt-BR-Solucao-de-Problemas)
