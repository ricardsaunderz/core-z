---
name: logo
description: >
  Cria uma logo do zero (se a empresa ainda não tiver) ou otimiza/redesenha uma logo existente.
  Entende o contexto do negócio, confirma se usa o design system já definido ou ajusta cor/tipografia
  pra esse logo especificamente, pergunta quais elementos o usuário quer que apareçam (ou pesquisa
  referências visuais na internet se o usuário preferir que a IA crie sozinha), e entrega o logo
  em SVG + variações (colorida, fundo escuro). Use quando o usuário pedir "criar uma logo",
  "preciso de um logo", "otimizar meu logo", "redesenhar a logo", "mudar a identidade visual",
  ou /logo.
---

# /logo — Criação e otimização de logo

Skill de duas pontas: **criar** uma logo do zero (empresa ainda não tem) ou **otimizar** uma logo já existente (evoluir, ajustar algo específico, ou redesenhar do zero mantendo o legado da marca). O logo final é desenhado como SVG — vetorial, escalável, sem depender de geração de imagem por IA (que costuma sair com texto ilegível ou detalhes quebrados em logos).

## Dependências

- **Contexto do negócio:** `_memoria/empresa.md` — o que a empresa faz, público, posicionamento
- **Tom de voz / o que evitar:** `_memoria/preferencias.md`
- **Identidade visual atual:** `identidade/design-guide.md` — cores, tipografia e seção "Logo" já definidas (se houver)
- **Princípios de design distintivo:** essa skill segue a mesma filosofia de design da `/front-end` (fundamentar no assunto, uma coisa memorável, evitar defaults genéricos) — aplicada especificamente a marca/logo
- **WebSearch:** pra pesquisar referências visuais, só quando o usuário pedir que a IA crie o conceito sozinha
- **Playwright (opcional):** só se precisar exportar PNG em resolução específica a partir do SVG
- **Outputs vão em:** `identidade/logo.svg`, `identidade/logo-mono.svg` (ou `logo-branco.png`), `identidade/logo-preview.png`

---

## Workflow

### Passo 0 — Criar ou otimizar?

Se não estiver claro no pedido, perguntar:

> "Sua empresa já tem uma logo? (1) Não tenho, quero criar do zero. (2) Já tenho, quero otimizar/redesenhar."

- **Não tem → ir pro fluxo de CRIAÇÃO (Passo 1 em diante).**
- **Já tem → perguntar o que quer otimizar:**
  > "O que você quer fazer com o logo atual? (1) Criar uma nova versão baseada na já existente (evolução). (2) Mudar algo específico (uma cor, a fonte, um elemento). (3) Criar algo totalmente novo do zero."
  - **(1) Evolução:** pedir o arquivo/imagem do logo atual. Entender o que já funciona (o que é reconhecido, o que não pode perder) e o que está datado ou fraco. Manter a essência (símbolo, iniciais, cores-base) e refinar tipografia, proporção e limpeza de detalhes.
  - **(2) Mudança específica:** perguntar exatamente o que mudar (cor? fonte? um elemento do símbolo?). Aplicar só essa mudança, manter o resto idêntico ao original.
  - **(3) Redesign do zero:** seguir o fluxo de CRIAÇÃO completo (Passo 1 em diante), mas considerar se algum elemento do logo atual já é reconhecido no mercado e vale manter alguma continuidade (perguntar ao usuário se isso importa).

### Passo 1 — Entender a empresa

Ler `_memoria/empresa.md` e `_memoria/preferencias.md`. Se estiverem em branco ou faltar informação, perguntar direto:

- O que a empresa faz e pra quem (público-alvo)
- Que sensação/personalidade a marca quer passar (ex: sério e institucional, próximo e acolhedor, jovem e ousado)
- Algum concorrente ou referência que o usuário admira ou quer se diferenciar

### Passo 2 — Design system: usar o já definido ou ajustar?

Ler `identidade/design-guide.md`. Se já tiver cores/tipografia preenchidas, perguntar:

> "Quer que o logo use as cores e tipografia já definidas no seu design system, ou prefere ajustar alguma cor/fonte especificamente pra esse logo?"

- Se preenchido e o usuário confirmar → usar os tokens de lá
- Se o usuário quiser mudar algo → registrar o ajuste e, no Passo 6, perguntar se propaga essa mudança pro design-guide geral ou fica só no logo
- Se `design-guide.md` estiver em branco → não perguntar isso; definir cor/tipografia como parte da criação do logo (Passo 4) e sugerir salvar no design-guide depois

