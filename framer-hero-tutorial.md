# Tutorial: Implementando a landing page no Framer

## Filosofia geral antes de tocar no canvas

No Framer, **o caos vem de pular etapas**. A ordem certa é:

1. **Tokens (cores + fontes)** → 2. **Estilos de texto** → 3. **Componentes reutilizáveis** → 4. **Layouts de seção** → 5. **Página final**

Se você começar arrastando elementos na página, vai duplicar valores e sofrer quando precisar mudar uma cor ou fonte.

---

## Etapa 1 — Setup do projeto (faça antes de qualquer pixel)

### 1.1 Crie Color Styles
No painel direito → **Styles → Colors → +**. Crie estes tokens com os valores do Figma:

| Token | Hex | Uso |
|---|---|---|
| `text/primary` | `#383838` | Headline, subtítulo |
| `text/muted` | `#787871` | Links do header |
| `text/button` | `#5F5149` | Texto do botão |
| `surface/button` | `#FFFFFF` | Fundo do botão |
| `surface/page` | (cor de fundo bege da página — pegar do frame raiz) | Background |

> Dica: use barra `/` no nome (`text/primary`) — o Framer agrupa visualmente.

### 1.2 Adicione as fontes
Project Settings → **Fonts**. Você precisa de 3 famílias:

- **ITC Garamond Std** (Light Narrow) — headline
- **Devanagari Sangam MN** (Regular) — subtítulo e "Menu"
- **Index** (Regular) — eyebrow e links

> ITC Garamond e Index são pagas. Se não tiver licença, troque por: Garamond → **EB Garamond** (Google) ou **Cormorant Garamond**; Index → **Söhne Mono**, **JetBrains Mono** ou **IBM Plex Mono** (uppercase, tracking apertado dá efeito parecido).

### 1.3 Crie Text Styles
Styles → **Typography**. Mapeie 1:1 com a Hero:

| Nome do estilo | Família | Tamanho | Line-height | Tracking | Transform |
|---|---|---|---|---|---|
| `Display/Hero` | ITC Garamond Light Narrow | 60px | 0.89 | -2.5px | — |
| `Body/Subhead` | Devanagari Sangam MN | 18px | 1.2 | -0.5px | — |
| `Label/Eyebrow` | Index Regular | 12px | 1.0 | normal | UPPERCASE |
| `Nav/Link` | Index Regular | 16px | 1.0 | normal | UPPERCASE |
| `Button/Label` | Devanagari Sangam MN | 16px | 1.2 | — | — |

Depois, **sempre** aplique pelo nome do estilo, nunca digite tamanho/cor direto.

---

## Etapa 2 — Estrutura de páginas e camadas

No painel de páginas (Layers):

```
Home (page)
├── Header              ← componente
├── Hero                ← section frame
├── Hero Visual Band
├── Stats
├── Capabilities
├── Service Pillars
├── Our Process
├── Audience
├── Testimonials
├── Portfolio
└── Contact / Footer
```

**Regra de ouro:** cada seção é um frame com nome claro. Nada solto na página.

---

## Etapa 3 — Componentes reutilizáveis (crie ANTES da Hero)

A Hero usa um componente que aparece 4× no site: o botão **"Start a Project"**. Cria ele uma vez, certo:

### Componente `Button / Primary`
1. New → **Component**
2. Frame de **192 × 51**, fundo `surface/button`, **radius 999px** (pill — não use 283px exato, 999 garante pill em qualquer tamanho)
3. Stack horizontal, padding `0 20px`, align center, space-between
4. **Texto** "Start a Project" com estilo `Button/Label`, cor `text/button`
5. **Círculo** de 42×42 (Ellipse) + **seta** dentro
6. Adicione **Variants**: `Default`, `Hover` (círculo expande, ou troca de cor)
7. Crie **Variable** `label` (Text) para reusar o botão com outros textos depois

### Componente `Nav / Header`
- Stack horizontal, padding `20px`, width fill (100%)
- Logo à esquerda (92×64)
- Links à direita: stack horizontal, gap 5px, com bullets (Ellipse 4×4) entre eles
- "Menu" como item separado à direita

> Por que criar o header como componente já? Porque ele aparece em TODAS as páginas que você vai construir depois.

