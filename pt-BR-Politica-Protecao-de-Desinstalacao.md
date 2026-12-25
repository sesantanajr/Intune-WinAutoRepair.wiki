[English](Policy-Uninstall-Protection) · **Português (Brasil)**

# Proteção de desinstalação

Esta política bloqueia a remoção do agente, a menos que a senha de desinstalação seja informada. Ela impede que usuários e técnicos removam o agente por engano em **Settings** > **Apps** ou com `msiexec /x`, enquanto as atualizações e as autoatualizações continuam funcionando.

## O que a política controla

- Se a remoção exige uma senha.
- A senha, armazenada como um hash SHA-256 ou em texto simples.

A verificação roda dentro do MSI, como SYSTEM, antes de o Windows Installer alterar qualquer coisa. Uma remoção bloqueada é revertida, o agente continua instalado e o log **Application** registra o evento 1022.

## Onde encontrar

| Ferramenta | Caminho |
|---|---|
| Intune | **Devices** > **Configuration** > seu perfil de Modelos Administrativos importados > **Configuration settings** > **Computer Configuration** > **WinAutoRepair** > **Uninstall protection** |
| Política de Grupo (GPO) | **Computer Configuration** > **Policies** > **Administrative Templates** > **WinAutoRepair** > **Uninstall protection** |

Chave do Registro: `HKLM\SOFTWARE\Policies\WinAutoRepair\UninstallProtection`

## Configurações

| Configuração | Valores permitidos | Padrão | Valor do Registro |
|---|---|---|---|
| Policy state | **Enabled**, **Disabled**, **Not configured** | Not configured | `Enabled` (REG_DWORD): `1` Enabled, `0` Disabled |
| Uninstall password (or sha256:&lt;hex&gt;): | Texto, até 128 caracteres: `sha256:` seguido de 64 caracteres hexadecimais, ou a senha em texto simples. Obrigatório. | vazio | `Password` (REG_SZ) |

## Enabled, Disabled e Not configured

**Enabled** com senha: `msiexec /x`, **Settings** > **Apps** > **Installed apps** e **Programs and Features** falham, a menos que a senha seja passada na propriedade `UNINSTALL_PASSWORD`. Uma atualização para um MSI mais novo, pelo Intune ou pela [Agent self-update](pt-BR-Politica-Autoatualizacao), nunca é bloqueada.

**Enabled** com a senha vazia: sem proteção. O `status` mostra `Uninstall protection : Off`, e o `WinAutoRepair.exe policy` mostra um aviso. Os modelos da versão 1.2 não deixam mais salvar a política sem senha; um perfil feito com os modelos anteriores ainda pode estar sem ela.

**Enabled** com `sha256:` seguido de algo que não sejam 64 caracteres hexadecimais: nenhuma senha é aceita até que você corrija o valor. O `WinAutoRepair.exe policy` mostra um aviso.

**Disabled** e **Not configured**: o agente pode ser removido normalmente.

Enquanto a política está habilitada, o serviço restringe a chave `UninstallProtection` a cada 30 segundos: o SYSTEM mantém o controle total e o grupo Administrators só pode ler. Usuários padrão não conseguem ler a senha, e um administrador precisa assumir a propriedade da chave antes de alterá-la. O Intune e a Política de Grupo gravam como SYSTEM e não são afetados.

## Configurar no Intune

1. Calcule o hash da senha no PowerShell, na sua própria estação de trabalho:

   ```powershell
   'sha256:' + (-join ([Security.Cryptography.SHA256]::Create().ComputeHash([Text.Encoding]::UTF8.GetBytes('your password')) | ForEach-Object { $_.ToString('x2') }))
   ```

2. Abra o perfil em **Configuration settings** e vá até **Computer Configuration** > **WinAutoRepair** > **Uninstall protection**.
3. Selecione **Enabled**.
4. Cole o resultado da etapa 1, começando por `sha256:`, em **Uninstall password (or sha256:&lt;hex&gt;):**.
5. Selecione **OK** e salve o perfil.
6. Guarde a senha em texto simples no seu cofre de senhas e use-a no comando de desinstalação do aplicativo Win32 (veja os cenários comuns).

![Uninstall protection com um hash SHA-256 como senha](images/intune/14-uninstall-protection.png)

A senha em texto simples também funciona, mas ela fica gravada como está no Registro de cada dispositivo e, com a Política de Grupo, no `Registry.pol` do SYSVOL. Use o hash.

