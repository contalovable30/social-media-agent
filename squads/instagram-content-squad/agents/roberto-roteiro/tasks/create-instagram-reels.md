---
task: "Create Instagram Reel Script"
order: 1
input: |
  - approved_angle: The selected angle (from angle-selection.md)
  - approved_news: The news story context (from news-selection.md)
output: |
  - reel_script: Complete Reel script with visual/audio directions and caption
---

# Tarefa: Criar Script para Instagram Reel

## Objetivo

Criar um script completo e pronto para produção de Reel do Instagram — incluindo direções visuais, falas, textos overlay, estrutura de cortes, loop design e legenda — com base no ângulo aprovado pelo usuário.

---

## Processo

### Passo 1 — Ler Ângulo e Contexto
Leia os arquivos:
- `output/angle-selection.md`: o ângulo aprovado (nome, hook, resumo narrativo)
- `output/news-selection.md`: a notícia base com dado central e resumo

Extraia:
- A tensão central da narrativa (o que o hook vai usar)
- O dado ou fato principal para usar nos textos overlay
- O tom emocional do ângulo (urgência, oportunidade, educacional, provocação, inspiração)

### Passo 2 — Definir a Duração
Decida o comprimento do reel e **justifique explicitamente:**

- **15–30 segundos:** Ideal para descoberta (expandir alcance, novos seguidores). Use quando a narrativa pode ser completa e satisfatória nesse tempo. Este é o formato padrão.
- **30–60 segundos:** Use quando a narrativa precisa de desenvolvimento (tutorial com mais de 2 passos, case com dados múltiplos). Justifique por que 30s não seria suficiente.
- **60–90 segundos:** Use apenas com narrativa episódica clara — o espectador precisa saber que cada parte leva à próxima. Use este formato raramente e somente com ângulos Educacional ou Inspiracional com dados ricos.

### Passo 3 — Projetar o Loop Design
**Antes de escrever qualquer seção do script**, decida como o final vai se conectar ao início.

Tipos de loop:
- **Loop visual:** O frame final é visual ou textualmente similar ao frame inicial
- **Loop narrativo:** A última linha cria uma pergunta que só tem sentido depois de ver o início
- **Loop de completação:** O espectador sente que quer rever para confirmar o entendimento

Documente o loop design antes de escrever o delivery — isso informa toda a estrutura narrativa.

### Passo 4 — Escrever o HOOK (0–2s)
O hook tem exatamente **2 segundos** para estabelecer a tensão primária. Deve incluir:
- **Visual:** O que aparece na tela? (ex: close em dado chocante, tela de analytics, split screen)
- **Fala:** A palavra ou frase falada — deve criar urgência, curiosidade ou provocação
- **Texto overlay:** O dado ou afirmação central em texto visível para quem assiste sem som (posicionado acima dos 35% inferiores da tela)

Escreva 2 versões do hook antes de escolher. O hook errado mata o reel antes de começar.

### Passo 5 — Escrever o SETUP (2–5s)
Contexto mínimo para que o espectador entenda o que vem. Máximo 3 segundos, máximo 1 corte. Não explique mais do que o necessário — o espectador não precisa entender tudo no setup, apenas o suficiente para querer continuar.

### Passo 6 — Escrever o DELIVERY (5–fim)
O delivery deve ser escrito shot-by-shot (corte por corte):

Para cada corte, especifique:
- **Timestamp** (ex: 5s–9s)
- **[VISUAL]:** O que aparece na tela — câmera, ângulo, elemento gráfico, texto na tela
- **[FALA]:** O que é dito em voz alta
- **[TEXTO OVERLAY]:** Texto visível na tela para audiência sem som (indicar posição: centro superior, centro médio, etc.)

Regras do Delivery:
- Cortes a cada **3–5 segundos** (ritmo que mantém watch time alto)
- Nenhum texto nos 35% inferiores da tela
- Cada corte avança a narrativa — nenhum corte decorativo
- O dado mais impactante da notícia aparece como texto overlay no primeiro corte do delivery

### Passo 7 — Escrever o CTA (últimos 3–5s)
O CTA deve aparecer em **três canais simultaneamente:**
1. **Fala:** A ação pedida de forma específica (não "me siga", mas "comenta VELOCIDADE")
2. **Texto overlay:** A mesma ação em texto (posicionado acima dos 35% inferiores)
3. **Visual:** Logo ou elemento visual da AQ Solutions como âncora de marca

### Passo 8 — Documentar o Loop Design Final
Descreva como o frame/frase final do reel conecta de volta ao hook inicial. O espectador que assistir novamente deve sentir que o loop é natural — não artificial.

### Passo 9 — Escrever a LEGENDA
Estrutura:
1. **Hook (125 caracteres):** Complementa o reel — uma afirmação diferente do hook do vídeo mas igualmente forte
2. **Corpo:** 4–5 frases expandindo o contexto com dados adicionais
3. **CTA:** Mesmo mecanismo do vídeo
4. **Hashtags:** 8–12 (mix nicho + médio + broad)

Salvar em `output/reel-script.md`.

---

## Formato de Output

