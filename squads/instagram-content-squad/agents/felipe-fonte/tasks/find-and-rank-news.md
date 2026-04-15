---
task: "Find and Rank News"
order: 1
input: |
  - focus_topic: Topic or theme to search for (from research-focus.md)
  - time_range: Time period to search within (from research-focus.md)
output: |
  - ranked_stories: List of 3-5 news stories with title, source, date, summary, angle potential
---

# Tarefa: Encontrar e Ranquear Notícias

## Objetivo

Pesquisar ativamente e identificar 3–5 histórias relevantes ao segmento de web design, marketing digital, e-commerce e SEO no Brasil, ranqueadas por potencial de criação de conteúdo para o Instagram da AQ Solutions.

---

## Processo

### Passo 1 — Ler o Foco da Pesquisa
Leia o arquivo `output/research-focus.md` para extrair:
- `focus_topic`: O tema ou assunto específico da pesquisa (ex: "Core Web Vitals", "velocidade de sites", "tendências de UX")
- `time_range`: O intervalo de tempo determinado pelo usuário (últimas 24h / 7 dias / mês / evergreen)

Se o arquivo estiver incompleto ou vago, interprete de forma conservadora e documente a interpretação no output.

### Passo 2 — Realizar as Buscas
Execute 3–5 buscas web distintas, combinando o `focus_topic` com termos do segmento:
- `{focus_topic}` + "web design" + ano atual
- `{focus_topic}` + "SEO" + "Brasil"
- `{focus_topic}` + "landing page" OR "e-commerce"
- `{focus_topic}` + "marketing digital" + "estudo" OR "pesquisa" OR "relatório"
- `{focus_topic}` + "Google" OR "Meta" + "atualização" OR "mudança"

Use variações em português e inglês quando o tema for técnico (Core Web Vitals, CRO, UX, etc.).

### Passo 3 — Filtrar e Verificar Cada Resultado
Para cada resultado encontrado, verifique:
- **Relevância:** A notícia tem conexão direta com web design, landing pages, e-commerce ou SEO?
- **Temporalidade:** A data de publicação está dentro do `time_range` definido?
- **Credibilidade da fonte:** É um veículo reconhecido, blog de empresa com autoridade, ou estudo de pesquisa? (Excluir: blogs anônimos, sites sem data, conteúdo claramente patrocinado não identificado)
- **Dados concretos:** A notícia tem pelo menos um dado numérico verificável (percentual, benchmark, threshold)?

Histórias que não passam em todos os quatro filtros são descartadas.

### Passo 4 — Extrair as Informações Completas
Para cada história que passou nos filtros, acesse o conteúdo completo e extraia:
- Título completo e exato
- Data de publicação (dia/mês/ano)
- Nome do veículo/fonte
- Resumo de 1–2 frases capturando o dado ou insight central
- O dado numérico mais impactante (percentual, número, threshold)

### Passo 5 — Avaliar o Potencial de Ângulo
Para cada história, avalie se ela suporta cada um dos 5 ângulos emocionais:
- **Medo / Risco:** A notícia revela um risco que empresas correm se ignorarem isso?
- **Oportunidade / Ganho:** A notícia revela uma oportunidade que pode ser aproveitada agora?
- **Educacional / Tutorial:** A notícia permite um "como funciona" acessível ao não-técnico?
- **Contrarian / Hot Take:** A notícia contradiz uma crença comum no mercado?
- **Inspiracional / Transformação:** A notícia tem um case ou dado que mostra transformação possível?

Histórias com 4–5 ângulos possíveis são de alto potencial. Histórias com apenas 1 ângulo são de baixo potencial.

### Passo 6 — Ranquear as Histórias
Ranqueie as histórias encontradas por:
1. **Potencial de ângulo** (peso 50%): quantos dos 5 ângulos a história suporta
2. **Atualidade** (peso 30%): quanto mais recente, melhor
3. **Força dos dados** (peso 20%): dados mais específicos e impactantes pontuam mais

Selecionar as top 3–5 histórias para o output.

### Passo 7 — Escrever o Output em research-news.md
Escrever o resultado completo seguindo o formato de output abaixo.

---

## Formato de Output

```
# Pesquisa de Notícias — [focus_topic]
**Data da pesquisa:** [data atual]
**Intervalo buscado:** [time_range]
**Buscas realizadas:** [número]

---

## 1. [Título da Notícia]

**Fonte:** [Nome do veículo]
**Data:** [DD/MM/AAAA]
**URL:** [URL completa]
**Dado central:** [O dado mais impactante em uma frase]

**Resumo:** [1–2 frases descrevendo o fato/insight central]

**Ângulos identificados:**
- ✅ Medo / Risco: [como usaria este ângulo]
- ✅ Oportunidade: [como usaria este ângulo]
- ✅ Educacional: [como usaria este ângulo]
- ⬜ Contrarian: [não suporta bem / explicação]
- ✅ Inspiracional: [como usaria este ângulo]

**Potencial:** Alto (4/5 ângulos)

---

[Repetir para cada história]
```

