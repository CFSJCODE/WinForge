# Changelog

O que mudou em cada versão publicada do WinForge. O detalhe de cada build está no [histórico de builds](https://github.com/CFSJCODE/WinForge/blob/main/docs/historico-de-builds.md).

## Fork em pt-BR — 21/12/2026

- **Fonte local para o reparo da imagem (DISM):** quando o DISM não consegue os arquivos pela internet (0x800F081F, 0x800F0906, 0x800F0915), dá para guardar o `install.wim` (ou `install.esd`) de um ISO oficial da mesma versão do Windows em `%ProgramData%\WinForge\RepairSource`. O WinForge escolhe o índice da mesma edição e de uma build compatível e roda o `DISM /RestoreHealth /Source:...`, com o Windows Update ainda como reserva. Outro caminho pode ir na preferência `DismRepairSource` do `settings.json`.
- **DISM com registros de pacotes faltando:** quando o CBS.log mostra `MUM Missing`/`Catalog Missing` de uma atualização antiga (caso em que nem o Windows Update nem um ISO trazem os arquivos), a falha diz quantos faltam e indica reinstalar por cima em Configurações > Sistema > Recuperação > Corrigir problemas usando o Windows Update.

## Fork em pt-BR — 20/12/2026

Edição do fork `CFSJCODE/WinForge`: o WinForge passa a rodar só em português do Brasil.

- **Só português:** inglês e espanhol saíram da janela, do menu do terminal, dos relatórios e dos documentos. O cartão **Idioma** foi retirado de **Sobre o WinForge**, e o parâmetro `-Language` do `WinForge-Console.cmd` deixou de existir.
- **Mensagens de programas do Windows:** o que vem do `winget`, do Microsoft Defender, do DISM e do CHKDSK continua saindo no idioma do Windows, porque são esses programas que escrevem o texto.
- **README refeito:** `README.pt-BR.md` virou `README.md`, com selos (versão, licença, Windows, PowerShell, idioma, issues, último commit), links para este fork e crédito ao projeto original.
- **Dados de atualização de dezembro de 2026:** o catálogo passa a conferir a atualização de segurança de novembro de 2026 em cada versão com suporte, pelas páginas "Windows release information" da Microsoft. Windows 11 23H2 sai da conferência de atraso.

## 5.0.2 — 18/12/2026

A 5.0.2 deixa o WinForge mais firme onde ele já estava: instalar e atualizar, a janela, o menu de texto e o Histórico de mudanças.

- **A atualização que falha no meio volta inteira:** com o disco cheio no meio da troca, os arquivos voltam todos ao que eram, também o que ficou pela metade; antes, um arquivo cortado podia impedir a versão de antes de abrir.
- **Instalar e abrir em mais lugares:** o instalador e o menu de texto funcionam numa unidade de rede mapeada; aberto por um programa de 32 bits, o WinForge roda em 64 bits; a desinstalação não deixa a marca do monitor no Gerenciador de Tarefas; a cópia da versão de antes sai depois de instalar; a atualização pela janela leva uns 2 segundos a menos; e o log do instalador diz o que foi feito.
- **A janela reabre inteira na tela:** num notebook de tela baixa, depois de usar um monitor maior ou com o arranjo dos monitores trocado, ela volta inteira para o monitor que tem a maior parte dela, acima da barra de tarefas.
- **O Histórico de mudanças na ordem certa:** as mudanças ficam na ordem em que foram feitas, também com o relógio do PC errado, e a mudança que não consegue entrar nele é avisada.
- **O menu de texto em consoles estreitos:** cabe de 40 colunas em diante e fica alinhado no console de 80 colunas.
- **Mais firme:** Remover atalhos quebrados não entra em atalhos de pasta do Menu Iniciar; Trocar o servidor DNS e os desfazer desistem em 60 segundos quando o Windows não responde; um `settings.json` estragado volta da cópia anterior; e o Pacote de suporte leva o log de hoje, mesmo depois de um tempo com o relógio adiantado.
- **O desenho:** a mesma ação com o mesmo ícone em todas as telas; o Esvaziar vermelho na pergunta da Lixeira do Otimizar; as mensagens, o instalador e o relatório sem erro técnico cru; os resumos da Rede e da Personalização mais curtos; na barra lateral com o texto grande, o nome que não cabe termina em reticências, com o nome inteiro na dica; o relatório nas cores do WinForge; e o ícone da bandeja nítido.

## 5.0.1 — 10/12/2026

Corrige a janela do instalador, que não abria no Windows na 5.0.

- **A janela do instalador abre:** na 5.0, instalar, atualizar e desinstalar caíam nas perguntas do console, porque o Windows recusava as cores do tema da janela. Agora a janela abre; se um dia não abrir, o motivo fica no log.

## 5.0 — 10/12/2026

A 5.0 cuida do primeiro contato com o WinForge e do uso de todo mês: instalar, atualizar e desinstalar ganham uma janela no desenho dele, no lugar das perguntas de sim ou não no console, e o Otimizar ganha três níveis, do rápido ao completo.

- **Instalar numa janela:** o que vai acontecer, a pasta e o atalho na Área de Trabalho numa caixa; cada passo aparece enquanto acontece, e o fim diz onde o WinForge ficou, com "Abrir o WinForge agora".
- **Desinstalar numa janela:** o que sai do PC, os dados numa caixa desmarcada e, no fim, o que saiu e o que ficou.
- **Atualizar com um clique, com o andamento:** uma janela pequena enquanto os arquivos são trocados.
- **No jeito do Windows:** o tema claro ou escuro, o contraste alto e o tamanho do texto do Windows, com o teclado e o Narrador.
- **Otimizar em três níveis:** a Rápida (alguns minutos, sem perguntas), a Recomendada (a rotina do mês: proteção, atualizações e limpeza, já marcada) e a Completa (também repara o Windows e o disco e revisa com você programas, inicialização e ajustes, como antes).
- **Início mais claro:** depois de uma otimização rápida, a última manutenção diz isso (a rápida não conta como a do mês); com o WinForge aberto sem Administrador, os botões que pedem Administrador mostram o escudo.
- **Manutenção mais clara:** a limpeza que roda sozinha todo mês se chama Manutenção agendada em todo lugar, também no Início e no instalador; o Histórico de manutenções diz quando houve uma otimização rápida depois da última manutenção; e ligar a Proteção do Sistema para criar um ponto de restauração passa a constar no Histórico de mudanças.
- **Limpeza mais segura:** o que a Limpeza apaga como Administrador (a Temp do Windows, os relatórios de erro, o cache da Otimização de Entrega e os despejos de memória) vem das pastas que o próprio Windows informa, e não das variáveis de ambiente da conta, que qualquer programa troca; Limpar o registro e Remover atalhos quebrados param, com o motivo, quando essas variáveis apontam para outro lugar; e o que sai da pasta Downloads passa a constar no Histórico de mudanças.
- **Inicialização mais confiável:** com as variáveis de ambiente da conta trocadas, Gerenciar inicialização não oferece mais para remover, como sobra de programa desinstalado, um item do próprio Windows, e diz por quê; o conselho "do Windows; melhor deixar ligado" vem da pasta que o Windows informa; o número do que abre com o Windows é o mesmo do Verificar o PC e do Gerenciador de Tarefas, com as tarefas agendadas numa linha à parte; e parar no meio deixa no Histórico de mudanças, com o desfazer, o que já tinha mudado.
- **Reparo no disco do Windows:** Verificar o sistema de arquivos (CHKDSK), o reparo do disco agendado e Otimizar a unidade agem sempre no disco que o próprio Windows informa, e não no que uma variável de ambiente da conta aponta (o mesmo na etapa da unidade do Otimizar e em Limpeza > Apagar o espaço livre); e o reparo do disco agendado no fim do Otimizar passa a constar no Histórico de mudanças, como quando o Reparo o agenda.
- **Diagnóstico mais fiel ao PC:** buscar "tela preta" ou "reinício inesperado" leva a Telas azuis e a Eventos críticos (no Windows 11 mais novo, a tela do erro é preta); e Sobre este PC, Discos e espaço livre e o relatório mostram o nome do PC, a conta e o disco do Windows como o próprio Windows os informa, e não como uma variável de ambiente da conta aponta.
- **Rede mais cuidadosa:** com o PC usado pela Área de Trabalho Remota, o reparo de rede do Otimizar não derruba a conexão, também quando a sessão começou no próprio PC; com o Windows sem responder sobre os adaptadores de rede, Trocar o servidor DNS e Desfazer a troca de DNS dizem isso, em vez de mandar ligar o Wi-Fi ou o cabo; e parar no meio o reparo de rede, a troca de DNS ou o acerto do relógio deixa no Histórico de mudanças o que já tinha mudado.
- **Segurança com uma segunda chance:** na Chave de recuperação do BitLocker, a pasta digitada que não existe é perguntada de novo, com o motivo, como já acontecia na Verificar uma pasta; e, quando o caminho não serve nem na terceira vez, a faixa das duas telas diz o motivo e oferece "Tentar de novo".
- **Atualizações com o que mudou à vista:** parar no meio Manter programas na versão atual, Atualizar programas (também na etapa do Otimizar) ou Corrigir o Windows Update deixa no Histórico de mudanças o que já tinha mudado, com o desfazer dos programas marcados; a ferramenta instalada por Ferramentas do fabricante passa a constar nele; e, com o winget sem responder, Atualizar programas e Manter programas na versão atual dizem isso e oferecem "Tentar de novo".
- **Programas com o que mudou à vista:** parar no meio Instalar programas essenciais, Buscar e instalar, Remover aplicativos do Windows ou Restaurar a partir de um backup deixa no Histórico de mudanças o que já tinha mudado; com o winget sem responder, Listar programas instalados e Desinstalar programas dizem isso; Buscar e instalar, os Recursos opcionais sem leitura e a pasta que não serve no Backup e na Restauração oferecem "Tentar de novo"; e o LEIA-ME do backup sai inteiro no idioma do WinForge.
- **Ajustes do Windows com o que mudou à vista:** parar no meio um ajuste (pela chave, num perfil, nos recomendados, numa importação ou na revisão do Otimizar) ou a troca das teclas do idioma deixa no Histórico de mudanças o que já tinha mudado; Exportar ajustes aplicados, Importar ajustes e Desfazer ajustes do WinForge, quando não conseguem gravar ou ler o arquivo, dizem o motivo e oferecem "Tentar de novo"; e, com o WinForge aberto com a senha de outra conta, o relatório marca os ajustes do perfil do usuário como "Outra conta", como a página.
- **Personalização com o caminho de volta:** quando uma chave reinicia o Explorador e o Windows não o abre de novo, a tela e a faixa dizem como trazê-lo de volta (Ctrl + Shift + Esc e, no Gerenciador de Tarefas, Executar nova tarefa com explorer); e, no Windows 11 21H2, Recomendações no Iniciar e Clima e notícias na tela de bloqueio deixam de aparecer, como o botão do Copilot e os segundos no relógio, porque essa versão não os tem.
- **Sobre o WinForge com Tentar de novo:** quando Verificar nova versão não consegue consultar o GitHub, ou o download falha ou chega diferente do publicado, e quando Conferir dados online ou o Pacote de suporte não dão certo, a faixa oferece "Tentar de novo"; o download, a instalação com um clique e as outras falhas da página dizem o motivo legível, com um ponto só; e, no Pacote de suporte, Mostrar o arquivo na pasta diz quando a pasta não abre.
- **Busca e barra lateral:** a busca acha a palavra no singular quando a tela a tem no plural, e o contrário, também quando um não começa pelo outro ("nível" acha os níveis do Otimizar; "conexões", "itens", "imagens" e "monitores" acham o que têm), e a linha sob o título diz a palavra usada; a busca corrigida escreve com acento as palavras que estão só na frase inteira de um item; e, com o texto do Windows grande, o nome de uma página que não cabe na barra lateral passa para a linha de baixo, em vez de ficar cortado.

## 4.5 — 05/12/2026

A 4.5 revisa cada tela da 4.0 pelo desenho, pela integração com o Windows, pela segurança e pelo código. O WinForge fica mais seguro quando roda como Administrador, não para quando o Windows demora a responder e diz com mais clareza o que aconteceu e o que fazer.

- **Mais seguro como Administrador:** as senhas do Wi-Fi, o pacote de suporte e o backup do DNS ficam em pastas e chaves que só os Administradores alteram; o que o WinForge abre ou apaga como Administrador vem das pastas que o próprio Windows informa, e não de variáveis que qualquer programa da conta pode trocar.
- **Não fica parado:** o WMI, os logs do Windows, o Windows Defender, o winget, a rede e o Windows Update têm prazo; sem resposta, a tela diz o que houve, em vez de esperar sem fim.
- **Com a conta de outro Administrador:** as pastas, as Configurações, os atalhos, o backup e os ajustes exportados são os de quem usa o PC.
- **Auditoria de segurança mais completa:** as exclusões arriscadas do antivírus, pela lista da Microsoft.
- **Telas mais claras:** as faixas dizem o motivo e o próximo passo, com o botão certo; o texto grande, o teclado, o Narrador e a busca (com acentos, hífens e a correção de digitação) funcionam melhor.
- **Atualização mais segura:** a versão nova é conferida de novo e preparada numa pasta que só o Administrador altera antes de ser instalada.

## 4.0 — 22/11/2026

A 4.0 é a versão para divulgar: o WinForge passa a se instalar, a se atualizar com um clique e a se desinstalar como um programa do Windows, e **avisa antes do problema**.

- **Instalar com dois cliques:** o **WinForge-Setup.cmd** instala em Arquivos de Programas, cria o atalho e entra em **Configurações > Aplicativos**, de onde se desinstala.
- **Atualizar com um clique:** **Sobre o WinForge > Verificar nova versão** instala a versão nova sozinho; se algo falhar no meio, os arquivos anteriores voltam.
- **Avisa antes do problema:** o monitor avisa quando o disco dá sinais de falha, as telas azuis vêm com a causa provável, e o teste de memória do Windows é agendado e lido pelo WinForge.
- **Guarda o que importa:** a chave de recuperação do BitLocker e a senha do Wi-Fi, sem passar pelo log.
- **Visual novo:** a fonte do Windows 11, o laranja da bigorna do ícone, títulos grandes em negrito, as páginas em listas e a barra lateral em grupos; o Início com a nota em destaque; a janela segue o contraste alto e o tamanho do texto do Windows.
- **Três idiomas:** português, inglês e espanhol, seguindo o idioma do Windows.

## 3.69 — 15/11/2026

- **Verificar o PC:** armazenamento, proteção, atualizações e outros pontos de atenção num lugar só, com a correção dos itens marcados.
- **Otimizar:** a manutenção reorganizada em etapas de segurança, atualização, limpeza e reparo.
- **Desempenho:** os programas que mais usam recursos, a inicialização e a liberação de memória.
- **Segurança:** a auditoria da proteção do Windows.
- **Atualizações:** atualizações do Windows e de drivers pela janela do WinForge.
- **Limpeza:** uso do espaço, arquivos duplicados, atalhos quebrados e restos de programas.
- **Histórico de mudanças:** o que foi alterado, com desfazer onde há suporte.
- **Monitor na bandeja:** avisos de pouco espaço, problemas de proteção e manutenção pendente.
- **Rede:** relatório do Wi-Fi e troca e volta do DNS.
- **Backup antes de formatar:** programas, drivers, ajustes e, se escolhido, redes Wi-Fi.
- **Nova versão e dados online:** consulta de versões novas do WinForge e atualização do catálogo de programas.

## 3.6 — 15/10/2026

- Manutenção recomendada e reparo do Windows melhorados, com nova verificação depois das tentativas de reparo do DISM e do SFC.
- Teste de velocidade da internet sem informações duplicadas.
- Funções internas obsoletas removidas e código reorganizado.

## 2.0 — 19/07/2026

- Manutenção recomendada revisada e novo menu de reparo (CHKDSK, DISM e SFC).
- Atualização seletiva de programas pelo winget, com vários IDs de uma vez.
- Otimização e desfragmentação de unidades.
- Limpeza de arquivos melhorada.
- Novo menu de personalização do Windows.
- Menu do terminal reorganizado e correções de estabilidade.

## 1.0 — 05/07/2026

Primeira versão pública: instalar, atualizar, listar e desinstalar programas pelo winget, limpar arquivos temporários, diagnóstico do Windows, informações do computador e manutenção recomendada.
