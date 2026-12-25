[English](Security) · **Português (Brasil)**

# Segurança

O agente é executado como LocalSystem em cada dispositivo gerenciado, exclui arquivos em perfis de usuário e pode instalar pacotes MSI. Esta página descreve no que ele confia, como limita o que faz e onde a proteção dele termina. Para relatar uma vulnerabilidade, veja [SECURITY.pt-BR.md](https://github.com/sesantanajr/Intune-WinAutoRepair/blob/main/SECURITY.pt-BR.md) no repositório; não abra uma issue pública.

## O que é executado e com qual conta

| Parte | Executa como | Iniciada por |
|---|---|---|
| O serviço | LocalSystem | O Gerenciador de Controle de Serviços (Service Control Manager), na inicialização (início atrasado). |
| DISM, SFC, `cleanmgr.exe`, `chkdsk.exe`, `taskkill.exe` | LocalSystem, processos filhos do serviço | O serviço, a partir de `%SystemRoot%\System32`, pelo caminho completo. |
| `msiexec.exe` em uma autoatualização | LocalSystem | O serviço, depois que o pacote passou nas verificações. |
| Comandos de console do `WinAutoRepair.exe` | O administrador que os executa | Um prompt elevado. `run`, `trigger` e `update` se recusam a executar sem elevação. |
| `uninstall-check` e `cleanup-uninstall` | LocalSystem | O Windows Installer, como ações personalizadas adiadas, sem impersonation. |

O agente não abre nenhuma porta de rede e não tem interface de usuário. Ele não envia telemetria. As únicas conexões de saída dele são os downloads da autoatualização descritos abaixo; o DISM também pode contatar o Windows Update para obter conteúdo de reparo, como o próprio Windows faz.

## No que o agente confia

- **A chave de política** `HKLM\SOFTWARE\Policies\WinAutoRepair`. Somente SYSTEM e administradores podem gravar nela. Quem pode gravar na chave de política já consegue executar código como SYSTEM, então o agente trata os valores dela como configuração confiável, mas ainda assim confere cada intervalo e cada tipo.
- **A chave de estado** `HKLM\SOFTWARE\WinAutoRepair`, gravável somente por SYSTEM e administradores, nas permissões padrão de `HKLM\SOFTWARE`.
- **A origem de atualização que você configura**, e somente para pacotes que passam nas verificações de integridade, identidade e versão. Uma origem ou um thumbprint de assinante com erro de digitação bloqueia as atualizações; o agente nunca troca a sua origem pela oficial nem pula a verificação do assinante.
- **Componentes do Windows** em `%SystemRoot%\System32`, sempre iniciados pelo caminho completo.

## Limites do que o agente faz

**A limpeza fica dentro das listas dela.** O limpador nativo exclui somente dentro das pastas e dos padrões de arquivo listados em [Disk cleanup](pt-BR-Politica-Limpeza-de-Disco#o-que-cada-grupo-remove). Como essas pastas pertencem aos usuários, ele presume que um usuário pode tentar redirecioná-las:

- Ele nunca segue uma junction nem um link simbólico. Uma pasta de limpeza que resolve para outro lugar, por meio de um link na própria pasta ou em uma pasta pai, é ignorada e registrada no log.
- Cada arquivo é aberto sem seguir pontos de reanálise (reparse points), verificado pelo handle aberto (não é um link, tem um único hard link e o caminho final dele ainda está dentro da pasta esperada) e excluído pelo mesmo handle. Uma troca entre a verificação e a exclusão não redireciona a exclusão.
- Arquivos em uso são ignorados.
- As pastas e os arquivos que a política exclui da limpeza nunca são abertos para exclusão. Um manipulador da Limpeza de Disco que limparia dentro de uma pasta excluída não é executado.

**O bloqueio de execução não pode ser tomado antecipadamente.** O mutex `Global\WinAutoRepair.Execution` é criado com acesso somente para SYSTEM e Administradores. Um mutex com o mesmo nome criado por outra conta é ignorado, então um usuário padrão não consegue bloquear a manutenção.

**Usuários não controlam o serviço.** O descritor de segurança do serviço mantém os direitos padrão para logons interativos e de serviço, menos o direito de enviar códigos de controle personalizados. Somente SYSTEM e administradores podem enviar os códigos de `trigger` e `update --now`. As solicitações por trás desses códigos são gravadas em `HKLM`, onde usuários padrão não podem escrever.

**Processos filhos não sobrevivem ao próprio propósito.** Cada ferramenta é executada em um Job Object que encerra todos os processos dela quando a etapa termina, estoura o tempo limite ou é cancelada.

## Cadeia de confiança da autoatualização

Um pacote só é instalado se todas estas condições forem atendidas. Os detalhes estão em [Agent self-update](pt-BR-Politica-Autoatualizacao#como-o-pacote-é-verificado).

1. Foi baixado por HTTPS (inclusive em cada redirecionamento) ou copiado do compartilhamento ou da pasta que você configurou.
2. Corresponde ao SHA-256 publicado pela origem ou, quando a origem não publica hash, tem uma assinatura Authenticode válida do certificado cuja impressão digital (thumbprint) a política fixa. Uma assinatura sozinha, sem um thumbprint fixado, não é aceita.
3. O `UpgradeCode`, o `ProductName` e o `ProductVersion` dele o identificam como a versão do WinAutoRepair que foi anunciada.
4. É mais novo que a versão instalada (ou igual à versão fixada). Downgrades são recusados.

A pasta de download `C:\Program Files\WinAutoRepair\Updates` é restrita a SYSTEM e Administradores, e uma junction no lugar dela é recusada.

Contra o que isso protege: um download adulterado, um espelho comprometido que não controla também o hash, um redirecionamento para HTTP simples e uma tentativa de instalar uma build mais antiga e vulnerável. Contra o que não protege: um invasor que controla a origem e o hash ao mesmo tempo, como a conta do GitHub que publica as versões ou o compartilhamento que você configurou. Fixe uma versão nos anéis de produção, mantenha restrito o acesso de gravação às origens internas e assine as suas próprias builds se você recompilar o agente. As versões oficiais não são assinadas com Authenticode; a integridade delas depende do SHA-256 publicado em cada versão.

Cada versão também tem um atestado de procedência do build (build provenance attestation), assinado por meio do GitHub, que prova que o workflow de publicação do repositório gerou os arquivos a partir do código marcado com a tag. Confira antes de importar uma build no Intune ou de copiá-la para a sua própria origem de atualização:

```powershell
gh attestation verify .\WinAutoRepair.msi --repo sesantanajr/Intune-WinAutoRepair
```

## A proteção de desinstalação não é uma barreira

A [Uninstall protection](pt-BR-Politica-Protecao-de-Desinstalacao) impede usuários e erros, não administradores. Um administrador local pode assumir a propriedade da chave de política, parar e desabilitar o serviço ou remover o produto com as ferramentas do Windows Installer. Trate-a como uma proteção contra remoção acidental e como uma trilha de auditoria (eventos 1022 e 1023), não como proteção contra adulteração.

Armazene a senha como um hash `sha256:`. Uma senha em texto simples pode ser lida no Registro por administradores, no centro de administração do Microsoft Intune por qualquer pessoa que consiga ler o perfil e, com a Política de Grupo (GPO), no `Registry.pol` do SYSVOL por todos os usuários autenticados do domínio.

## Dados no dispositivo

- Os logs contêm o nome do computador, caminhos do sistema de arquivos (inclusive nomes de pastas de perfil de usuário), nomes de componentes do Windows e os resultados do DISM e do SFC. Não contêm o conteúdo de arquivos nem dados de usuário.
- O `WinAutoRepair-Summary.json` contém o nome do computador, os resultados da última execução e um resumo de uma linha das últimas 10 execuções.
- Com [Wait until nobody is using the device](pt-BR-Politica-Esperar-o-Usuario), o agente pergunta ao Windows se há uma sessão desbloqueada. Ele não lê nem registra quem está conectado.
- `WinAutoRepair.exe policy` e os logs nunca exibem a senha de desinstalação.
- Desinstalar o agente remove a chave de estado dele, mas mantém os logs.

## Lista de verificação de hardening

- Fixe **Pin to version (empty = latest):** nos anéis de produção e mova a fixação depois da validação.
- Use a forma `sha256:` para a senha de desinstalação.
- Se você hospeda a sua própria origem de atualização, dê aos dispositivos acesso de leitura e a mais ninguém acesso de gravação.
- Limite quem pode editar os perfis do Intune e o aplicativo Win32; eles controlam o que é executado como SYSTEM em cada dispositivo.
- Monitore os eventos 1022 (remoção bloqueada) e 1034 (pacote de atualização rejeitado) no seu SIEM.
- Leia as linhas `WARNING:` do `WinAutoRepair.exe policy` em um dispositivo piloto depois de cada mudança em um perfil.

## Páginas relacionadas

- [Como funciona](pt-BR-Como-Funciona)
- [Agent self-update](pt-BR-Politica-Autoatualizacao)
- [Uninstall protection](pt-BR-Politica-Protecao-de-Desinstalacao)