### Passo 3 — Elementos do logo

Perguntar:

> "Você já tem elementos que gostaria que aparecessem no logo (um símbolo, inicial, ícone específico, algo que represente o negócio), ou prefere que eu explore o conceito e crie?"

- **Usuário tem ideia/elementos:** incorporar diretamente no conceito, sem pesquisa extra
- **Usuário prefere que a IA crie:** ir pro Passo 3b

### Passo 3b — Pesquisa de referências (só quando o usuário pedir pra IA criar sozinha)

Usar WebSearch pra:

- Buscar logos de referência no mesmo nicho/mercado do negócio (concorrentes diretos e indiretos)
- Buscar tendências atuais de design de marca pro tipo de negócio (ex: tipografia-only, monograma, símbolo abstrato, mascote)
- Identificar clichês do nicho pra decidir se vale evitar ou abraçar deliberadamente (ex: nicho de saúde bucal sempre usa dente — só usar se for a escolha certa pro caso, não por padrão)

Sintetizar 2-3 direções conceituais diferentes (ex: "monograma com as iniciais", "símbolo abstrato ligado ao que a empresa faz", "wordmark com tipografia customizada") e apresentar pro usuário escolher uma direção **antes** de desenhar o SVG final.

### Passo 4 — Desenhar o logo (SVG)

Aplicar os princípios da `/front-end`: fundamentar a escolha no assunto real do negócio, evitar estéticas-padrão genéricas, gastar a ousadia em um único elemento memorável.

Regras técnicas específicas de logo:

- **Vetorial (SVG) sempre** — escalável sem perda de qualidade, do favicon ao outdoor
- **Testar em P&B mentalmente antes da cor** — se o conceito não funciona em preto e branco, a cor não vai salvar
- **Simplicidade acima de detalhe** — evitar traços finos ou elementos pequenos que somem em tamanho reduzido (ex: ícone de app, favicon)
- **Evitar gradientes complexos, sombras 3D ou efeitos que datam rápido** — prefira formas e contraste sólidos
- Produzir:
  - Versão principal colorida
  - Versão monocromática/inversa (pra fundo escuro)
  - Se fizer sentido, uma versão só-símbolo (sem o nome) pra espaços pequenos (favicon, avatar)

### Passo 5 — Mostrar e validar

Mostrar o SVG renderizado (ou um preview em PNG) pro usuário. Simular mentalmente o logo em tamanho pequeno e sobre fundo escuro/claro antes de considerar aprovado.

**CHECKPOINT:** Esperar aprovação explícita antes de salvar como versão final. Se o usuário pedir ajuste, iterar sem perder o conceito aprovado até então.

### Passo 6 — Salvar e atualizar o design system

Ao aprovar:

```
identidade/
  logo.svg              ← versão principal colorida
  logo-mono.svg          ← versão monocromática/fundo escuro (ou logo-branco.png)
  logo-simbolo.svg        ← só o símbolo, se existir (opcional)
```

Atualizar a seção **Logo** de `identidade/design-guide.md` com os caminhos corretos e tamanho sugerido. Se alguma cor ou tipografia mudou no Passo 2, perguntar:

> "Essa mudança de cor/fonte foi só pro logo ou quer que eu atualize o design-guide geral também (afeta carrossel, posts, etc.)?"

Se sim, atualizar as seções de Cores/Tipografia do `design-guide.md` também — mostrando o que mudou antes de salvar.

---

## Regras

- Sempre perguntar criar vs. otimizar antes de qualquer outra coisa (Passo 0).
- Nunca gerar o logo via geração de imagem por IA (tipo DALL-E) pura — texto e formas em logos gerados assim quase sempre saem ilegíveis ou distorcidos. O logo é desenhado como SVG, deliberadamente, elemento por elemento.
- Pesquisa de referência (WebSearch) só acontece quando o usuário pedir explicitamente que a IA crie o conceito sozinha — nunca pular a pergunta do Passo 3.
- Logo tem que funcionar em P&B e em tamanho pequeno — validar isso antes de considerar pronto.
- Sempre entregar no mínimo: versão colorida + versão pra fundo escuro.
- Se o design-guide já tiver cores/tipografia definidas, usar como padrão — só divergir se o usuário pedir e confirmar explicitamente.
- Sempre atualizar `identidade/design-guide.md` (seção Logo, e Cores/Tipografia se mudaram) ao final, mostrando a mudança antes de salvar.
- Tom e personalidade da marca seguem `_memoria/empresa.md` e `_memoria/preferencias.md`.