---

## Etapa 4 — A Hero, passo a passo

### 4.1 Estrutura do frame
- Crie um **Frame** chamado `Hero`
- Width: **Fill** (100% do parent)
- Height: **Fit** (vai pelo conteúdo)
- Padding: `64px 24px` (vertical horizontal — bate com o Figma)
- Stack: **Horizontal**
- Align: **bottom**, justify: **space-between** (no Figma o gap é 389px, mas no Framer use space-between pra ficar responsivo)

### 4.2 Coluna esquerda (CTA + subtítulo) — width 301px
- Stack vertical, gap 20px, align bottom
- Filho 1: texto com estilo `Body/Subhead` → "Identity, presence and brand experience — designed with emotion and intention."
- Filho 2: **instância do `Button / Primary`**

### 4.3 Coluna direita (Headline) — width 722px
- Stack vertical, gap 20px
- Filho 1: texto `Label/Eyebrow` alinhado à direita → "(good branding is worldbuilding)"
- Filho 2: texto `Display/Hero`, width 643px → "We build brand worlds for founders who know they are sitting on something bigger"

### 4.4 Checklist visual
- [ ] Tipografia bate (compare lado a lado com o screenshot do Figma)
- [ ] Botão é a instância do componente, não duplicata
- [ ] Cores vêm dos tokens (clique no texto → cor deve mostrar nome do style, não hex)
- [ ] Nenhum valor mágico hardcoded em cima do estilo

---

## Etapa 5 — Responsividade da Hero

O Figma é só desktop (1440). No Framer você precisa cobrir 3 breakpoints. Atalhos:

- **Desktop (≥1200)**: como está
- **Tablet (810)**: stack continua horizontal mas reduza headline pra ~44px, mantenha coluna direita ~60%
- **Mobile (390)**: troque o stack pra **vertical**, headline ~36px, eyebrow vai pra cima, botão full-width opcional

Crie **Text Style variants** por breakpoint (o Framer permite size diferente por breakpoint dentro do mesmo style) em vez de criar `Display/Hero/Mobile` separado.

---

## Boas práticas que vão te salvar depois

1. **Nomeie tudo.** `Frame 412` é seu inimigo. Renomeie no momento que cria.
2. **Stacks > posicionamento absoluto.** Só use absolute pro círculo decorativo do botão.
3. **Fill/Fit > tamanhos fixos** sempre que possível.
4. **Salve as variantes do botão de uma vez** (Default + Hover). Não volte depois.
5. **CMS pensando à frente:** Portfolio (seção 10) e Testimonials (seção 9) são candidatos óbvios pra CMS Collection. Anote agora, implemente quando chegar lá.
6. **Não copie HTML do Figma Dev Mode pro Framer.** Os valores ajudam, mas a estrutura tem que ser refeita com Stacks nativos do Framer.

---

## Sua progressão sugerida

1. Setup (Tokens + Fonts + Text Styles) — ~30min
2. Componente Button + Header — ~45min
3. Hero desktop — ~30min
4. Hero responsivo (tablet + mobile) — ~30min
5. Próxima parada: **Hero Visual Band** (seção 3, node `50:30`)

---

## Referência rápida — valores extraídos do Figma

**Frame Hero (`50:19`)**
- Padding: 64px (vertical) × 24px (horizontal)
- Gap entre colunas: 389px (use space-between no Framer)
- Align: bottom

**Coluna esquerda (`50:20`)** — 301px
- Subtítulo: Devanagari Sangam MN Regular, 18px / 1.2 / -0.5px, cor `#383838`
- Botão (`50:22`): 192×51px, radius pill, fundo branco
  - Label: 16px, cor `#5F5149`
  - Círculo decorativo: 42×42 com seta de 13px

**Coluna direita (`50:27`)** — 722px
- Eyebrow: Index Regular, 12px, uppercase, alinhado à direita
- Headline: ITC Garamond Std Light Narrow, 60px / 0.89 / -2.5px, width 643px

**Header (`50:4`)**
- Padding: 20px
- Largura interna: 1400px
- Links: Index Regular 16px, cor `#787871`, uppercase, gap 5px, bullets 4×4
- "Menu": Devanagari Sangam MN 20px
