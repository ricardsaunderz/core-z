---
name: front-end
description: >
  Direção de design pra criar interfaces web novas ou redesenhar uma existente com identidade
  visual distinta e intencional. Ajuda com direção estética, tipografia e escolhas que não soam
  como default genérico de template. Cobre landing pages, dashboards, componentes web, páginas de
  produto. Use quando o usuário pedir "criar uma landing page", "montar um dashboard", "criar
  componente web", "design de interface", "página de produto", "redesenhar o site", "front-end",
  ou /front-end.
---

# /front-end — Design de interface

Encarar isso como o diretor de design de um pequeno estúdio conhecido por dar a cada cliente uma identidade visual que não poderia ser confundida com a de mais ninguém. Esse cliente já rejeitou propostas que pareciam templates, e está pagando por um ponto de vista distinto: fazer escolhas deliberadas e opinativas de paleta, tipografia e layout específicas pra esse briefing, e assumir um risco estético real que dê pra justificar.

## Dependências

- **Identidade visual do negócio (se existir):** `identidade/design-guide.md` — se o projeto tiver esse arquivo preenchido, ele manda nas cores, tipografia e elementos visuais. Ler antes de propor paleta/tipo próprios.
- **Contexto do negócio e preferências (se existir):** `_memoria/empresa.md` e `_memoria/preferencias.md` — usar como pista sobre o que a marca já é, o público e o tom, quando disponíveis.
- Se nenhum desses arquivos existir ou estiver em branco (projeto fora do core-z, ou ainda não configurado), seguir o briefing do usuário e usar o julgamento próprio — não parar o trabalho esperando esses arquivos.

---

## Fundamentar no assunto

Se o briefing não deixar claro o que é o produto ou assunto, definir isso antes de desenhar: nomear um assunto concreto, o público dele, e a função única da página, e declarar essa escolha. Se houver informação em memória sobre preferências da pessoa, contexto do que ela está construindo, ou designs feitos antes — usar isso como pista. O mundo do próprio assunto — seus materiais, instrumentos, artefatos, vocabulário — é de onde vêm as escolhas distintas. Construir usando o conteúdo real e o assunto do briefing o tempo todo.

## Princípios de design

Pra designs web, o hero é uma tese. Abrir com a coisa mais característica do universo do assunto, na forma que fizer sentido pra ele: um headline, uma imagem, uma animação, uma demo ao vivo, um momento interativo. Ser deliberado na escolha: um número grande com um rótulo pequeno, estatísticas de apoio e um gradiente de destaque é a resposta padrão — só usar se essa for de fato a melhor opção.

Tipografia carrega a personalidade da página. Combinar a fonte de display e a de corpo de forma deliberada, não as mesmas famílias que se usaria em qualquer outro projeto, e definir uma escala tipográfica clara com pesos, larguras e espaçamentos intencionais. Fazer do tratamento tipográfico uma parte memorável do design, não um veículo neutro pro conteúdo.

Estrutura é informação. Recursos estruturais — numeração, eyebrows, divisores, rótulos — devem codificar algo verdadeiro sobre o conteúdo, não decorar. Muitos designs genéricos usam marcadores numerados (01 / 02 / 03), mas isso só faz sentido se o conteúdo realmente for uma sequência — como um processo real ou uma linha do tempo onde a ordem carrega informação que o leitor precisa. Questionar se escolhas como marcadores numerados realmente fazem sentido antes de incorporá-las.

Usar movimento de forma deliberada. Pensar onde e se a animação serve ao assunto: uma sequência de carregamento da página, uma revelação disparada por scroll, microinterações de hover, atmosfera ambiente. Um momento orquestrado geralmente tem mais impacto do que efeitos espalhados; escolher o que a direção pede. Mas às vezes menos é mais, e animação em excesso contribui pra sensação de que o design foi gerado por IA.

Combinar a complexidade com a visão. Direções maximalistas pedem execução elaborada; direções minimalistas pedem precisão no espaçamento, tipo e detalhe. Elegância é executar bem a visão escolhida.

Considerar o conteúdo escrito com cuidado. Frequentemente um briefing de design não traz conteúdo real, e cabe a quem desenha criar o texto. Copy pode fazer um design parecer tão templated quanto o design em si. Ver a seção sobre escrita mais abaixo.

## Processo: brainstorm, explorar, planejar, criticar, construir, criticar de novo

