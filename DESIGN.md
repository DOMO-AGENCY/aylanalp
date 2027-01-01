# DESIGN.md — Nutrição Sem Fronteiras (Aylana Mamede)

> Contrato visual e de movimento da Landing Page oficial **Nutrição Sem Fronteiras** (`aylanalp.vercel.app`). Baseado no método `Design-System-Agente` (`02-design-system.md`) e adaptado 100% à identidade oficial da marca Aylana Mamede.

## Identidade

- **Marca:** Aylana Mamede · Nutricionista (`@nutriaylanamamede`)
- **Produto:** Nutrição Sem Fronteiras — Cardápios Estratégicos em Portugal + Pack de Receitas Sem Lactose e Sem Glúten
- **Personalidade em 3 palavras:** acolhedor, editorial, confiável
- **Arquivos oficiais:** `assets/simbolo-verde-escuro.png`, `assets/logo-verde.png`, `assets/logo-branco.png`, `assets/favicon.png`

## Tokens

### Cores (por papel funcional)

| Token CSS | Valor | Papel |
|---|---|---|
| `--canvas` | `#FAF7F0` | Fundo principal da página (off-white quente) |
| `--surface` | `#FFFFFF` | Cards e painéis principais |
| `--surface-2` | `#EAF1E6` | Fundos suaves, círculos de check, avatares |
| `--brand` | `#265424` | Verde principal das faixas e gradientes |
| `--brand-mid` | `#1A3E18` | Tom intermediário do gradiente escuro |
| `--brand-deep` | `#0F2A0F` | Verde floresta profundo (CTA escuro, card de oferta, footer) |
| `--brand-accent` | `#2F682B` | Destaque tipográfico, ícones e números |
| `--sage` | `#B7D19E` | Verde-sálvia (faixa intermediária, card destaque, pílulas) |
| `--sage-ink` | `#24401C` | Texto de alto contraste sobre `--sage` |
| `--hairline` | `#E2DDD2` | Bordas sutis de 1px e divisórias |
| `--cta` | `#56C868` | CTA principal (verde vivo de alta conversão) |
| `--cta-bevel` | `#329F43` | Chanfro inferior/lateral do CTA principal |
| `--ink-strong` | `#1C241B` | Títulos de alta hierarquia |
| `--ink` | `#333333` | Texto corrido principal |
| `--ink-muted` | `#585858` | Subtítulos e textos de apoio |

### Tipografia

- **Display / Headlines:** `Questrial` (`--font-display`)
- **Editorial / Números & Títulos Serif:** `DM Serif Display` (`--font-serif`)
- **UI / Corpo / Badges / FAQ:** `Montserrat` (`--font-sans`)
- **Preços e Cronômetro:** `Bricolage Grotesque` (`--font-price`) com `font-variant-numeric: tabular-nums`
- **Regras:** `text-wrap: balance` em títulos (`h1`, `h2`, `h3`); largura de leitura controlada; escala mobile dedicada (`<= 1023px` e `<= 560px`).

### Espaçamento, Raios e Sombras

- **Grade de espaçamento:** múltiplos de 4/8px (`4, 8, 12, 16, 24, 32, 48, 64, 80px`).
- **Raios padronizados:** `--radius-sm: 8px` (badges/pills), `--radius-md: 12px` (botões/cards compactos), `--radius-lg: 20px` (cards principais e frames de imagem), `--radius-xl: 24px` (painéis de destaque e oferta).
- **Alvos de toque:** mínimo `44px × 44px` em botões interativos no mobile.

### Motion Tokens (Emil + Transitions-dev)

- `--duration-stagger: 40ms` (entrada escalonada dos cards do Bento)
- `--duration-quick: 150ms` (feedback tátil, micro-estados)
- `--duration-fast: 240ms` (hovers, botões, setas, troca de painéis)
- `--duration-base: 320ms` (accordion FAQ, transições de mídia)
- `--duration-slow: 420ms` (scroll reveal de seções e carrossel)
- `--ease-smooth-out: cubic-bezier(0.22, 1, 0.36, 1)` (curva principal de entrada/superfície)
- `--ease-press: cubic-bezier(0.2, 0, 0, 1)` (resposta tátil de clique)

## Componentes e Microinterações

- **Base conceitual:** `shadcn/ui` (estados completos: `default`, `hover`, `active`, `focus-visible` acessível na paleta Aylana) adaptado em HTML/CSS nativo zero-dependências.
- **CTAs (`.cta-button`):** chanfro 3D refinado com brilho superior interno (`inset`), seta que desloca `(2px, -2px)` no hover, press tátil `scale(0.985)` e anel `focus-visible` sem animar `box-shadow` nem `filter`.
- **Showcase de Bônus:** crossfade suave em GPU (`opacity` + `transform`) em vez de `display: none`.
- **FAQ Accordion:** abertura fluida via `grid-template-rows: 0fr → 1fr` (sem reflow de `max-height`).
- **Marquee de Depoimentos & Setinha do Hero:** pausados automaticamente fora da viewport via `IntersectionObserver`.
- **Acessibilidade de Movimento:** `@media (prefers-reduced-motion: reduce)` desliga/encurta todas as animações e transições.

## Regras Invioláveis desta Marca

- Nunca remover, ocultar ou alterar copy validada, oferta, preço (`R$ 97,00`), imagens reais ou links de checkout (`https://pay.kiwify.com.br/1tjAC7a`).
- Nunca inventar métricas, números ou depoimentos.
- Efeitos de hover com elevação ou zoom ficam restritos a `@media (hover: hover) and (pointer: fine)` para não travar toque no mobile.
- `backdrop-filter` limitado a `blur(12px)` para manter 60fps constantes em celulares.
