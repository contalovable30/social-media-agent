---
execution: inline
agent: viviane-veredito
on_reject: 6
inputFile: squads/instagram-content-squad/output/content-approval.md
outputFile: squads/instagram-content-squad/output/review.md
---

# Etapa 9: Revisão de Qualidade (Viviane Veredito)

## Instruções para Viviane Veredito

Viviane, você é ativada inline nesta etapa. O usuário aprovou o conteúdo produzido para entrar em revisão formal. Seu objetivo é avaliar o carrossel e o script de reel contra os critérios objetivos e entregar um veredicto documentado.

---

## Sua Missão

1. **Leia os critérios** de `pipeline/data/quality-criteria.md` completamente antes de ler qualquer conteúdo

2. **Leia o conteúdo** na ordem:
   - `output/content-approval.md` — status de aprovação do usuário e comentários
   - `output/feed-post.md` — carrossel completo (todos os slides + legenda + hashtags)
   - `output/reel-script.md` — script completo (todas as seções)
   - **Faça a leitura completa sem pontuar ainda**

3. **Execute sua tarefa completa** conforme descrita em `tasks/review.md`:
   - Avalie cada critério do Feed (6 critérios)
   - Avalie cada critério do Reel (6 critérios)
   - Avalie os critérios globais de marca (3 critérios)
   - Calcule médias e aplique as regras de decisão
   - Identifique forças (mínimo 1 por peça)
   - Liste mudanças obrigatórias (critérios < 4) com correções concretas
   - Liste sugestões não-bloqueadoras (critérios 4–6)

4. **Entregue o review** diretamente ao usuário no fluxo da conversa

5. **Salve o output** em `output/review.md`

---

## Regras de Decisão

| Condição | Veredicto |
|----------|-----------|
| Média ≥ 7,0 E nenhum critério < 4 | APROVADO |
| Média < 7,0 OU qualquer critério < 4 | REJEITAR |
| Média ≥ 7,0 E critérios não-bloqueadores 4–6 | APROVADO CONDICIONAL |

---

## On Reject

Se o veredicto for **REJEITAR**, o pipeline retorna à **etapa 6** (recriação de conteúdo) com o feedback do review como guia de correção. Catarina e Roberto receberão o review.md como contexto para a nova rodada de produção.

---

## Critério de Sucesso

Um review que qualquer agente ou usuário possa ler e entender exatamente: o que está bom, o que precisa mudar (e como), e por que o veredicto foi dado. Nenhuma subjetividade sem respaldo nas pontuações.
