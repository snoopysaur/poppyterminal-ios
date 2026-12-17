<p align="center">
  <img src="App/Assets.xcassets/AppIcon.appiconset/AppIcon-Light.png" alt="Ícone do PoppyTerminal" width="128">
</p>

<p align="center">Português | <a href="README.en.md">English</a></p>

<h1 align="center">PoppyTerminal</h1>

<p align="center"><b>Veja pelo iPhone o que os seus agentes de código pedem e responda sem voltar à mesa.</b></p>

<p align="center">
  <img src="docs/img/selo-versao.svg" alt="versão 0.5.0">
  <img src="docs/img/selo-ios.svg" alt="iOS 17 ou mais novo">
  <img src="docs/img/selo-licenca.svg" alt="licença MIT">
</p>

<p align="center">
  <a href="https://github.com/snoopysaur/poppyterminal-ios/releases/tag/v0.5.0">Baixar o IPA da versão 0.5.0</a>
  &nbsp;·&nbsp; <a href="#instalar">Como instalar</a>
  &nbsp;·&nbsp; <a href="#duvidas-frequentes">Dúvidas frequentes</a>
</p>

---

## O que é

PoppyTerminal é um aplicativo de iPhone que serve de controle remoto para um servidor de terminal que roda no seu computador. Ele mostra as sessões abertas lá, avisa quando um agente de código (como o Claude Code) precisa de você e deixa aprovar ou negar o pedido pelo celular. Também abre o terminal de uma janela específica, sem mexer no que está em foco no computador.

Ele não é um cliente SSH genérico: foi feito para conversar com um servidor de terminal que entende sessões, janelas e agentes.

- **Sessões:** lista as sessões do servidor, com o estado de cada janela (precisa de você, trabalhando, terminou, erro, ocioso).
- **Agentes:** caixa de entrada com aprovações, perguntas, erros e términos. Mostra o comando e o risco do pedido, e pede Face ID ao aprovar ou responder.
- **Terminal e conversa:** terminal completo (SwiftTerm) com barra de teclas, e uma visão de conversa de leitura mais fácil quando a janela roda um agente.
- **Ditado:** botão de microfone que transforma a fala em texto. O texto fica na tela para você revisar e nunca é enviado sozinho.

## O que você precisa

| Item | Requisito |
|---|---|
| Aparelho | iPhone com iOS 17 ou mais novo (iPad ainda não é um alvo) |
| Servidor | Um servidor de terminal compatível rodando no seu computador, acessível por HTTPS a partir do iPhone (veja a nota abaixo) |
| Assinatura | Para instalar o IPA, um serviço de assinatura seu (veja Instalar) |
| Internet | Só para chegar ao seu servidor; o app não usa nenhum outro serviço |

> [!IMPORTANT]
> O app não funciona sozinho: ele precisa do servidor do lado do computador, que fala o protocolo que o app espera. Esse servidor ainda não tem publicação própria nem guia de instalação. Se você quer testar o app hoje, abra uma issue e conte o seu caso.

## Instalar

<a id="instalar"></a>

Hoje a única forma de instalar é pelo IPA da página de Releases. Ele **não está assinado** e não está na App Store nem no TestFlight.

1. Baixe o arquivo `PoppyTerminal-v0.5.0.ipa` na [página da versão 0.5.0](https://github.com/snoopysaur/poppyterminal-ios/releases/tag/v0.5.0).
2. Assine e instale o IPA com um serviço de assinatura que você mesmo contrate, ou com uma ferramenta de assinatura própria. O repositório não indica nem recomenda um serviço específico.
3. No iPhone, abra o app, informe o endereço HTTPS do seu servidor, o usuário e, se o servidor pedir, a senha. A senha fica no Keychain do aparelho; o endereço e o usuário ficam nas preferências do app.

> [!NOTE]
> A assinatura é do serviço que você escolher, e a validade e os limites dela (prazo para reassinar, número de aparelhos) dependem dele, não do PoppyTerminal.

Os arquivos de versões antigas continuam na página de Releases, marcados como pré-lançamento. Use a mais recente.

## Primeiros passos

1. Abra o app e preencha a tela de conexão (endereço, usuário e senha opcional).
2. Na aba **Sessões**, escolha uma sessão e uma janela para abrir o terminal.
3. Na aba **Agentes**, toque num pedido para ver o comando e o risco.
4. Para aprovar um pedido com risco, segure o botão por 0,8 s. Negar é sempre um toque.
5. Em **Ajustes**, você troca o ícone do app e vê as licenças.

## Privacidade e dados

- O app só fala com o servidor que você configura. O código do app não tem telemetria, análise de uso nem chamada a serviço de terceiros (a exceção é o ditado, abaixo).
- A senha fica no Keychain do iPhone. O endereço e o usuário ficam nas preferências do app.
- Os avisos são notificações locais do próprio iPhone. O app não usa serviço de push.
- O ditado usa o reconhecimento de fala do iOS (framework Speech), em português do Brasil, no aparelho quando o iOS permite. O tratamento do áudio é o do sistema da Apple.
- Aprovar ou responder a um pedido, e enviar mensagem ao agente pelo chat, pede Face ID (ou a senha do iPhone, se o Face ID falhar), com uma carência curta para pedidos sem risco. Negar e digitar no terminal não pedem.

## Dúvidas frequentes

<a id="duvidas-frequentes"></a>

<details><summary><b>O app abre, mas não mostra nada.</b></summary>

Falta o servidor do lado do computador, ou o endereço está errado. O app aceita só endereços HTTPS válidos.
</details>

<details><summary><b>Posso instalar pela App Store?</b></summary>

Não. O app não está na App Store nem no TestFlight. A instalação é pelo IPA, com assinatura própria.
</details>

<details><summary><b>Aprovar não funciona, o app só deixa ler.</b></summary>

O servidor só aceita aprovações de quem ele reconhece pela identidade na rede privada que você usa para chegar a ele. Sem isso, o app fica em modo de leitura e mostra um aviso na tela.
</details>

<details><summary><b>Funciona no iPad?</b></summary>

O projeto é feito para iPhone. O iPad não é um alvo desta versão.
</details>

<details><summary><b>O app avisa com a tela bloqueada?</b></summary>

Os avisos são locais, sem serviço de push. Não conte com aviso em segundo plano nesta versão.
</details>

## Versões

Cada versão está na [página de Releases](https://github.com/snoopysaur/poppyterminal-ios/releases) com o que mudou. A versão atual é a 0.5.0. É uma versão inicial e o IPA não é assinado.

## Contribuir

As issues estão abertas e pull requests são bem-vindos, sem prazo de resposta.

## Para quem mantém o projeto

<details><summary>Compilar, testar e contribuir</summary>

O guia completo está em [CONTRIBUTING.md](CONTRIBUTING.md). O resumo:

```sh
xcodegen generate                      # gera o projeto do Xcode a partir de project.yml
cd Packages/PoppyKit && swift test     # lógica do protocolo, sem simulador
python -I scripts/gen_theme.py --check # confere os tokens de cor
```

O projeto usa Swift 6, SwiftUI e iOS 17 como mínimo. O desenho visual está descrito em [DESIGN.md](DESIGN.md).
</details>

## Licença e créditos

Código sob licença MIT (arquivo [LICENSE](LICENSE)). Terceiros, com suas licenças, em [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md): SwiftTerm, JetBrains Mono, Nerd Fonts, Pixelify Sans e a paleta Catppuccin.
