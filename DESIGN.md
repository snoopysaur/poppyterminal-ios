# Design

Modo: operar (uso rápido, uma mão, sessões curtas). Variância visual baixa, movimento discreto, densidade média. Código: `App/Theme.swift` e `App/Design/`.

## Cor (identidade Guild, só escuro)

Fonte única: `design/tokens.json` (Guild ativo; Catppuccin Mocha fica como reserva). O gerador `scripts/gen_theme.py` escreve `App/Design/ThemeTokens.swift`; `Theme.Palette` só dá nomes de papel. Nada de cor crua em tela. Conferir com `python -I scripts/gen_theme.py --check`.

| Papel | Token SwiftUI | Valor | Contraste |
|---|---|---|---|
| Fundo | `Palette.base` | #1B1612 | |
| Barras | `.mantle` | #15110D | |
| Cartão/lista | `.surface` | #2A2119 | |
| Divisor/botão neutro | `.surfaceStrong` | #3A2D20 | |
| Terminal/comando/selo | `.sunken` (crust) | #0E0B08 | |
| Texto | `.text` | #F3E6CC | 14,5 base / 12,8 cartão |
| Texto secundário | `.textSecondary` | #C7B596 | 9,0 base / 7,9 cartão |
| Acento único (ouro) | `.accent` | #E8B04A | 9,2 base; texto sobre ele = `.onAccent` #1B1612 (9,2) |
| Moldura interna (bronze) / externa (ouro velho) | `.border` / `.borderStrong` | #9A6B2F / #C8923F | 3,9 / 6,5 sobre a base |

Estados (`AgentTone`, tabela única do app): precisa de você = pêssego #F29A4B; erro/risco = vermelho #E5575B (só ícone e borda); trabalhando = azul #7FB2E5; terminou = verde #93C96B; ocioso = #8C7B66 (4,4: só ícone/contorno, nunca texto). Texto de selo é sempre `.text`; a cor vai no símbolo e no fio da moldura. Cada estado tem símbolo e rótulo. Contador vermelho leva texto escuro (claro daria 2,9).

Regra: o acento é o ouro; estado não vira enfeite (pêssego significa "precisa de você", nunca decoração). O contraste é conferido por `Tests/ThemeContrastTests` (os pares de papéis e as 16 cores do terminal).

## Tipografia

- SF Pro, com os estilos do sistema (Dynamic Type), em corpo, avisos e risco.
- JetBrains Mono Nerd (`Theme.fontRegular`) só para terminal, comandos e caminhos.
- Pixelify Sans Bold (fonte de pixel, licença OFL, instância estática gerada do arquivo variável) só em título de tela, cabeçalho de seção, rótulo de aba e rótulo de botão. Tamanhos: título 22, cabeçalho 15, aba 11, botão 17.
- `GuildType` e `.guildText(_:)` trocam a fonte de pixel por SF em tamanhos de acessibilidade (AX1 ou maior) e na paisagem compacta.
- Texto em caixa normal no código (a Pixelify Sans tem caixa alta e baixa; o VoiceOver lê como palavra). Pixel nunca em comando, risco ou texto longo.
- A fonte Silkscreen foi testada e descartada: o desenho dela faz N e M parecerem H.

## Moldura

`GuildFrame` (SwiftUI): canto reto, 1 pt escuro + 2 pt (ouro velho ou cor do estado) + 1 pt bronze interno; sem sombra, sem desfoque, sem material; decorativa (escondida do VoiceOver). Tipos: painel, alerta, perigo, selo, botão (ouro com bisel) e botão neutro. Alvo de toque de pelo menos 44 pt. Sobre cartão tingido, a borda usa ouro velho (o bronze não chega a 3:1 ali).

## Componentes (`App/Design/`)

- `AgentTone`: enum de estados (cor, símbolo, rótulo, prioridade, resposta tátil).
- `StatusPill(tone, text?, count?)`: selo escuro quadrado, informativo; ocioso com ícone cinza e rótulo secundário.
- `AgentStateBadge(tone, count?, haptics:)`: selo quadrado de 32 pt escalável, com contador opcional.
- `PoppyView(mood, size:, label:)`: pixel art sem interpolação, 2 quadros a 2 Hz, parada com Reduzir Movimento; `size` múltiplo de 64. Humores: idle, working, attention, done, failed, lost, sleeping, waving.
- `EmptyStateView(kind, primary:, secondary:)`: sobre `ContentUnavailableView`. Tipos: tudo em dia, sem sessões, conectando, rede desligada, acesso negado, servidor inalcançável.
- `PoppyActionStyle` (`.poppyProminent`, `.poppyNeutral`): botão de 44 pt, moldura Guild, rótulo em pixel (SF em acessibilidade).
- `GuildFrame`, `GuildType`, `GuildAppearance` (abas, barra de navegação e seletor).
- `DesignCatalogView` (só Debug): mostra tudo acima; abrir com o argumento `-design-catalog`.

