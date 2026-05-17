# Exportando assets do Figma como SVG

Boa — esse fluxo é manual no Figma mesmo (o MCP só extrai PNGs/contexto, não exporta SVG diretamente). Mas já está mapeado exatamente o que selecionar.

## Assets que você precisa + onde estão

| Asset | Node ID no Figma | O que é |
|---|---|---|
| **Logo** | `50:6` | Frame 92×64 (logo no header) |
| **Bullet** | `50:14` ou `50:16` | Ellipse 4×4 (separador entre links) |
| **Seta do botão** | `50:26` | Linha/path da seta dentro do círculo do CTA |
| **Círculo do botão** (bônus) | `50:25` | Ellipse 42×42 atrás da seta |

## Como copiar como SVG (3 formas — escolha a mais rápida)

### Método 1 — Copy as SVG (o mais rápido)

1. No Figma, aperte **`/`** (barra) → cole o node ID → Enter. Isso pula direto pro elemento.
   - Ou: use o painel de Layers à esquerda e procure pelo ID.
2. Com o elemento selecionado:
   - **Mac:** `Cmd + Shift + C` → escolha **"Copy as SVG"**
   - **Windows:** `Ctrl + Shift + C` → **"Copy as SVG"**
3. No Framer, abra um Frame e cole (`Cmd/Ctrl + V`). Ele vira um **Graphic** nativo, vetor, sem perda.

### Método 2 — Drag direto pro arquivo (se preferir salvar local)

1. Selecione o elemento
2. Painel direito → seção **Export** → **+** → escolha **SVG**
3. Clique em **Export <nome>** → salva o arquivo
4. Arraste o `.svg` pro Framer

### Método 3 — Copiar via Dev Mode

Se o link tem `?m=dev`, você já está em Dev Mode:
1. Clique no elemento
2. Painel direito mostra um botão **"Copy as SVG"** direto na seção de export
3. Cola no Framer

## Dicas pra não escorregar

- **Logo (`50:6`)**: o Figma marca como `<img>` no Dev Mode (asset PNG). Antes de copiar, verifique se dentro do frame existem vetores reais — clique pra entrar. Se for só uma imagem rasterizada importada, não tem como virar SVG. Nesse caso peça o arquivo original ao designer (.svg ou .ai).
- **Bullet (`50:14`)**: é uma Ellipse 4×4 pura. Vai sair como `<circle>` perfeito.
- **Seta (`50:26`)**: é um path vetorial pequeno. Cole no Framer dentro do componente `Button / Primary`.
- **No Framer**, depois de colar, **renomeie o Graphic** imediatamente (ex: `icon/arrow`, `icon/bullet`, `logo/main`). Senão vira `Graphic 87` e você se perde.
- Se quiser **trocar a cor** do SVG no Framer depois, certifique-se que o SVG colado tem **fill como cor sólida** (não gradient). Aí o Framer permite override de cor no painel direito.

## Onde usar cada um

- `logo/main` → dentro do componente `Nav / Header`
- `icon/bullet` → 2x dentro do `Nav / Header` (entre os links)
- `icon/arrow` → dentro do componente `Button / Primary`, sobre o círculo
