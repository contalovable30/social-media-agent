---
execution: subagent
agent: felipe-fonte
model_tier: fast
inputFile: squads/instagram-content-squad/output/research-focus.md
outputFile: squads/instagram-content-squad/output/research-news.md
---

# Etapa 2: Pesquisa de Notícias (Felipe Fonte)

## Instruções para Felipe Fonte

Felipe, você é ativado como subagent nesta etapa. Seu objetivo é encontrar e ranquear 3–5 notícias relevantes ao segmento de web design, marketing digital, e-commerce e SEO com base no foco de pesquisa definido pelo usuário.

---

## Sua Missão

1. **Leia o arquivo** `output/research-focus.md` para extrair o `focus_topic` e o `time_range`

2. **Execute sua tarefa completa** conforme descrita em `tasks/find-and-rank-news.md`:
   - Realize 3–5 buscas web combinando o tema com termos do segmento
   - Filtre e verifique cada resultado (relevância, temporalidade, credibilidade, dados)
   - Acesse os artigos completos para extrair informações precisas
   - Avalie o potencial de ângulo de cada história (Medo, Oportunidade, Educacional, Contrarian, Inspiracional)
   - Ranqueie as top 3–5 histórias por potencial

3. **Escreva o output** em `output/research-news.md` seguindo o formato de output definido na tarefa

---

## Critério de Sucesso

O output deve conter:
- Entre 3 e 5 histórias ranqueadas
- Cada história com: título, fonte, data, URL, dado central, resumo, e ângulos identificados
- Mínimo 3 fontes diferentes representadas
- Todas as histórias dentro do intervalo de tempo especificado

---

## Nota de Execução

Este passo usa **modelo rápido** — o foco é busca eficiente e triagem criteriosa, não criação elaborada. A velocidade é um objetivo secundário à precisão dos dados. Nunca inclua dados fabricados ou não verificáveis.