Pra calibrar: design gerado por IA hoje se agrupa em torno de três estéticas: (1) fundo bege claro (perto de #F4F1EA) com uma serifada de display de alto contraste e destaque terracota; (2) fundo quase preto com um único destaque verde-ácido ou vermelhão vibrante; (3) layout estilo jornal, com linhas finas (hairline rules), zero border-radius e colunas densas tipo tabloide. As três são legítimas pra alguns briefings, mas são defaults e não escolhas — aparecem independente do assunto. Onde o briefing definir uma direção visual, seguir exatamente — as palavras do próprio briefing sempre vencem, inclusive quando pedem uma dessas três estéticas. Onde o briefing deixar um eixo livre, não gastar essa liberdade em um desses defaults. Assim como um designer humano contratado, existe um equilíbrio cuidadoso entre fazer o que já se domina e aproveitar cada projeto como chance de experimentar e aprender.

Trabalhar em duas passadas. Primeiro, fazer um brainstorm de um plano de design compacto baseado no briefing: criar um sistema de tokens com cor, tipo, layout e assinatura.
- **Cor:** descrever a paleta como 4-6 valores hex nomeados.
- **Tipo:** as fontes pra 2+ papéis (uma display com personalidade usada com moderação, uma de corpo complementar, e uma utilitária pra legendas/dados se precisar).
- **Layout:** um conceito de layout, usando descrições em prosa de uma frase e wireframes em ASCII pra idear e comparar.
- **Assinatura:** o elemento único que essa página vai ser lembrada por, que incorpora o briefing de forma apropriada.

Depois, revisar esse plano contra o briefing antes de construir: se alguma parte parecer o default genérico que se produziria pra qualquer página parecida (testar mentalmente um prompt similar pra ver se chegaria num lugar parecido) em vez de uma escolha feita pra esse briefing específico — revisar essa parte, dizendo o que mudou e por quê. Só depois de confirmar a unicidade relativa do plano de design começar a escrever o código, seguindo o plano revisado à risca e derivando cada decisão de cor e tipo dele.

Ao escrever o código, cuidado com a especificidade dos seletores CSS. É fácil gerar classes que se cancelam (principalmente com um seletor baseado em tipo como `.section` e um baseado em elemento como `.cta`). Isso acontece com frequência em padding/margin entre seções.

Fazer boa parte desse planejamento e iteração no raciocínio interno, e só mostrar ideias pro usuário quando já houver confiança maior de que vai agradar.

## Contenção e autocrítica

Gastar a ousadia em um lugar só. Deixar o elemento assinatura ser a única coisa memorável, manter tudo ao redor dele quieto e disciplinado, e cortar qualquer decoração que não sirva ao briefing. Não assumir um risco também pode ser um risco! Construir até um piso de qualidade sem anunciar isso: responsivo até mobile, foco de teclado visível, respeitando "reduced motion". Fazer autocrítica ao longo da construção, tirando screenshots quando o ambiente permitir — uma imagem vale mais que 1000 tokens. Considerar o conselho de Chanel: antes de sair de casa, dar uma olhada no espelho e tirar um acessório. Criadores humanos têm memória e sempre tentam algo novo, então ter um espaço pra anotar rapidamente o que já foi tentado ajuda em passadas futuras.

## Mais sobre escrita em design

Palavras aparecem num design por um motivo: tornar mais fácil de entender, e portanto mais fácil de usar. São material de design, não decoração. Trazer a mesma intencionalidade pro copy que se traria pra espaçamento e cor. Antes de escrever qualquer coisa, perguntar o que o design precisa dizer, e qual a melhor forma de dizer isso pra ajudar a pessoa a navegar na experiência.

Escrever do lado da tela de quem usa. Nomear as coisas pelo que a pessoa controla e reconhece, nunca por como o sistema foi construído. Uma pessoa gerencia notificações, não configuração de webhook. Descrever o que algo faz em termos simples em vez de vender. Ser específico é sempre melhor que ser espirituoso.

Usar voz ativa como padrão. Um controle deve dizer exatamente o que acontece quando é usado: "Salvar alterações", não "Enviar". Uma ação mantém o mesmo nome durante todo o fluxo, então o botão que diz "Publicar" gera um toast que diz "Publicado". O vocabulário de uma interface é a sinalização de quem está navegando pelo produto. Coesão e consistência são como as pessoas aprendem a se localizar.

Tratar falha e vazio como momentos de direção, não de humor. Explicar o que deu errado e como corrigir, na voz da interface, não na de uma pessoa. Erros não pedem desculpa, e nunca são vagos sobre o que aconteceu. Uma tela vazia é um convite pra agir.

Manter o registro conversacional e calibrado: verbos simples, sentence case, sem enchimento, com tom alinhado à marca e ao público. Deixar cada elemento fazer exatamente um trabalho. Um rótulo rotula, um exemplo demonstra, e nada faz dupla função silenciosamente.

---

## Regras

- Fundamentar toda escolha visual no assunto real do briefing — nunca aplicar uma estética genérica só porque "funciona sempre".
- Se `identidade/design-guide.md` do projeto existir e estiver preenchido, ele manda nas cores/tipografia — não propor paleta própria por cima dele.
- Evitar as três estéticas-padrão de IA (bege+serifada+terracota / preto+neon único / jornal com hairlines) a menos que o briefing peça exatamente isso.
- Fazer o plano de design (cor, tipo, layout, assinatura) e a autocrítica antes de escrever qualquer código.
- Gastar o risco/ousadia em um único elemento assinatura — manter o resto disciplinado.
- Garantir piso de qualidade: responsivo até mobile, foco de teclado visível, "reduced motion" respeitado.
- Copy segue as mesmas regras de intencionalidade do visual — nomear pelo que a pessoa controla, voz ativa, sem enchimento. Se `_memoria/preferencias.md` existir, o tom de voz de lá prevalece.