---

## Exemplo de Output

```
# Pesquisa de Notícias — Core Web Vitals
**Data da pesquisa:** 10/04/2026
**Intervalo buscado:** Último mês
**Buscas realizadas:** 5

---

## 1. Google reduz threshold do LCP para 1,8s no Core Web Vitals Update Q2 2026

**Fonte:** Google Search Central Blog
**Data:** 02/04/2026
**URL:** https://developers.google.com/search/blog/2026/04/core-web-vitals-update
**Dado central:** O novo threshold "Bom" para LCP cai de 2,5s para 1,8s, afetando sites que estavam aprovados até março.

**Resumo:** O Google atualizou os critérios do Core Web Vitals em Q2 2026, tornando o threshold de LCP mais restritivo. Sites com LCP entre 1,8s e 2,5s que antes eram classificados como "Bom" agora entram na zona "Precisa melhorar".

**Ângulos identificados:**
- ✅ Medo / Risco: Sites aprovados ontem podem estar penalizados hoje sem saber
- ✅ Oportunidade: Agências que otimizam rápido ganham posições que concorrentes perdem
- ✅ Educacional: Como verificar e corrigir o LCP em 3 passos
- ✅ Contrarian: "Seu site bonito pode estar te custando posições no Google"
- ⬜ Inspiracional: Fraco neste ângulo — não há case de transformação na notícia

**Potencial:** Alto (4/5 ângulos)

---

## 2. Semrush: 71% do tráfego de sites de PMEs brasileiras vem do mobile em 2026

**Fonte:** Semrush Blog
**Data:** 15/03/2026
**URL:** https://semrush.com/blog/mobile-traffic-brazil-2026
**Dado central:** 71% do tráfego de PMEs brasileiras vem de dispositivos móveis, mas 64% dos sites ainda são projetados desktop-first.

**Resumo:** Pesquisa da Semrush com 12.000 sites brasileiros mostra que a maioria do tráfego já é mobile, mas a maioria dos sites ainda prioriza a experiência desktop — criando um gap de desempenho que afeta diretamente conversões.

**Ângulos identificados:**
- ✅ Medo / Risco: 64% dos sites estão perdendo conversões mobile sem saber
- ✅ Oportunidade: Mobile-first como diferencial competitivo em mercado desatualizado
- ✅ Educacional: O que é mobile-first e como aplicar nos 5 pontos mais críticos
- ✅ Contrarian: "Você pagou por um site bonito no desktop que 71% das pessoas não vêem assim"
- ✅ Inspiracional: Case de e-commerce que dobrou conversões com redesign mobile-first

**Potencial:** Alto (5/5 ângulos)

---

## 3. Later: Carrosséis geram 1,4x mais saves que posts estáticos no Instagram em 2026

**Fonte:** Later Blog — State of Instagram 2026
**Data:** 20/03/2026
**URL:** https://later.com/blog/instagram-carousels-2026
**Dado central:** Carrosséis têm save rate 1,4x maior que posts estáticos e 3,2x mais compartilhamentos.

**Resumo:** Análise de 2 milhões de posts no Instagram mostra que carrosséis continuam superando outros formatos em métricas de qualidade (saves, shares), sendo especialmente eficazes para conteúdo educacional e de autoridade.

**Ângulos identificados:**
- ⬜ Medo / Risco: Fraco — não há risco claro para quem não usa carrossel
- ✅ Oportunidade: Usar carrosséis é vantagem competitiva comprovada em alcance orgânico
- ✅ Educacional: Como estruturar um carrossel que maximiza saves (framework de 8–10 slides)
- ✅ Contrarian: "Por que o post com foto bonita performa menos que o carrossel 'feio'"
- ✅ Inspiracional: Case de agência que triplicou alcance orgânico com estratégia de carrosséis

**Potencial:** Médio-alto (4/5 ângulos)
```

---

## Critérios de Qualidade

1. **Temporalidade verificada:** Toda notícia incluída está dentro do intervalo de tempo definido pelo usuário, ou a exceção está documentada com justificativa explícita
2. **Dados concretos presentes:** Cada história tem pelo menos um dado numérico verificável extraído do artigo original
3. **Mínimo 2 ângulos identificados:** Histórias com apenas 1 ângulo possível não entram no top 3–5
4. **Fontes diversificadas:** O output final tem pelo menos 3 veículos/fontes diferentes representados
5. **Volume adequado:** Mínimo 3 histórias, máximo 5 — nunca menos, nunca mais

---

## Condições de Veto

- **Dado fabricado:** Se qualquer dado no output não tem fonte verificável, o output é inválido e deve ser refeito
- **Fora do segmento:** Se qualquer história não tem conexão clara com web design, landing pages, e-commerce, SEO ou marketing digital com impacto direto nesses serviços, ela deve ser removida mesmo que reduza o output abaixo de 3 histórias — nesse caso, reportar ao usuário e sugerir expansão do escopo ou tema alternativo
