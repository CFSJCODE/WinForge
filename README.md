<p align="center">
  <img src="assets/WinForge.svg" width="96" height="96" alt="Ícone do WinForge: uma bigorna branca com a face laranja">
</p>

# WinForge

[![Versão mais recente](https://img.shields.io/github/v/release/CFSJCODE/WinForge?label=vers%C3%A3o)](https://github.com/CFSJCODE/WinForge/releases/latest)
[![Licença GPLv3](https://img.shields.io/badge/licen%C3%A7a-GPLv3-blue)](LICENSE)
[![Windows 10 e 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4)](#requisitos)
[![Windows PowerShell 5.1](https://img.shields.io/badge/PowerShell-5.1-5391FE)](#requisitos)
[![Idioma: português do Brasil](https://img.shields.io/badge/idioma-pt--BR-brightgreen)](#idioma)
[![Issues abertas](https://img.shields.io/github/issues/CFSJCODE/WinForge)](https://github.com/CFSJCODE/WinForge/issues)
[![Último commit](https://img.shields.io/github/last-commit/CFSJCODE/WinForge/main?label=%C3%BAltimo%20commit)](https://github.com/CFSJCODE/WinForge/commits/main)

Cuide do seu PC com Windows num lugar só: o WinForge limpa, repara, atualiza e avisa antes do problema, numa janela simples ou, para quem prefere, num menu no terminal. Ele pergunta antes do que tem peso e guarda como as coisas eram, para você poder voltar atrás.

[**Baixar o WinForge**](https://github.com/CFSJCODE/WinForge/releases/latest) · [Todas as versões](https://github.com/CFSJCODE/WinForge/releases) · [O que mudou](CHANGELOG.md) · [Documentação técnica](docs/documentacao-tecnica.md)

<p align="center">
  <img src="docs/images/inicio.png" width="820" alt="A tela Início do WinForge, com a nota de saúde do PC e os botões Verificar o PC e Otimizar">
</p>

## Por que o WinForge

- **Tudo num lugar só:** limpeza, reparo do Windows, atualizações, rede, segurança, programas e ajustes, em quatro grupos: **Cuidar**, **Consertar**, **Proteger** e **Configurar**.
- **Sem sustos:** o que apaga ou mexe fundo no sistema pergunta antes. Cada ajuste guarda o valor original, e o **Otimizar** cria um ponto de restauração antes de atualizar ou reparar o Windows.
- **Avisa antes do problema:** um ícone perto do relógio, opcional, avisa quando o disco enche ou dá sinais de falha, a proteção desliga ou falta manutenção.
- **Usa o próprio Windows:** Windows Update, Microsoft Defender, DISM, SFC, CHKDSK e winget, sem "aceleradores" de outra empresa.
- **Seus dados ficam no PC:** sem conta e sem telemetria.
- **Em português do Brasil, só:** a interface e os documentos são em pt-BR; as mensagens dos programas do Windows (winget, Defender, DISM) saem como o Windows as devolve.

## Começar

1. Baixe o **WinForge.zip** da [versão mais recente](https://github.com/CFSJCODE/WinForge/releases/latest) e extraia a pasta inteira (botão direito > **Extrair tudo**).
2. Abra o **WinForge-Setup.cmd** e aceite o pedido de Administrador do Windows. O WinForge fica no Menu Iniciar e em **Configurações > Aplicativos**.
3. Abra o WinForge. No **Início**, a nota de saúde diz como o PC está, e dois botões cuidam do resto:
   - **Verificar o PC** confere o PC em 11 etapas e corrige num clique o que é seguro;
   - **Otimizar** tem três níveis: a otimização rápida, em minutos e sem perguntas; a recomendada, para todo mês; e a completa, que também repara o Windows e o disco (pode passar de uma hora). As perguntas vêm no começo, e depois ele segue sozinho.

Prefere sem instalar? Abra o **WinForge.cmd** direto da pasta extraída.

## O que ele faz

| Grupo | Páginas | Por exemplo |
|---|---|---|
| **Cuidar** | Manutenção, Limpeza, Desempenho | Limpeza rápida, análise do espaço, arquivos duplicados, o que abre com o Windows, manutenção agendada |
| **Consertar** | Reparo, Diagnóstico, Rede | Reparar o Windows (DISM + SFC), CHKDSK, telas azuis com a causa provável, teste de memória, saúde dos discos, reparo da rede e do DNS, a impressão travada |
| **Proteger** | Segurança, Atualizações | Estado da proteção, auditoria de segurança, chave de recuperação do BitLocker, atualizações do Windows, drivers e programas |
| **Configurar** | Programas, Ajustes do Windows, Personalização | Instalar e desinstalar programas, backup antes de formatar, 53 ajustes do Windows com perfis prontos |

E também:

- **Monitor na bandeja** (opcional): avisa antes do problema, e o clique no aviso abre a ação certa.
- **Histórico de mudanças** (em Manutenção): o que o WinForge mudou no PC, com o desfazer do que tem volta.
- **Relatório e verificação rápida:** HTML e texto para arquivar, mais um código de saída para tarefas e scripts (ver [Linha de comando](#linha-de-comando)).

## Requisitos

- Windows 10 ou 11, com o Windows PowerShell 5.1 que já vem nele.
- A permissão de Administrador para boa parte das ações. O WinForge abre pedindo; sem ela, abre assim mesmo e pede de novo quando uma ação precisa.
- O Instalador de Aplicativo (winget) para instalar, atualizar e desinstalar programas. Ele vem com o Windows; se faltar, o WinForge oferece repará-lo.
- Internet só para o que depende dela: as atualizações, os programas, os testes de rede e a busca de uma versão nova.

## Idioma

O WinForge roda só em **português do Brasil**: a janela, o menu no terminal, os relatórios, o histórico e os documentos. As versões anteriores traziam inglês e espanhol pelo mecanismo gettext (`lang/*.po`); essas traduções foram retiradas, o seletor de idioma saiu da tela **Sobre o WinForge**, e o parâmetro `-Language` do `WinForge-Console.cmd` deixou de existir. As mensagens que vêm dos programas do Windows (o `winget`, o Microsoft Defender, o DISM, o CHKDSK) continuam saindo no idioma do Windows, porque são esses programas que as escrevem.

## Segurança e privacidade

> [!IMPORTANT]
> Os scripts não são assinados digitalmente, e o Windows pode avisar ao abrir. Baixe só da [página de versões](https://github.com/CFSJCODE/WinForge/releases) e, se quiser, confira o zip no PowerShell: o resultado deve ser igual ao SHA-256 publicado na página da versão.
>
> ```powershell
> Get-FileHash .\WinForge.zip -Algorithm SHA256
> ```

- **Nada do seu PC é enviado.** O WinForge só vai à internet para procurar uma versão nova e baixar a lista de programas e as datas de suporte do Windows (no GitHub), e nos testes de rede que você pede (velocidade, conectividade e IP público). O resto passa pelas ferramentas do Windows e dos programas: Windows Update, Microsoft Defender, winget, Microsoft Store e os atualizadores dos navegadores.
- **Nem tudo tem volta:** o que a limpeza apaga e os programas desinstalados não voltam pelo WinForge. Por isso ele pergunta antes.
- **Os dados do WinForge** (logs, relatórios e históricos) ficam em `%LOCALAPPDATA%\WinForge`. O backup antes de formatar não copia seus arquivos pessoais e guarda as senhas do Wi-Fi em texto: proteja o backup.

## Atualizar e desinstalar

- **Atualizar:** **Sobre o WinForge > Verificar nova versão** baixa a versão nova, confere o SHA-256 e instala com um clique; o WinForge fecha e abre de novo já atualizado. Se algo falhar no meio, os arquivos anteriores voltam. Com o monitor na bandeja ligado, o WinForge avisa quando sai uma versão nova.
- **Desinstalar:** por **Configurações > Aplicativos**, ou abrindo o **WinForge-Setup.cmd** da pasta instalada. Ele pergunta se apaga também os dados em `%LOCALAPPDATA%\WinForge`. Os ajustes do Windows continuam como estão: para voltar ao que era, use antes **Ajustes do Windows > Desfazer ajustes do WinForge**.

## Linha de comando

```powershell
.\WinForge-Console.cmd                      # menu no terminal
.\WinForge-Console.cmd -Action Check -Json  # verificação rápida, em JSON
.\WinForge-Console.cmd -Action Report       # relatório HTML e texto
```

A verificação rápida não pede Administrador e diz o resultado no código de saída: 0 tudo em dia, 1 pontos de atenção, 2 algo crítico, 3 não foi possível avaliar.

## Perguntas frequentes

<details>
<summary><strong>O WinForge deixa o PC mais rápido?</strong></summary>

Ele tira o que pesa sem necessidade (temporários, o que abre com o Windows, programas pesando agora), repara o Windows e mantém tudo em dia. Não promete um número de velocidade: o ganho depende de como o PC estava.
</details>

<details>
<summary><strong>Ele substitui o antivírus?</strong></summary>

Não. A segurança do WinForge usa o Microsoft Defender do próprio Windows: confere a proteção, atualiza as assinaturas e roda a verificação. Com outro antivírus instalado, as ações do Defender ficam de fora.
</details>

<details>
<summary><strong>Mudou algo que eu não queria. Como volto?</strong></summary>

Em **Manutenção > Histórico de mudanças**, cada mudança que tem volta tem o desfazer. Para os ajustes do Windows de uma vez, **Ajustes do Windows > Desfazer ajustes do WinForge**. E o ponto de restauração que o Otimizar cria (nos níveis recomendado e completo) volta o sistema pela Restauração do Sistema do Windows.
</details>

<details>
<summary><strong>Funciona sem internet?</strong></summary>

A limpeza, o diagnóstico, os ajustes e boa parte dos reparos, sim. As atualizações, os programas, os testes de rede e a busca de uma versão nova precisam de internet.
</details>

<details>
<summary><strong>Por que ele pede Administrador?</strong></summary>

Reparar o Windows, instalar atualizações e mudar ajustes do sistema exigem essa permissão. Se você recusar, o WinForge abre assim mesmo, e as ações que precisam dela mostram o escudo e pedem de novo.
</details>

<details>
<summary><strong>Esta versão é a mesma do projeto original?</strong></summary>

Este é um fork de [guilhermehenn/winforge](https://github.com/guilhermehenn/winforge), com a interface reduzida ao português do Brasil e as mudanças próprias publicadas aqui. A versão original segue trilíngue (pt, en, es).
</details>

## Ajuda

Tem uma dúvida ou achou um problema? [Abra uma issue](https://github.com/CFSJCODE/WinForge/issues/new/choose) neste repositório. Para ajudar na análise, informe:

- A versão do WinForge e a versão e build do Windows.
- A interface usada: janela ou terminal.
- A função executada e os passos para reproduzir o problema.
- O resultado esperado e o que aconteceu.
- A mensagem de erro completa ou uma captura de tela.

**Sobre o WinForge > Pacote de suporte** reúne os logs, a verificação rápida e o último relatório em um zip. Antes de compartilhar logs, relatórios ou o pacote, confira o conteúdo e remova informações pessoais.

**Achou uma falha de segurança?** Siga a [política de segurança](.github/SECURITY.md) em vez de abrir uma issue pública.

## Para quem desenvolve

- [Documentação técnica](docs/documentacao-tecnica.md): como o WinForge é feito, onde fica cada coisa e como mudar o código. Quem chega agora começa por "Comece por aqui".
- [Índice da documentação](docs/README.md): o mapa de funcionalidades e a documentação técnica.
- `modules/`: as funções; `gui/`: a janela; `tools/`: assinatura, o zip da versão e o Brand Kit; `brand/`: a marca; `assets/`: os ícones.
- [O que mudou em cada versão](CHANGELOG.md) e o [histórico de builds](docs/historico-de-builds.md).

## Créditos

Baseado em [guilhermehenn/winforge](https://github.com/guilhermehenn/winforge), criado e mantido por [Guilherme Henn](https://github.com/guilhermehenn).

## Licença

[GNU GPL, versão 3 somente](LICENSE) · © 2026 Guilherme Henn e contribuidores.
