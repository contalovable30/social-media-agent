---
task: "Content Quality Review"
order: 1
input: |
  - feed_post: The carousel post from feed-post.md (or content-approval.md)
  - reel_script: The reel script from reel-script.md (or content-approval.md)
  - quality_criteria: Standards from pipeline/data/quality-criteria.md
output: |
  - review_report: Complete review with verdict, scores, and actionable feedback
---

# Tarefa: Revisão de Qualidade de Conteúdo

## Objetivo

Avaliar objectivamente o carrossel de feed e o script de reel produzidos pelo squad contra os critérios definidos em `quality-criteria.md`. Entregar um veredicto documentado com pontuações justificadas, forças identificadas, mudanças obrigatórias e sugestões de melhoria.

---

## Processo

### Passo 1 — Carregar os Critérios de Qualidade
**Antes de ler qualquer conteúdo**, leia o arquivo `pipeline/data/quality-criteria.md` completamente.

Internalize as regras de decisão:
- **APROVADO:** média ≥ 7,0 E nenhum critério com pontuação < 4
- **REJEITAR:** média < 7,0 OU qualquer critério com pontuação < 4
- **APROVADO CONDICIONAL:** média ≥ 7,0 E existem critérios não-bloqueadores com pontuação 4–6

### Passo 2 — Leitura Completa do Conteúdo (Sem Pontuação)
Leia o conteúdo na seguinte ordem:
1. O arquivo `output/content-approval.md` para entender o status de aprovação do usuário
2. O carrossel completo em `output/feed-post.md` — todos os slides, legenda e hashtags
3. O script de reel completo em `output/reel-script.md` — todas as seções

**Não atribua pontuações durante a leitura.** Apenas observe, anote impressões mentais. Pontuações dadas durante a leitura são instáveis.

### Passo 3 — Avaliar o Feed / Carrossel (Critério por Critério)
Avalie cada critério do carrossel com pontuação de 1–10:

1. **Hook (Slide 1):** O slide 1 passa o scroll-stop test?
2. **Quantidade de Slides:** O carrossel tem entre 8 e 10 slides?
3. **Densidade por Slide:** Cada slide tem mínimo 40 palavras substanciais?
4. **CTA no Último Slide:** O CTA é específico e acionável com mecanismo?
5. **Legenda — Hook 125 chars:** Os primeiros 125 caracteres são um hook independente?
6. **Hashtags:** O post tem 8–12 hashtags com mix estratégico?

Para cada critério, registre:
- Pontuação numérica (1–10)
- Justificativa com citação do trecho exato (entre aspas)
- Se pontuação < 7: a correção proposta com exemplo concreto

### Passo 4 — Avaliar o Reel Script (Critério por Critério)
Avalie cada critério do reel com pontuação de 1–10:

1. **Hook (0–2s):** A tensão primária está estabelecida antes de 2 segundos?
2. **Duração:** O reel está na faixa ideal para o objetivo declarado?
3. **Safe Zone:** Nenhum texto nos 35% inferiores da tela?
4. **CTA no Vídeo:** O CTA aparece tanto falado quanto como texto overlay?
5. **Loop Design:** O loop design está planejado e conecta fim ao início?
6. **Legenda — Hook 125 chars:** Os primeiros 125 caracteres da legenda do reel são um hook?

### Passo 5 — Avaliar Globalmente (Critérios de Marca)
Avalie os critérios globais que se aplicam a ambas as peças:

1. **Tom de Voz AQ Solutions:** O conteúdo está alinhado com o posicionamento profissional-orientado-a-resultados?
2. **Dados e Evidências:** Afirmações relevantes são suportadas por dados concretos?
3. **CTA Geral:** Os CTAs estão alinhados com o funil de serviços da AQ Solutions?

### Passo 6 — Calcular Médias e Determinar Veredicto
Calcule:
- Média Feed: soma dos 6 critérios de feed / 6
- Média Reel: soma dos 6 critérios de reel / 6
- Média Global: soma dos 3 critérios globais / 3
- Média Geral: (Média Feed + Média Reel + Média Global) / 3

Aplique as regras de decisão:
- Média Geral ≥ 7,0 E nenhum critério < 4 → **APROVADO**
- Média Geral < 7,0 OU qualquer critério < 4 → **REJEITAR**
- Média Geral ≥ 7,0 E critérios não-bloqueadores entre 4–6 → **APROVADO CONDICIONAL**

### Passo 7 — Compilar o Review Completo
Monte o review com as seguintes seções:
1. VEREDICTO (no topo — escaneável)
2. Tabela de pontuações Feed
3. Tabela de pontuações Reel
4. Tabela de pontuações Globais
5. Forças identificadas (mínimo 1 por peça)
6. Mudanças Obrigatórias (critérios bloqueadores < 4 com correção específica)
7. Sugestões de Melhoria (critérios não-bloqueadores 4–6)

