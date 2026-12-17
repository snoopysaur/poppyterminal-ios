# Como contribuir

Obrigado pelo interesse. Este documento explica como compilar, testar e propor uma mudança.

## Requisitos

- iOS 17 ou mais novo, só iPhone (família de dispositivo 1).
- Swift 6. Só cair para Swift 5 se uma dependência exigir, e dizer isso na descrição da mudança.
- Um Mac com Xcode 26 para compilar o app. O pacote `Packages/PoppyKit` (lógica sem interface) compila e testa em qualquer sistema com Swift 6.
- [XcodeGen](https://github.com/yonaskolb/XcodeGen) e Python 3.

## Compilar

O arquivo `project.yml` é a fonte de verdade. O `.xcodeproj` e o `Info.plist` são gerados e ficam fora do git.

```sh
xcodegen generate
open PoppyTerminal.xcodeproj
```

## Testar

```sh
# Lógica do protocolo, sem simulador
cd Packages/PoppyKit && swift test

# Cores: confere se ThemeTokens.swift está em dia com design/tokens.json
python -I scripts/gen_theme.py --check

# App no simulador (testes unitários)
xcodebuild test -project PoppyTerminal.xcodeproj -scheme PoppyTerminal \
  -destination "platform=iOS Simulator,name=iPhone 16 Pro" \
  -only-testing:PoppyTerminalTests
```

O fluxo de CI em `.github/workflows/ios.yml` roda os mesmos passos e gera o IPA sem assinatura. Os testes de ponta a ponta (job `e2e`) sobem um servidor de terminal de verdade a partir de um repositório privado do mantenedor, então só rodam no repositório principal, quando a variável `TUIOS_FORK_URL` está definida (ver `scripts/e2e-server.sh`). Sem ela, o job é pulado com um aviso na página da execução, e só os testes do pacote e do app rodam. Quem contribui de fora não precisa nem consegue rodar esse job.

## Regras do projeto

- Cores só pelos tokens do tema: `design/tokens.json`, depois `scripts/gen_theme.py`, depois `App/Design/ThemeTokens.swift` (gerado, não editar à mão), depois `App/Theme.swift`. Não usar `Color(red:)` nem `UIColor(red:)` em tela. Detalhes em [DESIGN.md](DESIGN.md).
- A fonte de pixel (Pixelify Sans Bold) só vai em título de tela, cabeçalho de seção, rótulo de aba e rótulo de botão. Comando, risco e texto longo ficam em SF ou JetBrains Mono.
- Nada de código sob GPL. Só dependências MIT, BSD, Apache ou OFL, listadas em `THIRD_PARTY_LICENSES.md`.
- Sem `NSAllowsArbitraryLoads`.
- SwiftTerm fica fixado em versão exata (ver `project.yml`).
- Nenhum segredo, token, senha, e-mail pessoal nem endereço de servidor no repositório. Endereços entram em tempo de execução (Keychain e Ajustes), nunca no código, nem nos testes: use dados inventados.
- Textos do app em português do Brasil, diretos e curtos.

## Propor uma mudança

1. Abra uma issue descrevendo o problema ou a ideia, antes de uma mudança grande.
2. Faça um fork, crie um ramo a partir de `main` e mantenha a mudança pequena e focada.
3. Rode os testes acima e confirme que passam.
4. Abra um pull request explicando o que mudou e por quê. Mudança visual deve vir com captura de tela.

Ao contribuir, você concorda que o seu código fica sob a licença MIT do projeto.
