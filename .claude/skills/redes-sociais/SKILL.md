---
name: redes-sociais
description: >
  Cria a estratégia de redes sociais completa — quais canais usar, pilares de conteúdo, formato
  e frequência por rede, tom por plataforma, calendário editorial de 30 dias e metas. Serve tanto
  pra sua própria marca quanto pra clientes que você atende — pergunta logo no início pra quem é
  a estratégia. Pode virar o insumo-base que outras skills de execução (gerar post, montar
  carrossel etc.) consultam depois.
  Use quando o usuário pedir "estratégia de redes sociais", "planejar minhas redes", "quais redes
  sociais usar", "plano de conteúdo pras redes", "estratégia pro instagram", ou /redes-sociais.
---

> **Isso é um template.** É a skill `/redes-sociais` original desse projeto, com os dados
> específicos do dono do workspace removidos — serve de exemplo pra quem quiser entender a lógica
> por trás dela e adaptar pra outro negócio/projeto. Pra usar de verdade, copie esse conteúdo pra
> um `SKILL.md` (dentro de `.claude/skills/<nome-da-skill>/`) e ajuste os pontos que dependem do
> seu próprio contexto (marcados abaixo).

# /redes-sociais — Estratégia de redes sociais

Skill que monta o plano de redes sociais do zero: diagnóstico de quais canais fazem sentido, pilares de conteúdo, frequência, tom por rede e calendário editorial pros primeiros 30 dias. É o "mapa" que orienta o que as skills de execução (gerar posts, carrossel etc.) vão produzir depois — essa skill só planeja, não executa nada sozinha.

## Dependências

- **Contexto do negócio:** `_memoria/empresa.md`
- **Tom de voz:** `_memoria/preferencias.md`
- **Estratégia atual:** `_memoria/estrategia.md` (foco/prioridades do momento — inclusive alguma seção específica sobre posicionamento em redes sociais, se você tiver uma)
- **Identidade visual:** `identidade/design-guide.md` (referência, não precisa estar completo)
- **Outputs vão em:** `marketing/redes-sociais/<destino>-<YYYY-MM-DD>/`

Esses três arquivos de `_memoria/` são o padrão que esse projeto usa pra guardar contexto de negócio — se o seu workspace guarda isso de outro jeito, é só trocar as referências abaixo pelos seus próprios arquivos/fontes de contexto.

---

## Workflow

### Passo 0 — Pra quem é essa estratégia?

Perguntar, se não estiver claro pelo pedido:

> "Essa estratégia é pra sua própria marca ou pra um cliente que você tá atendendo?"

- **Própria marca:** ler `_memoria/empresa.md` e `_memoria/estrategia.md` direto — já tem o essencial (posicionamento, tom, fase do negócio). Confirmar só o que faltar.
- **Cliente:** não existe `_memoria/` própria do cliente — coletar tudo no Passo 1 (briefing).

`<destino>` no nome da pasta de output = nome/slug da sua marca ou o slug do nome do cliente.

### Passo 1 — Briefing (validar antes de seguir)

Se faltar alguma informação abaixo, **perguntar antes de avançar** — não presumir:

1. **Objetivo principal:** vender/gerar leads, construir autoridade/reconhecimento, atrair audiência por afinidade, recrutar, suporte/relacionamento com quem já é cliente? (pode ser mais de um, mas pedir pra priorizar 1)
2. **Público-alvo:** quem é, onde tá (região/plataforma), que dor ou desejo motiva o interesse
3. **Redes que já usa hoje** (se usa): perfis existentes, links, há quanto tempo, resultado até agora
4. **Recursos disponíveis:** quem produz o conteúdo (a própria pessoa, equipe, ferramenta com IA), quanto tempo por semana dá pra dedicar
5. **Referências:** perfis/concorrentes que admira ou quer se diferenciar (opcional)

Se for pra própria marca, os pontos 1-2 já podem estar em `_memoria/estrategia.md` e `_memoria/empresa.md` — só confirmar, não re-perguntar.

### Passo 2 — Diagnóstico: quais redes fazem sentido

**Não recomendar todas as redes.** Cruzar objetivo + público + recursos disponíveis (Passo 1) pra decidir.

Gerar tabela:

| Rede | Adequação | Por quê |
|---|---|---|
| Instagram | Alta/Média/Baixa | ... |
| Facebook | ... | ... |
| LinkedIn | ... | ... |
| TikTok | ... | ... |
| WhatsApp (canal/lista de transmissão) | ... | ... |
| Google Meu Negócio | ... | ... |

Usar WebSearch se precisar validar onde o público-alvo realmente está ativo (ex: nicho B2B local tende a LinkedIn + GMB; público jovem local tende a Instagram + TikTok).