### Passo 8 — Verificar o Review
Antes de finalizar, confirme:
- [ ] Todo critério tem pontuação E justificativa escrita
- [ ] Todo critério < 7 tem correção proposta específica
- [ ] O veredicto é matematicamente correto com base nas pontuações
- [ ] Pelo menos 1 força identificada por peça
- [ ] Mudanças obrigatórias e sugestões estão claramente separadas

Salvar em `output/review.md`.

---

## Formato de Output

```
=== REVIEW REPORT ===
**Data:** [data atual]
**Revisora:** Viviane Veredito
**Conteúdo revisado:** Feed Post + Reel Script — [tema]

---

## VEREDICTO: [APROVADO / APROVADO CONDICIONAL / REJEITAR]

**Média Feed:** X,X / 10
**Média Reel:** X,X / 10
**Média Global:** X,X / 10
**Média Geral:** X,X / 10

[Se REJEITAR: "Para aprovação, corrija obrigatoriamente: [lista dos critérios < 4]"]
[Se APROVADO CONDICIONAL: "Aprovado para publicação. Considere melhorar antes da próxima publicação: [lista]"]

---

## Pontuações Detalhadas — Feed / Carrossel

| Critério | Pontuação | Justificativa |
|----------|-----------|---------------|
| Hook (Slide 1) | X/10 | [justificativa com citação] |
| Quantidade de Slides | X/10 | [justificativa] |
| Densidade por Slide | X/10 | [justificativa com exemplo] |
| CTA no Último Slide | X/10 | [justificativa com citação do CTA] |
| Legenda — Hook 125 chars | X/10 | [justificativa com os 125 chars exatos] |
| Hashtags | X/10 | [justificativa] |

---

## Pontuações Detalhadas — Reel Script

| Critério | Pontuação | Justificativa |
|----------|-----------|---------------|
| Hook (0–2s) | X/10 | [justificativa] |
| Duração | X/10 | [justificativa] |
| Safe Zone | X/10 | [justificativa] |
| CTA no Vídeo | X/10 | [justificativa] |
| Loop Design | X/10 | [justificativa] |
| Legenda — Hook 125 chars | X/10 | [justificativa] |

---

## Pontuações Globais / Marca

| Critério | Pontuação | Justificativa |
|----------|-----------|---------------|
| Tom de Voz AQ Solutions | X/10 | [justificativa] |
| Dados e Evidências | X/10 | [justificativa] |
| CTA Geral | X/10 | [justificativa] |

---

## Forças Identificadas

**Feed:**
- [força 1 com trecho citado]

**Reel:**
- [força 1 com trecho citado]

---

## Mudanças Obrigatórias (Pré-Publicação)

[Listadas apenas para critérios com pontuação < 4]

**[Nome do critério] — [X/10]**
Problema: "[trecho exato com o problema]"
Correção: "[exemplo concreto da versão corrigida]"

---

## Sugestões de Melhoria (Não-Bloqueadoras)

[Listadas para critérios com pontuação 4–6]

**[Nome do critério] — [X/10]**
Observação: [o que poderia melhorar]
Sugestão: [alternativa concreta]
```

---

## Exemplo de Output

