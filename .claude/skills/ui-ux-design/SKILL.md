---
name: ui-ux-design
description: >
  Guia de design de UI/UX com boas práticas priorizadas pra web e mobile — acessibilidade,
  tipografia, cor, layout responsivo, animação, formulários, navegação e visualização de dados,
  com recomendações por stack (React, Next.js, Vue, Svelte, SwiftUI, React Native, Flutter,
  Tailwind, shadcn/ui, entre outros). Use quando o usuário pedir "desenhar uma tela", "escolher
  paleta de cores", "revisar UX", "melhorar acessibilidade", "sistema de design", "componente de
  UI", "layout responsivo", "animação de interface", "gráfico/dashboard", ou /ui-ux-design.
---

# /ui-ux-design — Design de UI/UX

Skill de conhecimento e checklist pra decisões de UI/UX: estrutura de tela, escolhas visuais (cor, tipografia, layout), padrões de interação e controle de qualidade de experiência. Diferente da `/front-end` (que foca em direção estética e identidade visual distinta), essa skill foca em **usabilidade, acessibilidade e consistência** — as regras que fazem uma interface funcionar bem, não só parecer bonita. As duas se complementam: usar `/front-end` pra definir a personalidade visual e `/ui-ux-design` pra garantir que ela funciona na prática.

## Dependências

- **Identidade visual (se existir):** `identidade/design-guide.md` — cores, tipografia e elementos já definidos mandam sobre qualquer sugestão nova
- **Contexto do negócio e preferências (se existir):** `_memoria/empresa.md`, `_memoria/preferencias.md` — público-alvo e tom, quando disponíveis
- Se nada disso existir ou estiver em branco, seguir o pedido do usuário e as boas práticas abaixo — não travar o trabalho esperando esses arquivos

## Quando usar / quando não usar

**Usar quando:** desenhar telas novas, criar ou refatorar componentes de UI, escolher sistema de cor/tipografia/espaçamento/layout, revisar uma UI existente em busca de problemas de UX/acessibilidade/consistência, implementar navegação/animação/comportamento responsivo, ou melhorar a qualidade percebida e a usabilidade de algo já construído.

**Não usar pra:** lógica pura de backend, design de API/banco de dados, performance não-visual, infraestrutura/DevOps, scripts sem interface — a menos que a tarefa mude como algo **parece, se comporta ou é usado**.

---

## Categorias de regras por prioridade

Seguir a ordem 1→10 pra decidir o que revisar/resolver primeiro quando há conflito de tempo ou escopo.

| Prioridade | Categoria | Impacto | Deve ter | Evitar |
|---|---|---|---|---|
| 1 | Acessibilidade | CRÍTICO | Contraste 4.5:1, texto alternativo em imagem, navegação por teclado, aria-labels | Remover o anel de foco, botões só com ícone sem label |
| 2 | Toque e interação | CRÍTICO | Área mínima 44×44px, espaçamento 8px+, feedback de carregamento | Depender só de hover, mudança de estado instantânea (0ms) |
| 3 | Performance visual | ALTO | WebP/AVIF, lazy loading, reservar espaço (CLS &lt; 0.1) | Layout thrashing, cumulative layout shift |
| 4 | Escolha de estilo | ALTO | Combinar com o tipo de produto, consistência, ícones em SVG (nunca emoji) | Misturar flat e skeuomórfico sem critério, emoji como ícone |
| 5 | Layout e responsivo | ALTO | Breakpoints mobile-first, viewport meta, sem scroll horizontal | Scroll horizontal, largura fixa em px, desabilitar zoom |
| 6 | Tipografia e cor | MÉDIO | Base 16px, line-height 1.5, tokens de cor semânticos | Texto &lt; 12px no corpo, cinza sobre cinza, hex cru espalhado no código |
| 7 | Animação | MÉDIO | Duração 150-300ms, movimento com significado, continuidade espacial | Animação só decorativa, animar width/height, ignorar reduced-motion |
| 8 | Formulários e feedback | MÉDIO | Label visível, erro perto do campo, texto de ajuda, revelação progressiva | Label só como placeholder, erros só no topo, sobrecarregar tudo de uma vez |
| 9 | Navegação | ALTO | Botão voltar previsível, bottom nav com no máx. 5 itens, deep linking | Nav sobrecarregada, comportamento de voltar quebrado, sem deep link |
| 10 | Gráficos e dados | BAIXO | Legenda, tooltip, cores acessíveis | Depender só da cor pra transmitir significado |

---

## Workflow

### Passo 1 — Entender o pedido

Extrair do pedido do usuário:

- **Tipo de produto:** SaaS, e-commerce, portfólio, dashboard, entretenimento, ferramenta, produtividade, ou híbrido
- **Público e contexto de uso:** faixa etária, contexto (trajeto, lazer, trabalho)
- **Palavras-chave de estilo:** lúdico, vibrante, minimalista, dark mode, content-first, imersivo etc.
- **Stack:** detectar pelo projeto — `package.json` (react/next/vue/svelte/nuxt/@angular), `pubspec.yaml` (Flutter), `*.xcodeproj`/`Package.swift` (SwiftUI), `composer.json` (Laravel), marcadores de React Native (`app.json` + dependência `react-native`). Se não der pra detectar, **perguntar ao usuário** — nunca assumir um default silenciosamente, isso desvia toda recomendação seguinte.

### Passo 2 — Montar o sistema de design

Definir, com base no Passo 1 e na tabela de prioridades acima:

