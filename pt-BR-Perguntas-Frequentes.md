[English](FAQ) · **Português (Brasil)**

# Perguntas frequentes

Respostas curtas para as dúvidas que surgem durante a avaliação e a implantação. Cada resposta aponta para a página com os detalhes.

## O agente reinicia dispositivos ou mostra algo para os usuários?

Não. Ele nunca reinicia um dispositivo, nunca exibe janela e nunca faz perguntas ao usuário. Quando um reparo precisa de reinicialização, ele reporta (evento 1004, `Restart required : Yes` no `status`) e deixa a reinicialização por conta dos seus anéis de atualização ou do usuário. Veja [Como funciona](pt-BR-Como-Funciona#o-ciclo).

## Quais versões do Windows são compatíveis?

Windows 11 de 64 bits (x64), versão 24H2 (build 26100) ou posterior, com .NET Framework 4.8 ou posterior, que já faz parte do Windows 11. O MSI recusa builds mais antigas com o código de saída 1603. Os testes automatizados rodam no Windows Server 2025, que tem o mesmo número de build.

O agente é um programa x64, e x64 é a plataforma para a qual o projeto é feito. Em um dispositivo Arm64, o Windows 11 o executa com a emulação de x64. Os testes de ponta a ponta também rodam no Windows 11 em Arm, onde o serviço precisa de cerca do dobro da memória.

## Preciso do Intune?

Não. O agente lê as configurações de `HKLM\SOFTWARE\Policies\WinAutoRepair`, então Intune, Política de Grupo e Política de Grupo local funcionam. Veja [Implantar com Política de Grupo (GPO)](pt-BR-Implantar-com-GPO). Os scripts do Intune para Remediations e conformidade são opcionais.

## O que acontece logo depois da instalação?

Nada visível. O serviço inicia e fica em standby até que a política [Enable automatic maintenance](pt-BR-Politica-Manutencao-Automatica) seja habilitada ou um [token sob demanda](pt-BR-Politica-Executar-Agora) chegue. Habilitar a política não inicia uma execução na hora; a primeira execução é a próxima ocorrência agendada, quarta-feira às 02:00 por padrão.

## Quanto tempo dura um ciclo?

Depende do dispositivo e do que o DISM encontra. A limpeza costuma levar um ou dois minutos. O DISM e o SFC são os que mais demoram, em geral vários minutos cada, e mais ainda quando o DISM baixa conteúdo de reparo. As ferramentas têm tempos limite, e um ciclo inteiro é encerrado depois de 8 horas. A duração de cada execução está no log, nos eventos 1000 a 1002 e no `WinAutoRepair-Summary.json`.

## Os usuários percebem um ciclo?

O DISM e o SFC usam disco e CPU, com prioridade abaixo do normal. Em um dispositivo em uso, um ciclo pode deixá-lo mais lento por um tempo. Agende a manutenção fora do horário de trabalho ou, no caso de notebooks, em um horário em que estejam no carregador, e mantenha o atraso aleatório para que dispositivos na mesma rede não baixem conteúdo de reparo ao mesmo tempo. Se as pessoas trabalham no horário agendado, habilite [Wait until nobody is using the device](pt-BR-Politica-Esperar-o-Usuario): a execução, então, espera até que elas bloqueiem o dispositivo ou se afastem.

## A limpeza apaga arquivos do usuário?

Ela apaga arquivos temporários, caches, dumps de falha, logs e itens da Lixeira excluídos há mais de 30 dias (configurável). Não toca em documentos, downloads, arquivos da área de trabalho, cookies, senhas, histórico nem favoritos do navegador. A lista completa está em [Disk cleanup](pt-BR-Politica-Limpeza-de-Disco#o-que-cada-grupo-remove), que também pode [deixar pastas de fora](pt-BR-Politica-Limpeza-de-Disco#deixar-pastas-fora-da-limpeza).

## O que acontece quando um dispositivo fica sem espaço entre duas execuções?

Por padrão, nada. Com [Clean up when disk space is low](pt-BR-Politica-Pouco-Espaco-em-Disco) habilitada, o agente limpa o dispositivo assim que o espaço livre fica abaixo do seu limite, no máximo uma vez por intervalo.

## O agente instala atualizações do Windows?

Não. Ele repara o repositório de componentes e os arquivos do sistema e faz a limpeza depois das atualizações. Continue usando o Windows Update for Business ou a sua ferramenta de atualização para as atualizações.

## Posso executar em um dispositivo agora?

Sim. Em um prompt elevado, o `WinAutoRepair.exe trigger` inicia uma execução completa como SYSTEM com o modo de operação da política. Para um grupo de dispositivos, use um token de [Run maintenance now](pt-BR-Politica-Executar-Agora). Veja [Linha de comando](pt-BR-Linha-de-Comando).

## Como vejo os resultados no parque de dispositivos?

Use o script de detecção das Remediations, cuja saída de uma linha mostra a versão, o último resultado e o resumo por dispositivo, e o script de conformidade personalizada para uma visão de aprovado ou reprovado. Veja [Logs, eventos e monitoramento](pt-BR-Logs-Eventos-e-Monitoramento#remediações-do-intune).

## O agente envia dados para algum lugar?

Não. Ele não tem telemetria. As únicas conexões de saída são os downloads da autoatualização que você habilita e as requisições do próprio DISM ao Windows Update para obter conteúdo de reparo. Veja [Segurança](pt-BR-Seguranca).

## Como mantenho o agente atualizado?

Habilite a política [Agent self-update](pt-BR-Politica-Autoatualizacao) ou envie cada versão publicada como uma nova versão do aplicativo Win32 e eleve o `$RequiredVersion` no script de detecção. Não misture os dois nos mesmos dispositivos sem o script de detecção pela versão; veja [Implantar com o Intune](pt-BR-Implantar-com-Intune#implantar-uma-versão-mais-nova-pelo-intune).

## Preciso dos modelos novos para usar a versão 1.2?

Não. O agente 1.2 funciona com os perfis e as GPOs da versão 1.1 e usa os padrões das configurações novas. Você só precisa dos modelos novos para mudar essas configurações; veja [Atualizar os modelos](pt-BR-Implantar-com-Intune#atualizar-os-modelos).

## O modelo está disponível em outros idiomas?

O ADML existe só em inglês. O Intune e o editor de Política de Grupo mostram os rótulos em inglês em qualquer idioma de exibição.

## Por que o agente é escrito em C# e não em Rust?

Quase todo o tempo de uma execução é gasto no DISM, no SFC e na Limpeza de Disco, que são programas do Windows; outra linguagem não deixaria a manutenção mais rápida. O .NET Framework 4.8 de que o agente precisa faz parte do Windows 11, e o C# já é uma linguagem com segurança de memória. Uma reescrita trocaria código testado por um consumo de memória menor. O [registro da decisão](https://github.com/sesantanajr/Intune-WinAutoRepair/blob/main/docs/decisions/0001-csharp-or-rust.pt-BR.md) traz as medições e diz quando reavaliar a questão.

## Como removo o agente?

Atribua o aplicativo Win32 como **Uninstall**. Se a política [Uninstall protection](pt-BR-Politica-Protecao-de-Desinstalacao) estiver ativada, passe a senha ao script de desinstalação ou desabilite a política antes. Os logs permanecem no dispositivo.

## Páginas relacionadas

- [Primeiros passos](pt-BR-Primeiros-Passos)
- [Solução de problemas](pt-BR-Solucao-de-Problemas)