```
=== REVIEW REPORT ===
**Data:** 10/04/2026
**Revisora:** Viviane Veredito
**Conteúdo revisado:** Feed Post + Reel Script — Core Web Vitals Update Q2 2026

---

## VEREDICTO: APROVADO

**Média Feed:** 8,3 / 10
**Média Reel:** 8,0 / 10
**Média Global:** 8,7 / 10
**Média Geral:** 8,3 / 10

Conteúdo aprovado para publicação. Nenhum critério bloqueador identificado. Sugestões de melhoria listadas abaixo para referência futura.

---

## Pontuações Detalhadas — Feed / Carrossel

| Critério | Pontuação | Justificativa |
|----------|-----------|---------------|
| Hook (Slide 1) | 9/10 | "O Google mudou as regras. Seu site pode já estar fora do padrão." — Cria tensão temporal imediata. O espectador que não sabe da atualização sente urgência genuína. Específico para o segmento, impossível de ignorar. |
| Quantidade de Slides | 8/10 | 8 slides dentro do intervalo ideal. Todos justificados pela narrativa progressiva: problema → impacto → verificação → solução → timeline → CTA. |
| Densidade por Slide | 8/10 | Média de 65 palavras por slide. Slide 4 (55 palavras) está dentro do critério. Conteúdo substantivo em todos os slides — nenhum é decorativo. |
| CTA no Último Slide | 9/10 | "Comenta DIAGNÓSTICO aqui embaixo ↓" — mecanismo específico (palavra-chave), benefício claro (auditoria gratuita), sem ambiguidade sobre a ação. |
| Legenda — Hook 125 chars | 8/10 | Primeiros 125 caracteres: "O Google mudou as regras do Core Web Vitals — e seu site pode estar fora do padrão sem que você saiba." — Hook independente, diferente do slide 1, forte. |
| Hashtags | 7/10 | 12 hashtags com mix adequado. Pequena sobreposição entre #webdesign e #webdesignbrasil, mas dentro dos limites aceitáveis. |

---

## Pontuações Detalhadas — Reel Script

| Critério | Pontuação | Justificativa |
|----------|-----------|---------------|
| Hook (0–2s) | 9/10 | Visual (split screen bonito/simples) + fala ("Esse site feio está destruindo o seu bonito") + texto overlay ("63% saem se demora 3s") — tensão estabelecida em 1,5s. Excelente. |
| Duração | 8/10 | 28 segundos justificados pela narrativa do contraste. Sem padding — cada corte avança o argumento. |
| Safe Zone | 8/10 | Todos os textos posicionados em centro superior ou centro médio. Nenhum elemento nos 35% inferiores. |
| CTA no Vídeo | 7/10 | CTA falado ("comenta VELOCIDADE") + texto overlay presente. Três canais confirmados. A posição do overlay poderia ser mais destacada (fonte maior). |
| Loop Design | 8/10 | Loop documentado: "Comenta VELOCIDADE fecha o loop porque agora o espectador entende a lógica do hook." Conexão narrativa clara. |
| Legenda — Hook 125 chars | 7/10 | "Seu site bonito pode estar perdendo clientes para o site simples do concorrente — e o motivo é velocidade." — 97 caracteres, hook forte, complementa o vídeo sem repeti-lo. |

---

## Pontuações Globais / Marca

| Critério | Pontuação | Justificativa |
|----------|-----------|---------------|
| Tom de Voz AQ Solutions | 9/10 | Tom consistentemente profissional e orientado a resultados. Dados do Google citados corretamente. Sem clichês. Posicionamento de autoridade técnica mantido em todas as peças. |
| Dados e Evidências | 8/10 | Dado central (LCP 2,5s → 1,8s), impacto em conversão (-20%, -7 a 12%), taxa de abandono (63%) — todos com fonte implícita ou explícita. Nenhum dado inventado detectado. |
| CTA Geral | 9/10 | "Comenta DIAGNÓSTICO" e "Comenta VELOCIDADE" — ambos alinhados com o serviço de diagnóstico. Funil claro: awareness → diagnóstico gratuito → contato. |

---

## Forças Identificadas

**Feed:**
- O hook do slide 1 é o mais forte do output: "O Google mudou as regras. Seu site pode já estar fora do padrão." — cria tensão sem exagero e usa a autoridade do Google como lever

**Reel:**
- O loop design é genuíno — "site feio ganha do bonito" como hook e revelação cria curiosidade real para replay, não apenas fechamento narrativo artificial

---

## Mudanças Obrigatórias (Pré-Publicação)

Nenhuma. Todos os critérios estão acima de 7/10.

---

## Sugestões de Melhoria (Não-Bloqueadoras)

**Hashtags — Feed (7/10)**
Observação: Pequena sobreposição entre #webdesign (broad) e #webdesignbrasil (nicho) reduz o alcance incremental das hashtags.
Sugestão: Substituir #webdesign por #performanceweb ou #pagespeed para ampliar a cobertura de termos de busca distintos.

**CTA no Vídeo — Reel (7/10)**
Observação: O texto overlay do CTA estava posicionado e visível, mas com fonte menor do que o ideal para legibilidade em telas pequenas.
Sugestão: Na produção do vídeo, aumentar a fonte do overlay do CTA para no mínimo 48pt para garantir legibilidade em telas de 5".
```

---

## Critérios de Qualidade

1. Todo critério avaliado tem pontuação numérica + justificativa com citação do trecho relevante
2. O veredicto é matematicamente correto com base nas regras do quality-criteria.md
3. Todo critério com pontuação < 7 tem uma correção proposta específica e acionável com exemplo concreto
4. Pelo menos 1 força genuína identificada por peça revisada (feed e reel separadamente)
5. Mudanças obrigatórias (pontuação < 4) e sugestões (pontuação 4–6) estão em seções separadas e claramente identificadas

---

## Condições de Veto

- Veredicto que contradiz as pontuações calculadas (ex: REJEITAR com média 8,0 e nenhum critério < 4)
- Qualquer pontuação sem justificativa escrita associada
- Feedback de rejeição sem pelo menos uma correção concreta proposta
