---
type: checkpoint
outputFile: squads/instagram-content-squad/output/final-approval.md
---

# Etapa 10: Aprovação Final

## Resultado da Revisão de Qualidade

Viviane Veredito concluiu a revisão formal do conteúdo. O resultado está abaixo.

---

## Veredicto da Revisão

*[O conteúdo do arquivo `output/review.md` será apresentado aqui — veredicto, pontuações e feedback]*

---

## Próximos Passos por Veredicto

### ✅ APROVADO

O conteúdo passou em todos os critérios de qualidade e está pronto para publicação.

**O que você recebe:**
- `output/feed-post.md` — Carrossel completo com slides, legenda e hashtags
- `output/reel-script.md` — Script de reel pronto para produção

**Opções:**
- **Publicar agora** — Use o skill `instagram-publisher` para publicar diretamente (se disponível e configurado)
- **Salvar para depois** — O conteúdo permanece em `output/` para publicação manual quando quiser
- **Solicitar ajustes** — Se quiser refinamentos antes de publicar, describa o que quer mudar

---

### ⚡ APROVADO CONDICIONAL

O conteúdo está aprovado para publicação. Viviane identificou pontos de melhoria não-bloqueadores que você pode aplicar antes de publicar para aumentar o desempenho.

**Recomendação:** Revise as sugestões listadas no review e decida quais quer aplicar. As mudanças são opcionais — o conteúdo está apto para publicação como está.

**Opções:**
- **Publicar como está** — Aprovado para publicação imediata
- **Aplicar sugestões** — Peça para o agente específico ajustar os pontos indicados

---

### ❌ REJEITAR

O conteúdo não passou nos critérios mínimos de qualidade. O review inclui o que precisa ser corrigido e como.

**O pipeline retorna à etapa 6** — Catarina e Roberto irão recriar o conteúdo com o feedback do review como guia.

---

## Sua Decisão Final

**Qual o próximo passo?** ___

---

## Output a Salvar em final-approval.md

```
# Aprovação Final

veredicto_review: [APROVADO / APROVADO CONDICIONAL / REJEITAR]
decisao_usuario: [publicar / salvar para depois / aplicar sugestões / rejeitar]
data: [data atual]
tema: [tema do conteúdo produzido]
```

---

## Atualização do Squad Memory

Após a decisão final, atualize o squad memory:

1. **`_memory/runs.md`** — Adicione a linha com: Data, Run ID (data+tema), Tema, Output (aprovado/rejeitado), Resultado
2. **`_memory/memories.md`** — Se identificou padrões relevantes (tipo de hook que funcionou, estrutura que gerou bom veredicto de Viviane), registre em "Técnico" ou "Estrutura de Conteúdo"
