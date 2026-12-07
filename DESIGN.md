# Ritmo — design

Primeiro registro do design, escrito em 07/12/2026 a partir do código (`src/app.css`,
`src/ui.jsx`, `index.html`). Não existe `MASTER.md`: este arquivo é o dono dos tokens.
Mudança visual se confere contra ele; token novo entra aqui e no CSS no mesmo commit.

## Identidade

App de rotina pessoal, feito primeiro para o iPhone (PWA em tela cheia). Lilás como
único destaque, rosa para sequência e gasto, verde para entrada. Cartões brancos
arredondados sobre um fundo claro com dois brilhos suaves no topo.

## Cores (`:root` em `src/app.css`)

| Token | Claro | Escuro | Uso |
|---|---|---|---|
| `--bg` | `#FAF7FE` | `#120E1A` | fundo |
| `--glow-1` / `--glow-2` | `#E9DAFC` / `#FBE2EE` | `#2C1D47` / `#3B1E31` | os dois brilhos do topo |
| `--surface` / `-2` / `-3` | `#FFFFFF` / `#F6F1FD` / `#EFE7FB` | `#1C1628` / `#241C34` / `#2E2440` | cartão, campo, trilho de anel |
| `--line` / `--line-strong` | `#E8DEF8` / `#D7C6F2` | `#312744` / `#473862` | divisórias |
| `--ink` / `-2` / `-3` | `#241B33` / `#574B6D` / `#8B7DA4` | `#F6F1FC` / `#C4B7D9` / `#8E80A8` | texto |
| `--lilac` / `--accent-fill` | `#6B3FC9` | `#C6ABFF` / `#B295F5` | destaque, botão principal |
| `--lilac-2` / `-3` / `-soft` | `#A47BF0` / `#C9B2F7` / `#EEE5FD` | `#A47BF0` / `#6D4FA8` / `#292040` | tons do destaque |
| `--on-accent` | `#FFFFFF` | `#190F2C` | texto sobre o botão principal |
| `--rose` / `--rose-2` / `--rose-soft` | `#C2396F` / `#EC9BBD` / `#FBE4ED` | `#F3A8C8` / `#C9719A` / `#3A2233` | sequência, gasto |
| `--in` / `--in-soft` | `#1B8A69` / `#DEF3EC` | `#5FD9AE` / `#153A2F` | entrada de dinheiro |

`--shadow-card` (sombra do cartão) muda no escuro. O tema segue o sistema; Ajustes força claro ou escuro por `data-theme` no `<html>`.

## Tipografia

- **Outfit** 500/600/700: títulos (barra de cima 23 px, cartão 15 px, números grandes).
- **Hanken Grotesk** 400–700: texto corrido (13 a 14,5 px).
- **DM Mono** 400/500: horas e valores (`.num`, números tabulares).
- Rótulo (`.label`): 10,5 px, caixa alta, espaçamento 0,11em.

## Forma

- Cartão: raio 20 px, padding 16 px, `--shadow-card`.
- Raio: botão principal 16 px, campo 15 px, botão secundário e de ícone 14 px; pílula e chip 999 px.
- Espaço entre cartões: 14 px. Margem lateral no celular: 20 px.

## Movimento (`src/ui.jsx`)

- `SUAVE` 420 ms, `cubic-bezier(.22,1,.36,1)`: o menu empurrando a tela.
- `RAPIDO` 260 ms: troca de tela.
- `MOLA` (520/24): o "sim" que passa e volta. `MOLA_CALMA` (300/32): folha de baixo, botões.
- `CASCATA` 45 ms por cartão na entrada da tela.
- No CSS: `--e` (a mesma curva), `--t` 260 ms e `--t-fast` 160 ms.
- Animações desligáveis em Ajustes (`MotionConfig reducedMotion`).

## Layout por largura

Decidido em 07/12/2026, entre duas variantes mostradas lado a lado com telas reais.

| Largura | Menu | Conteúdo |
|---|---|---|
| até 619 px | gaveta atrás da tela, aberta por botão ou arrasto (a tela encolhe e vai para a direita) | uma coluna, largura toda |
| 620 a 1023 px | igual ao celular | uma coluna centralizada, no máximo 640 px; folhas de baixo com no máximo 560 px |
| 1024 px ou mais | **fixo à esquerda** (264 px), sem botão nem arrasto | **duas colunas** que fluem, até 1120 px |

- Por que duas colunas: os cartões foram desenhados para ~350 px, a largura do
  celular. Duas colunas de ~345 a 530 px mantêm o cartão no tamanho em que ele foi
  pensado. A rolagem cai nas telas de muitos cartões curtos (Hoje, Ajustes); a de cartão
  comprido ganha pouco, porque cartão não quebra entre colunas.
- Cartão com a classe `largo` ocupa as duas colunas (o texto de Metas, o treino do dia,
  que põe os exercícios lado a lado).
- Folha aberta é modal: menu, cabeçalho e conteúdo ficam `inert`, e o menu fixo esmaece.
- O botão "Lançamento" acompanha a borda da coluna, não a da janela.
- A ordem de leitura é a do celular: desce a coluna da esquerda, depois a da direita.
  O Tab segue a mesma ordem.
- No celular nada mudou: a regra nova só existe acima de 620 px.

## O que não fazer

- Centralizar a casca com `transform` num elemento que tem filhos `position: fixed`:
  o `transform` vira o bloco de contenção deles. Foi o bug de 06/11 a 07/12/2026, que
  deixava o app com 260 px no notebook.
- Pôr `transform` em CSS no `.app`: o framer-motion escreve o transform dele (o empurrão
  do menu) por cima.