## Telas

- Linhas de lista usam `List` com moldura no fundo da linha (`guildListRow`, `guildRowPadding`). Títulos de tela em pixel na barra (`guildNavTitle`), sem título grande vazio. Toda tela usa `guildScreenTitle`.
- Folha de aprovação: comando em bloco `seal` (escuro); risco em moldura `danger` com título em SF. Negar e Aprovar ficam presos ao pé da folha, lado a lado, com 56 pt (`PoppyActionStyle.thumb`); em tamanhos de acessibilidade empilham. Negar é sempre um toque.
- Aprovação com risco: segurar o botão por 0,8 s (`HoldToApproveButton`). O progresso enche o botão, soltar antes zera, e se o pedido ou o risco mudam o botão recomeça. VoiceOver, Controle por Botão e AssistiveTouch ativam como toque normal e caem numa confirmação extra ("Aprovar mesmo assim"), com Face ID. Pedido sem risco continua com "Uma vez" de um toque.
- Risco nunca escondido: com texto grande ou paisagem, o bloco de risco vem antes do comando; sempre que há risco, o rodapé fixo mostra "Este pedido tem risco" acima de Negar e Aprovar.
- Aba Agentes: a linha mostra "Risco" e até 2 explicações, em SF, com fio e ícone vermelhos.
- Chat: balão da pessoa com moldura ouro, do agente com bronze; pêssego só em "precisa de você".
- Terminal: fundo crust, 16 cores, cursor ouro e seleção pelos tokens (`TerminalContainer.applyGuildColors`). Barra de teclas com esmaecido de 28 pt na borda direita (degradê do fundo transparente para `mantle`, sem desfoque), que some quando a barra já rolou até o fim.
- Ditado (`DictationController`, framework Speech do iOS, pt-BR, no aparelho quando possível): botão de microfone ao lado do campo do chat e na barra de teclas do terminal. O texto entra no campo (chat) ou numa folha de revisão (terminal, sem Enter). Nunca envia sozinho.
- Poppy companheira: cabeçalho do terminal (64 pt, some na paisagem compacta), linha "trabalhando" do chat, e acena uma vez quando a caixa de entrada esvazia. Nunca fica `done` com pedido pendente.

## Movimento e tato

Transições do sistema. `symbolEffect(.pulse)` só no estado trabalhando, desligado com Reduzir Movimento. `.sensoryFeedback`: aviso (novo pedido), erro, sucesso (terminou/aprovado), seleção (trocar janela) e leve na barra de teclas. Com Reduzir Movimento não há animação contínua.

## Ícone e abertura

- Ícone principal (Guild) e alternativo (Mocha), cada um com versões clara, escura e tingida (1024 px, sem transparência) em `App/Assets.xcassets/AppIcon.appiconset` e `AppIconA.appiconset`. O alternativo é escolhido em Ajustes > Ícone do app e só troca o ícone, não as cores.
- Tela de abertura: só cor (`LaunchBackground` = fundo do tema, #1B1612); um teste confere que é igual a `ThemeTokens.base`.
- Licenças: Ajustes > Licenças (Pixelify Sans e JetBrains Mono, com o texto completo da OFL; Nerd Fonts, SwiftTerm e Catppuccin sob MIT).

## Acessibilidade

Dynamic Type, VoiceOver com rótulos de estado, Reduzir Movimento, alvos de 44 pt, contraste AA; a cor nunca é o único sinal de estado. O título da barra decide a fonte também pelo tamanho de texto do sistema (UIKit), porque o item da barra não recebe o `dynamicTypeSize` do ambiente SwiftUI. Em tamanhos de acessibilidade, as telas Agentes e Sessões empilham os elementos em coluna e o `StatusPill` quebra o texto em vez de passar da largura.

## Testes e capturas (só Debug)

`-skip-notification-prompt` evita o pedido de notificação por cima das telas. `-fixture-sheet-risco` abre a folha real com um pedido de risco fixo. `-fixture-inbox` abre a aba Agentes com pedidos fixos, `-fixture-sessoes` a aba Sessões com contadores de todos os estados, `-fixture-hold-meio` congela o progresso do botão de segurar em 50% e `-assistive-stub` simula o VoiceOver.
