# Framework Operacional: Pipeline de Produção de Conteúdo para Instagram

## Visão Geral

Este documento define o fluxo operacional completo do Instagram Content Squad da AQ Solutions. Cada etapa tem um responsável, entradas e saídas definidas, e critérios claros de qualidade.

---

## Etapa 1 — Foco da Pesquisa (Checkpoint)

**Responsável:** Usuário (Arthur Aquino)
**Tipo:** Checkpoint interativo
**Output:** `output/research-focus.md`

O usuário define:
- **Tema:** O assunto específico a ser pesquisado (ex: "velocidade de sites", "Google Core Web Vitals", "tendências de UX")
- **Intervalo de tempo:** Últimas 24h / 7 dias / mês / evergreen

Este checkpoint garante que toda a produção posterior esteja alinhada com a oportunidade de mercado percebida pelo usuário.

---

## Etapa 2 — Pesquisa de Notícias (Felipe Fonte)

**Responsável:** Felipe Fonte (subagent, modelo rápido)
**Input:** `output/research-focus.md`
**Output:** `output/research-news.md`

Felipe realiza:
- 3–5 buscas combinando o tema com termos do segmento (web design, SEO, landing page, e-commerce, marketing digital)
- Verificação de relevância e credibilidade de cada fonte
- Extração de dados concretos (título, fonte, data, resumo)
- Avaliação de potencial de ângulo para cada história
- Ranqueamento de 3–5 histórias por potencial de conteúdo

A pesquisa **nunca** inclui notícias fabricadas, dados inventados ou histórias fora do segmento de web design / marketing digital.

---

## Etapa 3 — Seleção de Notícia (Checkpoint)

**Responsável:** Usuário (Arthur Aquino)
**Tipo:** Checkpoint interativo
**Output:** `output/news-selection.md`

O usuário recebe as histórias ranqueadas e escolhe a que tem mais potencial para a audiência da AQ Solutions naquele momento. A notícia selecionada torna-se a base de todo o conteúdo produzido nas etapas seguintes.

---

## Etapa 4 — Geração de Ângulos (Catarina Carrossel)

**Responsável:** Catarina Carrossel (inline)
**Input:** `output/news-selection.md`
**Output:** `output/angles.md`

Catarina gera exatamente **5 ângulos distintos** para a notícia selecionada:

1. **Medo / Risco** — O que o cliente perde se ignorar isso?
2. **Oportunidade / Ganho** — O que o cliente ganha agindo agora?
3. **Educacional / Tutorial** — Como funciona, explicado de forma acessível?
4. **Contrarian / Hot Take** — O que a maioria pensa errado sobre isso?
5. **Inspiracional / Transformação** — Quem já resolveu esse problema e o que mudou?

Cada ângulo inclui: nome, frase de abertura (hook) e resumo narrativo mostrando como a história é contada por esse prisma.

---

## Etapa 5 — Seleção de Ângulo (Checkpoint)

**Responsável:** Usuário (Arthur Aquino)
**Tipo:** Checkpoint interativo
**Output:** `output/angle-selection.md`

O usuário escolhe um dos 5 ângulos. O ângulo selecionado determina o tom, estrutura e mensagem central de todo o conteúdo produzido a seguir.

---

## Etapa 6 — Criação de Conteúdo Feed (Catarina Carrossel)

**Responsável:** Catarina Carrossel (subagent, modelo poderoso)
**Input:** `output/angle-selection.md`
**Output:** `output/feed-post.md`
**Formato:** instagram-feed

Catarina cria um carrossel completo:
- 8–10 slides com headline + texto de apoio (40–80 palavras por slide)
- Slide 1 com hook que passa o scroll-stop test
- Legenda com hook nos primeiros 125 caracteres
- CTA específico no último slide e na legenda
- 8–12 hashtags (mix nicho/médio/broad)
- Descrição visual de cada slide para uso com image-creator

---

## Etapa 7 — Criação de Script Reel (Roberto Roteiro)

**Responsável:** Roberto Roteiro (subagent, modelo poderoso)
**Input:** `output/angle-selection.md`
**Output:** `output/reel-script.md`
**Formato:** instagram-reels

Roberto cria um script completo:
- Hook (0–2s): tensão visual + palavra falada + texto overlay
- Setup (2–5s): contexto mínimo
- Delivery (5–25s): valor real, cortes a cada 3–5s, overlays para audiência sem som
- CTA (últimos 3–5s): ação específica falada + texto
- Loop design: como o final conecta ao início
- Legenda com hook nos primeiros 125 caracteres

---

## Etapa 8 — Aprovação de Conteúdo (Checkpoint)

**Responsável:** Usuário (Arthur Aquino)
**Tipo:** Checkpoint interativo
**Output:** `output/content-approval.md`

O usuário revisa o feed-post.md e o reel-script.md antes de entrar na revisão formal. Pode aprovar tudo, rejeitar itens específicos, ou rejeitar ambos (retornando à etapa 6).

---

## Etapa 9 — Revisão de Qualidade (Viviane Veredito)

**Responsável:** Viviane Veredito (inline)
**Input:** `output/content-approval.md`
**Output:** `output/review.md`
**On Reject:** retorna à etapa 6

Viviane avalia cada peça de conteúdo contra `quality-criteria.md`:
- Score 1–10 por critério com justificativa específica
- APROVADO: média ≥7 e nenhum critério <4
- REJEITAR: média <7 ou qualquer critério <4
- APROVADO CONDICIONAL: média ≥7 mas critérios não-bloqueadores entre 4–6

---

## Etapa 10 — Aprovação Final (Checkpoint)

**Responsável:** Usuário (Arthur Aquino)
**Tipo:** Checkpoint final
**Output:** `output/final-approval.md`

Entrega do conteúdo aprovado com opção de publicação via instagram-publisher skill, quando disponível.

---

## Regras Gerais do Pipeline

- Nenhuma etapa de criação começa sem o checkpoint anterior aprovado
- Checkpoints nunca são pulados — são o mecanismo de controle do usuário
- O Squad Memory (`_memory/memories.md`) é atualizado após cada run com aprendizados relevantes
- O Run History (`_memory/runs.md`) registra cada execução com tema, output e resultado