- **Estilo:** nomear a linguagem visual (ex: minimalismo, glassmorphism, brutalismo, bento grid, editorial, skeuomórfico) — coerente com o tipo de produto, não escolhido por padrão
- **Paleta de cores:** 4-6 cores nomeadas com função clara (fundo, texto, destaque, estado de erro/sucesso), checando contraste mínimo 4.5:1
- **Tipografia:** par de fontes (display + corpo, mais uma utilitária se precisar de dados/legendas), escala com pesos e espaçamento intencionais
- **Layout:** grid e breakpoints mobile-first, sem depender de largura fixa em px
- **Animação:** onde faz sentido ter movimento, com duração 150-300ms e propósito (não decoração pura) — sempre respeitando `prefers-reduced-motion`
- **Anti-padrões a evitar:** listar explicitamente o que NÃO fazer nesse projeto (ex: "nada de emoji como ícone", "nada de scroll horizontal")

Se `identidade/design-guide.md` já existir e estiver preenchido, ele manda — usar os tokens de lá em vez de propor um sistema novo do zero.

### Passo 2b — Persistir o sistema de design (opcional)

Pra manter consistência entre sessões, salvar o sistema definido em:

```
identidade/ui-ux/<slug-do-projeto-ou-tela>/MASTER.md   ← fonte de verdade geral
identidade/ui-ux/<slug-do-projeto-ou-tela>/paginas/<nome-da-tela>.md  ← overrides específicos de uma tela
```

Antes de regravar um `MASTER.md` já existente, **ler o conteúdo atual primeiro** — não sobrescrever decisões já tomadas sem avisar o usuário o que vai mudar.

Ao construir uma tela específica: ler o `MASTER.md`; se existir um override em `paginas/<nome>.md`, ele prevalece pra essa tela; senão, usar as regras do Master.

### Passo 3 — Aprofundar por dimensão (se precisar)

Pra decisões específicas, usar WebSearch pra validar contra referências reais em vez de inventar dado técnico (ex: valor exato de contraste de uma paleta, nome de fonte específica, benchmark de performance) — sempre que a resposta não for uma boa prática genérica e amplamente conhecida.

| Necessidade | Onde focar |
|---|---|
| Padrões de tipo de produto | Categoria 4 (Escolha de estilo) |
| Paleta de cores | Categoria 6, checar contraste real |
| Tipografia | Categoria 6, buscar pares de fonte validados (ex: Google Fonts) |
| Gráficos/dashboard | Categoria 10 |
| Ícones | Categoria 4 — sempre SVG, nunca emoji |
| Animação | Categoria 7 — duração, propósito, reduced-motion |
| Navegação | Categoria 9 |

### Passo 4 — Diretrizes por stack

Aplicar as práticas específicas da stack detectada no Passo 1:

- **Web (React, Next.js, Vue, Nuxt, Svelte, Astro, Angular, HTML/Tailwind, shadcn/ui):** performance de renderização (evitar re-render desnecessário, lazy loading de rotas/imagens), semântica HTML, foco visível, SSR/CSR considerando CLS
- **Mobile nativo (SwiftUI, React Native, Flutter, Jetpack Compose):** safe areas, gestos nativos da plataforma, feedback tátil, dark mode com contraste testado, comportamento de voltar nativo do SO
- **Desktop (WPF, WinUI, Avalonia, JavaFX):** densidade de informação maior tolerada, atalhos de teclado, redimensionamento de janela
- **Data viz (Three.js, bibliotecas de gráfico):** acessibilidade de cor (não depender só de cor pra codificar dado), legendas e tooltips sempre presentes

### Passo 5 — Checklist antes de entregar

Antes de considerar a UI pronta, confirmar:

- [ ] Contraste de texto ≥ 4.5:1 e navegação por teclado funcional
- [ ] Alvos de toque ≥ 44×44px com espaçamento adequado
- [ ] Sem scroll horizontal indesejado, responsivo mobile-first
- [ ] Ícones em SVG, nunca emoji como elemento funcional
- [ ] Animações com `prefers-reduced-motion` respeitado
- [ ] Formulários com label visível e erro perto do campo, não só no topo
- [ ] Navegação com comportamento de voltar previsível
- [ ] Gráficos com legenda/tooltip, cor nunca como único canal de significado

---

## Se não tiver certeza

Não inventar dado técnico específico (hex exato validado, nome de fonte, benchmark de performance). Buscar via WebSearch quando a resposta não for uma boa prática genérica, e ser explícito quando algo é uma recomendação geral (ex: "não validei essa paleta contra a marca, é um ponto de partida") em vez de apresentar como dado conferido.

## Regras

- Acessibilidade (categoria 1) nunca é opcional — nunca remover foco visível ou usar botão só-ícone sem label, mesmo sob pressão de prazo ou pedido explícito de "deixar mais limpo".
- Se `identidade/design-guide.md` existir e estiver preenchido, ele manda nas cores/tipografia — não propor sistema por cima dele.
- Nunca usar emoji como ícone funcional — sempre SVG.
- Layout sempre mobile-first, nunca largura fixa em px como base.
- Animação sempre com propósito e respeitando `prefers-reduced-motion`.
- Detectar a stack pelo projeto antes de recomendar — nunca assumir um default silenciosamente; perguntar se não for claro.
- Essa skill complementa `/front-end` (que cuida da direção estética/identidade) — usar as duas juntas quando o pedido envolver tanto personalidade visual quanto usabilidade.
