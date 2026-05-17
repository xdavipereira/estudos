# Figma MCP → Framer com Claude Code

Guia rápido de como aproveitar o Figma MCP para implementar um protótipo no Framer usando Claude Code.

## O que o Figma MCP entrega

O Figma MCP **lê** o protótipo de forma estruturada (não é screenshot):

- **Inspecionar nodes**: dado um node (ex: `50:3`), retorna hierarquia, tipos (Frame, Text, Component, Instance), nomes e propriedades.
- **Design tokens**: cores (fills, strokes), tipografia (família, peso, tamanho, line-height), espaçamentos, raios, sombras — normalizados.
- **Layout**: auto-layout, constraints, dimensões, padding.
- **Componentes e variantes**: identifica componentes reutilizáveis e suas variantes.
- **Assets**: referências de imagens/ícones (com possibilidade de exportar em lote).
- **Código de referência**: alguns endpoints retornam esqueleto de CSS/React mapeado do design.

## Como otimizar o trabalho

### 1. Tokens primeiro, layout depois
Antes de recriar qualquer tela:
- Pedir ao Claude para ler o protótipo e listar **todas** as cores e tipografias únicas.
- Criar **Color Styles e Text Styles no Framer** espelhando esses tokens uma única vez.

Sem isso, vai entrar hex hardcoded em cada elemento → inconsistência e manutenção impossível.

### 2. Inventário de componentes
Pedir ao Claude para mapear o que é **componente reutilizável** vs. one-off. Isso define o que vira componente no Framer e o que é só frame solto. Decidir antes evita retrabalho.

### 3. Trabalhar por seção, não tela inteira
Quebrar em pedaços (Hero, NavBar, Card, Footer):
- Claude descreve **uma seção** com base no Figma MCP.
- Avaliar → aprovar/ajustar → próxima.

Lote grande = muitos popups de aprovação MCP + retrabalho.

### 4. Figma MCP como "fonte de verdade" na revisão
Depois de montar uma seção no Framer, pedir ao Claude para comparar com o node original e listar diferenças (cor, espaçamento, fonte). Checklist objetivo > olhômetro.

### 5. Atalhos que economizam horas
- **Testar primeiro o plugin oficial Figma→Framer** (separado do MCP). Se cobrir 70%, MCP fica só pra refino.
- **Exportar imagens/ícones em lote** via Figma MCP, não um por um.
- **Naming convention**: usar nomes iguais aos do Figma no Framer.

### 6. Memo do projeto no workspace
Manter um `notas-figma.md` com tokens, inventário de componentes, decisões Figma↔Framer. Toda nova sessão do Claude lê esse arquivo e mantém coerência — sem re-explicar o projeto.

### 7. Limites honestos
O Figma MCP **lê**, não **decide design**. Não vai dizer "essa seção está mal estruturada"; reporta o que está lá. Decisões de adaptação (auto-layout horizontal no Figma → Stack vertical mobile no Framer) ficam com você + Claude raciocinando juntos.

## TL;DR do ganho real

**Sem Claude Code:** abrir Figma, anotar cor, ir ao Framer, colar, repetir 200x.

**Com Claude Code + Figma MCP + Framer MCP:** descrever intenção ("crie os Text Styles do design system a partir do Figma"), aprovar, e o Claude executa em lote — você revisa, não digita.