**Regra:** recomendar no máximo 2-3 redes pra começar. Justificar por que as outras ficam de fora ou entram depois (fase 2).

### Passo 3 — Pilares de conteúdo

Definir 3-5 pilares (temas recorrentes que sustentam o conteúdo), com % de mix sugerido. Pilares comuns:

- **Educativo/dicas** — ensina algo relacionado ao nicho
- **Bastidores** — processo, "como eu faço", dia a dia
- **Prova social** — cases, depoimentos, resultados
- **Oferta/CTA** — chamada direta pro produto/serviço
- **Pessoal/conexão** — valores, motivação, quem tá por trás (peso maior quando o objetivo é atração por afinidade)

Calibrar os pilares e o peso de cada um pelo objetivo do Passo 1 — não copiar a lista genérica sem ajustar ao caso.

### Passo 4 — Formato, frequência e tom por rede

Pra cada rede escolhida no Passo 2, definir:

- **Formatos:** feed, carrossel, reels/vídeo curto, stories, texto longo
- **Frequência recomendada:** posts por semana (realista pros recursos do Passo 1 — não sugerir 5x/semana pra quem só tem 2h livres)
- **Melhor horário:** heurística por nicho (ou WebSearch se relevante)
- **Tom específico da rede:** ex. LinkedIn mais formal e analítico, Instagram mais próximo/visual — sempre dentro do tom geral de `_memoria/preferencias.md`, adaptado ao contexto de cada rede

### Passo 5 — Calendário editorial (30 dias)

Montar cronograma semana a semana:

```markdown
| Semana | Dia | Rede | Pilar | Tema/ideia | Formato | CTA |
|---|---|---|---|---|---|---|
| 1 | Seg | Instagram | Bastidores | ... | Foto + legenda | ... |
```

4 semanas, distribuindo os pilares do Passo 3 na frequência do Passo 4. Primeira semana mais detalhada (temas concretos); semanas 3-4 podem ter temas mais abertos (pra não travar caso a realidade mude).

### Passo 6 — Metas e métricas

Definir metas realistas por período (30/90 dias), calibradas pela fase do negócio (`_memoria/estrategia.md` — ex: fase "zero clientes" pede metas de alcance/vínculo, não de conversão direta ainda):

- Métrica principal por rede (seguidores, alcance, engajamento, cliques, leads/DMs)
- Meta numérica só se houver base pra estimar — senão, definir como "estabelecer baseline no primeiro mês"

### Passo 7 — Salvar e resumir

Estrutura de pastas:

```
marketing/redes-sociais/<destino>-<YYYY-MM-DD>/
  estrategia.md              ← diagnóstico de redes, pilares, formato/tom/frequência, metas
  calendario-editorial.md    ← tabela dos 30 dias
  README.md                  ← resumo + próximos passos
```

Mostrar resumo pro usuário:

```
✓ Estratégia pronta: marketing/redes-sociais/<destino>-<data>/

Redes recomendadas: <lista, 2-3>
Pilares de conteúdo: <lista>
Frequência: <rede> <Nx/semana>, <rede> <Nx/semana>

Próximos passos:
1. Revisar o calendário editorial e ajustar o que não fizer sentido
2. Usar as skills de execução (posts, carrossel etc.) pra criar o conteúdo de cada item do calendário
3. Depois de 30 dias, revisar métricas reais e recalibrar (rodar /redes-sociais de novo ou só atualizar o calendário)
```

---

## Quando NÃO usar

- Pedido de post avulso, sem estratégia por trás → usar a skill de criação de conteúdo direto
- Já existe estratégia recente (menos de 90 dias) pro mesmo destino → perguntar se quer atualizar a existente em vez de recriar do zero
- Pedido é sobre anúncios pagos → usar uma skill de pesquisa/SEO + a skill de campanha paga

## Regras

- **Nunca recomendar rede sem justificar com objetivo + público + recursos reais.** "Todo mundo usa Instagram" não é justificativa.
- **Máximo 2-3 redes pra começar.** Dispersão é o erro mais comum — avisar explicitamente se o usuário pedir pra cobrir 5+ redes de uma vez.
- **Calibrar frequência pelos recursos reais**, não pelo ideal. Meta inatingível gera abandono em 2 semanas.
- **Se for pra própria marca do usuário:** respeitar o posicionamento e as preferências que a pessoa já deixou definidos em `_memoria/empresa.md` — nada de sugerir formato, ritmo ou exposição (ex: aparecer de rosto, gravar vídeo, etc.) que fuja do que ela já combinou.
- **Se for pra cliente:** nunca inventar dados de audiência ou concorrência — usar WebSearch pra validar, e ser claro quando algo é estimativa.
- Tom de voz sempre conforme `_memoria/preferencias.md`.
- Essa skill só planeja — quem executa (gera as peças) são as skills de conteúdo/carrossel.
