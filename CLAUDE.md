# Regras do repositório

Repositório público: nenhum segredo, token, e-mail nem endereço de servidor. Endereços entram em tempo de execução (Keychain e Ajustes), nunca no código.

- Alvo: iOS 17 ou mais novo, só iPhone, Swift 6.
- Cores só pelos tokens do tema: `design/tokens.json`, `scripts/gen_theme.py`, `App/Design/ThemeTokens.swift` (gerado, não editar à mão), `App/Theme.swift`. Conferir com `python -I scripts/gen_theme.py --check`. Sem `Color(red:)` nem `UIColor(red:)` em tela.
- A fonte de pixel (Pixelify Sans Bold, OFL) só em título de tela, cabeçalho de seção, rótulo de aba e rótulo de botão; volta para SF em tamanhos de acessibilidade e na paisagem compacta (`App/Design/GuildType.swift`). Comando, risco e texto longo ficam em SF ou JetBrains Mono.
- Só dependências MIT, BSD, Apache ou OFL; nada de código GPL. SwiftTerm fica fixado em versão exata (ver `project.yml`).
- Sem `NSAllowsArbitraryLoads`.
- `project.yml` é a fonte de verdade; `.xcodeproj` e `Info.plist` são gerados e ignorados pelo git.
- A validação de compilação e testes roda no CI (GitHub Actions).

Como compilar, testar e propor mudanças: veja [CONTRIBUTING.md](CONTRIBUTING.md).