```
=== REEL SCRIPT ===
**Tema:** [tema do reel]
**Ângulo:** [ângulo selecionado]
**Duração estimada:** [XX segundos]
**Justificativa de duração:** [por que essa duração — em 1 frase]
**Loop Design:** [como o final conecta ao início — descrever antes de ver o script]

---

**HOOK (0–Xs)**
[VISUAL]: [descrição do que aparece na tela]
[FALA]: [texto falado]
[TEXTO OVERLAY]: [texto visível na tela — posição: centro superior / centro médio]

---

**SETUP (Xs–Xs)**
[VISUAL]: [descrição]
[FALA]: [texto falado]
[TEXTO OVERLAY]: [opcional]

---

**DELIVERY**

[Corte 1 — Xs–Xs]
[VISUAL]: [descrição]
[FALA]: [texto falado]
[TEXTO OVERLAY]: [texto + posição na tela]

[Corte 2 — Xs–Xs]
[VISUAL]: [descrição]
[FALA]: [texto falado]
[TEXTO OVERLAY]: [texto + posição na tela]

[Repetir para cada corte]

---

**CTA (últimos Xs)**
[VISUAL]: [logo/elemento visual]
[FALA]: [CTA específico falado]
[TEXTO OVERLAY]: [CTA em texto — posição acima dos 35% inferiores]

---

**LOOP DESIGN**
[Descrição de como o final se conecta ao início]

---

**LEGENDA:**
[hook nos primeiros 125 caracteres]

[corpo — 4–5 frases]

[CTA]

[hashtags]
```

---

## Exemplo de Output

```
=== REEL SCRIPT ===
**Tema:** Google Core Web Vitals — Novo threshold LCP 1,8s
**Ângulo:** Contrarian / Hot Take — "Seu site bonito está perdendo para o site feio do concorrente"
**Duração estimada:** 28 segundos
**Justificativa de duração:** A narrativa é completa em 28s — o contraste bonito/feio se resolve com o dado, sem necessidade de desenvolvimento adicional.
**Loop Design:** O CTA final ("comenta VELOCIDADE") remete ao hook ("site feio ganha do bonito") — quem assiste de novo quer confirmar se entendeu a lógica corretamente.

---

**HOOK (0–2s)**
[VISUAL]: Split screen — esquerda: site com design premium, animações, gradientes. Direita: site simples, quase texto puro. Analytics do lado simples mostrando 3x mais conversões.
[FALA]: "Esse site feio está destruindo o seu bonito."
[TEXTO OVERLAY]: "63% dos usuários saem se o site demora 3 segundos." (posição: centro superior)

---

**SETUP (2–5s)**
[VISUAL]: Câmera zoom out do split screen mostrando os dois sites completos
[FALA]: "Velocidade bate design quando o usuário está com pressa."
[TEXTO OVERLAY]: "Design lindo ≠ site que converte" (posição: centro médio)

---

**DELIVERY**

[Corte 1 — 5s–10s]
[VISUAL]: Tela do PageSpeed Insights com score 38/100 no site premium
[FALA]: "Sites com score abaixo de 50 no PageSpeed perdem em média 20% das conversões para concorrentes mais rápidos — mesmo sendo mais bonitos."
[TEXTO OVERLAY]: "Score < 50 = -20% de conversões" (posição: centro superior — acima da interface do PS)

[Corte 2 — 10s–15s]
[VISUAL]: Gráfico animado simples — linha descendente para conversão conforme o tempo de carregamento aumenta
[FALA]: "Cada segundo a mais no carregamento custa entre 7 e 12% da taxa de conversão. Isso não é opinião — é dado do Google."
[TEXTO OVERLAY]: "+1 segundo = até -12% conversão" (posição: centro médio superior)

[Corte 3 — 15s–21s]
[VISUAL]: Mesma tela do PageSpeed — agora mostrando o site simples com score 94/100
[FALA]: "Esse site simples carrega em 0,9 segundos. Taxa de conversão 3 vezes maior do que o site bonito do concorrente."
[TEXTO OVERLAY]: "0,9s = 3x mais conversões" (posição: centro superior)

[Corte 4 — 21s–25s]
[VISUAL]: Texto simples em fundo escuro — dados aparecem um por um
[FALA]: "Performance e design não são opostos. Mas quando você precisa escolher, o site rápido ganha sempre."
[TEXTO OVERLAY]: "Velocidade > Estética (quando forçar a escolha)" (posição: centro)

---

**CTA (25s–28s)**
[VISUAL]: Logo AQ Solutions em fundo escuro, limpo
[FALA]: "Comenta VELOCIDADE que a gente analisa o seu site de graça."
[TEXTO OVERLAY]: "Comenta VELOCIDADE ↓" (posição: centro — acima dos 35% inferiores)

---

**LOOP DESIGN**
O CTA "Comenta VELOCIDADE" fecha o loop porque agora o espectador entende a lógica do hook ("site feio ganha"). Assistir de novo é natural — a velocidade do raciocínio do reel convida ao replay para confirmar os dados.

---

**LEGENDA:**
Seu site bonito pode estar perdendo clientes para o site simples do concorrente — e o motivo é velocidade.

63% dos usuários abandonam sites que demoram mais de 3 segundos para carregar. Com o novo threshold do Google (LCP de 2,5s caindo para 1,8s em abril de 2026), sites com design premium mas performance fraca ficaram ainda mais penalizados no ranking orgânico.

Performance não é detalhe técnico. É decisão de negócio.

Comenta VELOCIDADE que fazemos diagnóstico gratuito do seu site.

#webdesign #velocidadedesite #corewebvitals #marketingdigital #agenciadigital #webdesignbrasil #seo #ecommerce #conversao #performanceweb #negocios #empreendedorismo
```

---

## Critérios de Qualidade

1. O hook estabelece a tensão primária em ≤ 2 segundos (visual + fala + texto overlay simultâneos)
2. Nenhum texto nos 35% inferiores da tela em nenhum corte
3. CTA presente em três canais: fala, texto overlay no vídeo, e legenda
4. Loop design planejado e descrito explicitamente antes do script
5. A legenda tem hook nos primeiros 125 caracteres independente do vídeo

---

## Condições de Veto

- Hook tomando mais de 2 segundos para estabelecer a tensão principal
- Qualquer texto posicionado nos 35% inferiores da tela
- CTA presente apenas na legenda sem aparição dentro do vídeo