## Cenários comuns

### Remover o agente pelo Intune com a senha

Defina o comando de desinstalação do aplicativo Win32 como o script incluído na versão:

```text
powershell.exe -ExecutionPolicy Bypass -File Uninstall-WinAutoRepair.ps1 -Password "your password"
```

O script localiza todos os produtos WinAutoRepair instalados e executa `msiexec /x` com a senha. Uma senha errada ou ausente termina com o código de saída 1603 e esta saída, que você vê no status do aplicativo no Intune:

```text
msiexec returned 1603: uninstall protection blocked the removal (wrong or missing -Password) or setup failed. See event 1022 in the Application log.
```

A senha fica visível para qualquer pessoa que consiga ler o aplicativo Win32 no Intune. Restrinja essa função (role) ou use o cenário seguinte.

### Remover o agente sem compartilhar a senha

1. Atribua um perfil com **Uninstall protection** definida como **Disabled** aos dispositivos que você quer limpar.
2. Espere até que `WinAutoRepair.exe status` em um dispositivo de amostra mostre `Uninstall protection : Off`, ou até que o perfil informe sucesso.
3. Atribua o aplicativo Win32 como **Uninstall** ao mesmo grupo. O comando de desinstalação pode rodar sem `-Password`.

### Remover o agente manualmente em um dispositivo

Em um prompt de comando elevado:

```text
msiexec /x {ProductCode} UNINSTALL_PASSWORD="your password" /qn
```

Encontre o código do produto no Registro:

```powershell
Get-ItemProperty HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\* |
    Where-Object DisplayName -eq 'WinAutoRepair' | Select-Object PSChildName, DisplayVersion
```

Uma remoção feita em **Settings** > **Apps** não consegue informar a senha e é sempre bloqueada enquanto a proteção está ativada.

## O que aparece no dispositivo

`WinAutoRepair.exe status`:

```text
  Uninstall protection    : On
```

Sem elevação, a linha mostra `Unknown (open an elevated prompt to see it)`, porque usuários padrão não conseguem ler a chave.

`WinAutoRepair.exe policy` nunca imprime a senha.

Uma remoção bloqueada (componente `Uninstall`):

```text
Uninstall blocked: the password is wrong. Pass UNINSTALL_PASSWORD="..." to msiexec, or disable the 'Uninstall protection' policy first.
```

Uma remoção autorizada:

```text
Uninstall password accepted; removal allowed.
```

| ID do evento | Nível | Mensagem |
|---|---|---|
| 1022 | Warning | `WinAutoRepair: uninstall blocked by the 'Uninstall protection' policy (no password was supplied).` ou `(the password is wrong).` |
| 1023 | Information | `WinAutoRepair: uninstall authorized with the policy password.` |
| 1021 | Information | `WinAutoRepair 1.2.0 uninstalled (MSI).` |

O `msiexec` retorna 1603 para uma remoção bloqueada. Em um log detalhado do `msiexec` (`/l*v`), a ação que falhou é `CA_UninstallCheck`.

## Casos específicos e limites

- Essa proteção vale contra usuários e enganos, não é uma barreira de segurança contra administradores locais. Um administrador pode assumir a propriedade da chave da política, parar o serviço ou editar o banco de dados do Windows Installer. Veja [Segurança](pt-BR-Seguranca).
- Não use aspas duplas na senha. O script de desinstalação recusa essa senha com o código de saída 87.
- Espaços no início e no fim do valor da política são removidos. Não comece nem termine uma senha em texto simples com espaço.
- A comparação é exata: a senha em texto simples diferencia maiúsculas de minúsculas, e um hash é comparado com o hash exatamente do que você digitou.
- Definir a política como **Disabled** desliga a proteção assim que o dispositivo a aplica. A chave mantém as permissões restritas, o que não afeta o Intune nem a Política de Grupo.
- Desinstalar o agente preserva os arquivos de log. Veja [Logs, eventos e monitoramento](pt-BR-Logs-Eventos-e-Monitoramento).

## Páginas relacionadas

- [Implantar com o Intune](pt-BR-Implantar-com-Intune#remover-o-agente)
- [Implantar com Política de Grupo (GPO)](pt-BR-Implantar-com-GPO#proteger-a-senha-de-desinstalação)
- [Segurança](pt-BR-Seguranca)
- [Solução de problemas](pt-BR-Solucao-de-Problemas)
