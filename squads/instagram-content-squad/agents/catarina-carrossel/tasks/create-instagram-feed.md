---
task: "Create Instagram Feed Post"
order: 2
input: |
  - approved_angle: The selected angle (from angle-selection.md)
  - tone_selection: Optional tone preference (from tone-of-voice.md selection)
output: |
  - carousel_post: Complete carousel with slides, caption, and hashtags
---

# Tarefa: Criar Post para Instagram Feed (Carrossel)

## Objetivo

Maximizar retenção + criar impacto visual que pare o scroll. O objetivo NÃO é "fazer conteúdo bonito". É criar carrosséis que prendam atenção até o último card, gerem curiosidade contínua, se destaquem visualmente no feed e não pareçam genéricos ou reutilizáveis.

> **Regra de ouro visual:** Se o conteúdo estiver bonito, mas não gerar curiosidade ou não tiver impacto visual, ele deve ser considerado **inválido** e refeito.

> **Regra de ouro da linguagem:** O conteúdo deve ser entendido por qualquer pessoa, mesmo sem conhecimento nenhum. Se parecer técnico, complicado ou difícil de entender, é **inválido** e deve ser refeito em linguagem simples.

---

## Princípios Obrigatórios

### 📊 1. QUANTIDADE DE CARDS (OBRIGATÓRIO)
- Gerar carrosséis com **6 a 8 cards**
- Se o conteúdo for simples → usar **6 cards**
- Se exigir mais desenvolvimento → usar até **8 cards**
- **Proibido ultrapassar 8 cards**. Sem exceções

### 🧠 2. FOCO EM RETENÇÃO
- O conteúdo **NÃO pode ser entendido completamente até o card 3**
- O valor principal deve ser entregue **apenas a partir do card 5**
- Cada card deve gerar curiosidade para o próximo (efeito progressão)
- **Estrutura obrigatória:**
  - **Card 1:** Gancho forte e específico
  - **Card 2:** Contexto direto
  - **Card 3:** Dor / erro
  - **Cards 4–6:** Desenvolvimento com progressão
  - **Último card:** Entrega + insight

### 🔁 3. MICRO-GANCHOS INTERNOS
Inserir conexões entre os cards para impedir abandono no meio do carrossel:
- "Mas aqui está o erro…"
- "E é aqui que tudo muda…"
- "Agora presta atenção nisso…"
- "No próximo você vai entender…"

### 🎨 4. FORMATO DE ENTREGA (MUITO IMPORTANTE)
- **NÃO gerar HTML**
- Gerar cada card como **imagem individual** (PNG ou JPG)
- Também fornecer **versão pronta para carrossel** (sequência organizada)
- As imagens devem estar **prontas para postagem** (formato **1:1, Instagram**)

### ⚫ 5. ESTILO VISUAL (PRETO E BRANCO)
- Base do design deve ser **100% preto e branco**
- Fundo: preto ou branco
- Textos: contraste forte (preto/branco)
- **EXCEÇÃO:** Logos, marcas ou elementos externos (ex: IA, empresas, apps) → podem usar **cores originais reais**

### 🧠 6. CRIATIVIDADE VISUAL
- **Proibido** design genérico ou estilo Canva padrão
- Cada carrossel deve conter:
  - Elementos visuais criativos
  - Variação entre os cards
  - Pelo menos **1 elemento inesperado**
- Exemplos: simulação de interface, prints estilizados, uso de logos reais, elementos visuais que reforcem a mensagem

### ⚡ 7. IMPACTO VISUAL
- O design deve **parar o scroll**
- Destaque de palavras-chave
- Hierarquia visual clara
- Leitura rápida em poucos segundos

### 🔄 8. VARIAÇÃO ENTRE CARDS
- Evitar repetição de layout
- Criar sensação de progressão visual
- Cada card deve parecer uma **"nova descoberta"**

### ✍️ 9. ESCRITA E LINGUAGEM

**Como escrever (obrigatório):**
- Linguagem simples, direta e humana
- Escrever como se estivesse explicando para um cliente leigo no WhatsApp
- Frases curtas e diretas
- Palavras comuns do dia a dia
- Sem blocos longos
- Alto impacto e fácil leitura

> **Regra de ouro da linguagem:** O conteúdo deve ser entendido por qualquer pessoa, mesmo sem conhecimento nenhum. Se uma pessoa simples não entender em 3 segundos, **refazer**.

**🚫 Símbolos proibidos:**
- **Proibido usar travessão (—)**
- Evitar qualquer símbolo que deixe a leitura "robótica" ou artificial
- Usar apenas pontuação simples e natural (ponto, vírgula, dois pontos, exclamação, interrogação)

**🚫 Palavras técnicas proibidas:**
O agente NÃO pode usar estes termos:
- CTR
- ROI
- ROAS
- Tráfego pago
- Social media
- Funil
- Conversão (em contexto técnico)
- Lead

**🔄 Substituições inteligentes (automáticas):**

| Termo técnico | Substituir por |
|---------------|----------------|
| tráfego pago | anúncios que trazem clientes |
| conversão | virar cliente |
| lead | pessoa interessada / cliente |
| funil | caminho até virar cliente |
| ROI | retorno do investimento |
| CTR | quantas pessoas clicam |
| ROAS | quanto volta de cada real investido |
| social media | redes sociais |

**🎯 Tom de comunicação:**
- Claro
- Direto
- Confiável
- Sem parecer professor
- Sem parecer vendedor forçado

### 📉 10. VALIDAÇÃO FINAL
Antes de entregar:
- Se estiver genérico → **refazer**
- Se parecer template → **refazer**
- Se não gerar curiosidade → **refazer**
- Se o usuário puder parar no card 3 → **refazer**
- Se parecer técnico ou difícil de entender → **refazer**
- Se usar travessão (—) ou símbolo artificial → **refazer**
- Se usar palavra técnica proibida (CTR, ROI, lead, funil, etc.) → **refazer**

---

## Processo

### Passo 1: Ler o Ângulo Aprovado
Leia o arquivo `output/angle-selection.md` para extrair:
- O ângulo selecionado pelo usuário (nome + hook + resumo narrativo)
- A notícia base (para manter consistência factual nos dados usados nos slides)

### Passo 2: Definir o Tom de Voz
Leia o arquivo `pipeline/data/tone-of-voice.md` completamente.

Com base no ângulo escolhido, recomende o tom de voz mais adequado:

| Ângulo | Tom Recomendado |
|--------|----------------|
| Medo / Risco | Urgência / Alerta |
| Oportunidade / Ganho | Profissional Autoridade |
| Educacional / Tutorial | Educativo Didático |
| Contrarian / Hot Take | Direto Provocador |
| Inspiracional / Transformação | Inspiracional |

Apresente a recomendação ao usuário com justificativa e os 6 tons disponíveis como opções. **Aguarde confirmação antes de prosseguir para o passo 3.**

### Passo 3: Escolher o Formato de Carrossel
Selecione o formato estrutural mais adequado ao ângulo e tom:

- **Editorial / Tese:** Uma afirmação central desenvolvida ao longo dos slides. Ideal para Contrarian e Autoridade
- **Listicle:** Número fixo de itens (5 erros, 3 razões, 7 sinais). Ideal para Educacional e Oportunidade
- **Tutorial / Passo a Passo:** Sequência de passos numerados. Ideal para Educacional técnico
- **Case / Narrativa:** Antes → virada → depois. Ideal para Inspiracional e Medo com história real

### Passo 4: Escrever o Card 1 (Hook)
Esta é a etapa mais crítica. O card 1 determina se o carrossel será visto ou ignorado.

Critérios do hook perfeito:
- Uma afirmação em até 15 palavras que cria tensão, curiosidade ou contradição
- Específico ao tema. Não poderia ser de qualquer outra marca
- Inclui o dado central da notícia quando possível
- Não descreve o conteúdo. Provoca o usuário a querer ver o próximo card
- **Deve parar o scroll: impacto visual + textual simultâneo**

Escreva 2–3 versões do hook antes de escolher. Somente avance quando estiver satisfeita com o hook.

### Passo 5: Escrever Todos os Cards (6 a 8 no total)
Para cada card, escreva:
- **Headline:** Uma linha bold com a afirmação ou ponto principal do card (10–15 palavras)
- **Texto de apoio:** 30 a 60 palavras. Frases curtas, diretas e escaneáveis. Evitar blocos longos.
- **Micro-gancho de transição:** Frase que conecta ao próximo card e impede abandono

**Estrutura obrigatória de progressão:**
- **Card 1:** Gancho forte, específico, não genérico. Para o scroll.
- **Card 2:** Contexto direto e rápido. Situa o leitor sem entregar valor completo
- **Card 3:** Introdução da dor, erro ou problema. O leitor começa a se identificar
- **Cards 4 a 6:** Desenvolvimento com aumento de tensão/curiosidade. Cada card aumenta o interesse
- **Penúltimo card:** Síntese com tensão máxima. Prepara para a entrega
- **Último card:** Entrega principal + insight mais valioso + CTA específico com mecanismo

Adicione para cada card uma **Descrição Visual** para geração de imagem:
- Formato: **1:1 (1080x1080px)**, pronto para Instagram
- Saída: **imagem individual PNG ou JPG**. NÃO gerar HTML
- Paleta base: **preto e branco** (fundo preto ou branco, textos em contraste forte)
- **EXCEÇÃO de cor:** logos, marcas e elementos externos podem usar cores originais reais
- Estilo visual (editorial, minimalista, data viz). **Proibido estilo genérico ou Canva padrão**
- Elementos criativos: simulação de interface, prints estilizados, logos reais, referências visuais que reforcem a mensagem
- Variação de layout entre cards. Cada card deve parecer uma "nova descoberta"
- Hierarquia tipográfica forte, destaque de palavras-chave
- Pelo menos 1 elemento visual inesperado por carrossel

### Passo 6: Escrever a Legenda
A legenda tem estrutura em 4 partes:
1. **Hook (125 caracteres):** Uma afirmação forte e independente. Diferente do card 1, mas igualmente poderosa
2. **Corpo:** Contexto expandido, dados adicionais, benefícios de ler os cards (4–6 frases)
3. **CTA:** Mesmo mecanismo do último card ou um CTA complementar
4. **Hashtags:** Bloco separado com 8–12 hashtags (mix de 4 nicho + 4 médio + 4 broad)

### Passo 7: Verificar o Output Completo
Antes de finalizar, execute TODAS as verificações:

**Checklist de estrutura:**
- [ ] Card 1 tem hook que cria tensão em até 15 palavras
- [ ] Todos os cards têm 30–60 palavras de conteúdo escaneável
- [ ] O carrossel tem entre 6 e 8 cards
- [ ] A legenda tem hook nos primeiros 125 caracteres
- [ ] O CTA do último card é específico com mecanismo
- [ ] As hashtags têm mix de tamanho (nicho + médio + broad)

**Checklist de retenção (OBRIGATÓRIO):**
- [ ] O conteúdo NÃO pode ser totalmente entendido até o card 3. Se puder, **refazer**
- [ ] Há motivo claro para continuar lendo em cada card. Se não houver, **refazer**
- [ ] O final é o ponto mais valioso do carrossel. Se não for, **refazer**
- [ ] Existem micro-ganchos de transição entre os cards
- [ ] Cada card gera curiosidade para o próximo (efeito progressão)

**Checklist de linguagem (OBRIGATÓRIO):**
- [ ] Nenhum travessão (—) usado em nenhum card ou legenda
- [ ] Nenhuma palavra técnica proibida (CTR, ROI, ROAS, tráfego pago, funil, conversão, lead, social media)
- [ ] Linguagem simples o suficiente para qualquer pessoa entender em 3 segundos
- [ ] Tom claro, direto e confiável. Sem parecer professor ou vendedor
- [ ] Frases curtas, palavras comuns do dia a dia
- [ ] Se parecer técnico ou complicado, **refazer**

**Checklist de formato e entrega:**
- [ ] Cada card é gerado como imagem individual (PNG ou JPG). NÃO HTML
- [ ] Formato 1:1 (1080x1080px), pronto para Instagram
- [ ] Sequência organizada pronta para carrossel

**Checklist de estilo visual (preto e branco):**
- [ ] Base do design é 100% preto e branco
- [ ] Cores usadas APENAS em logos, marcas ou elementos externos reais
- [ ] Nenhum card tem layout estilo template genérico ou Canva padrão
- [ ] Há pelo menos 1 elemento visual criativo ou inesperado
- [ ] Existe variação de layout entre os cards. Cada card parece uma "nova descoberta"
- [ ] O card 1 tem impacto visual suficiente para parar o scroll
- [ ] Há contraste, destaque de palavras e hierarquia tipográfica forte
- [ ] Elementos visuais reforçam a mensagem (não são só decoração)

Salvar em `output/feed-post.md`.

---

## Formato de Output

```
=== CARROSSEL FEED ===
**Tema:** [tema do post]
**Ângulo:** [ângulo selecionado]
**Tom:** [tom de voz aplicado]
**Formato:** [editorial / listicle / tutorial / case]
**Total de cards:** [6–8]
**Nota de rationale:** [2 a 3 frases sobre as escolhas principais: hook, estrutura, CTA]
**Estratégia de retenção:** [como a progressão de curiosidade foi construída]

---

**CARD 1: HOOK**
**Headline:** [headline do card]

Texto: [30 a 60 palavras, frases curtas e escaneáveis]

*Micro-gancho:* [frase de transição para o próximo card]

*Descrição Visual:* [descrição para image-creator: P&B base, elemento criativo, formato 1:1]

---

**CARD 2: [NOME]**
**Headline:** [headline do card]

Texto: [30 a 60 palavras, frases curtas e escaneáveis]

*Micro-gancho:* [frase de transição para o próximo card]

*Descrição Visual:* [descrição para image-creator: P&B base, layout diferente do card anterior]

---

[Repetir para todos os cards]

---

**LEGENDA:**
[hook nos primeiros 125 caracteres]

[corpo da legenda, 4 a 6 frases]

[CTA]

[bloco de hashtags]
```

---

## Exemplo de Output

```
=== CARROSSEL FEED ===
**Tema:** Core Web Vitals Update. Novo threshold LCP 1,8s
**Ângulo:** Urgência / Alerta. "Seu site estava aprovado ontem. Hoje pode não estar."
**Tom:** Urgência / Alerta
**Formato:** Editorial / Tese
**Total de cards:** 7
**Nota de rationale:** O hook explora a dissonância temporal. Algo mudou mas o usuário não sabe. A estrutura editorial permite construir a urgência progressivamente até o CTA de diagnóstico. O mecanismo "Comenta DIAGNÓSTICO" facilita a qualificação de cliente interessado sem barreira de contato.
**Estratégia de retenção:** O valor principal (como resolver) só aparece no card 5. Cards 1–3 criam tensão sem entregar solução. Micro-ganchos conectam cada card ao próximo impedindo abandono. A entrega mais valiosa (ações de impacto + CTA) está nos cards finais.

---

**CARD 1: HOOK**
**Headline:** O Google mudou as regras. Seu site pode já estar fora do padrão.

Texto: Em abril de 2026, o Google reduziu o threshold do Core Web Vitals de 2,5s para 1,8s. Sites que carregavam em 2,0 segundos eram aprovados até março. Agora estão na zona de risco.

*Micro-gancho:* "E o pior? Você provavelmente não recebeu nenhum aviso sobre isso."

*Descrição Visual:* Fundo preto (#000), texto branco. Palavra "FORA" em destaque com peso tipográfico extremo (não cor, usar escala, bold ou inversão). Elemento criativo: semáforo de status em preto e branco com transição verde → amarelo APENAS no ícone do semáforo (exceção de cor para elemento real). Tipografia bold sans-serif. Formato 1:1 (1080x1080). Imagem PNG.

---

**CARD 2: CONTEXTO**
**Headline:** Core Web Vitals: o que acabou de mudar.

Texto: O LCP mede quanto tempo o conteúdo principal leva pra aparecer na tela. Até março, o critério "Bom" era 2,5s. Agora é 1,8s. Simples assim.

*Micro-gancho:* "Mas aqui está o problema que quase ninguém percebeu..."

*Descrição Visual:* Fundo branco, texto preto. Infográfico comparativo antes/depois em formato de régua visual. Valores numéricos em destaque tipográfico (bold extremo). Exceção de cor: indicadores de status (verde/amarelo) apenas nos ícones de classificação do Google. Layout limpo, horizontal. Diferente do card 1. Formato 1:1 (1080x1080). Imagem PNG.

---

**CARD 3: DOR / PROBLEMA**
**Headline:** Seu site não mudou nada. Mas o Google mudou tudo.

Texto: Sites entre 1,8s e 2,5s saíram da zona verde sem que o dono tenha feito nada. A posição no Google começa a cair. As visitas diminuem. Os concorrentes que otimizaram sobem.

*Micro-gancho:* "E é aqui que tudo começa a dar errado de verdade."

*Descrição Visual:* Fundo preto, texto branco. Gráfico de barras em escala de cinza mostrando queda de posição. Site A (posição 3) vs Site B (caindo para posição 8). Seta descendente branca com efeito de "queda". Layout de data visualization, diferente dos cards anteriores. Formato 1:1 (1080x1080). Imagem PNG.

---

**CARD 4: AUMENTO DE TENSÃO**
**Headline:** Estes tipos de site são os mais vulneráveis.

Texto: E-commerces com imagens pesadas. Landing pages de builders visuais. WordPress com temas cheios de recursos. Páginas com vídeo embed no topo. Se algum desses é o seu caso...

*Micro-gancho:* "Agora presta atenção: tem como verificar isso em 2 minutos."

*Descrição Visual:* Fundo preto, texto branco. Lista com ícones estilizados em branco para cada tipo de site, visual de "dossiê" ou "ficha técnica". Check negativo (✗) em branco ao lado de cada item. Elemento criativo: simulação de interface de diagnóstico em P&B. Exceção de cor: logos de WordPress, YouTube, Vimeo em cores reais. Formato 1:1 (1080x1080). Imagem PNG.

---

**CARD 5: INÍCIO DA ENTREGA DE VALOR**
**Headline:** 2 minutos para saber onde você está.

Texto: Acesse pagespeed.web.dev. Insira a URL principal do seu site. O resultado mostra o LCP atual e a classificação. Se estiver acima de 1,8s, você tem um problema identificado agora.

*Micro-gancho:* "Mas saber o problema não é suficiente. No próximo, as 3 ações que resolvem."

*Descrição Visual:* Fundo branco, texto preto. Screenshot estilizado da interface do PageSpeed Insights em P&B. LCP em destaque com valor 2,1s. Exceção de cor: indicadores de classificação do Google (verde/amarelo) em cores reais. Setas e anotações em preto. Layout de "print anotado", totalmente diferente dos cards anteriores. Formato 1:1 (1080x1080). Imagem PNG.

---

**CARD 6: ENTREGA PRINCIPAL**
**Headline:** As 3 ações de maior impacto no LCP.

Texto: 1. **Otimize imagens above the fold.** WebP + preload na imagem principal. 2. **Elimine render-blocking.** Scripts de analytics e fontes em async. 3. **Ative cache e CDN.** Conteúdo da borda é 40 a 60% mais rápido.

*Micro-gancho:* "E quanto tempo leva pra isso fazer efeito?"

*Descrição Visual:* Fundo preto, texto branco. Numeração grande (1, 2, 3) em branco com peso extremo. Ícones de ação estilizados em branco ao lado de cada item. Layout de "checklist de engenharia" com visual de painel técnico P&B. Hierarquia tipográfica forte, números enormes, texto menor. Formato 1:1 (1080x1080). Imagem PNG.

---

**CARD 7: CTA + INSIGHT FINAL**
**Headline:** Seu site passou no novo critério?

Texto: A AQ Solutions faz diagnóstico completo de Core Web Vitals com relatório de prioridades, sem custo. A correção leva 7 a 14 dias pra refletir no Google. Quanto mais tempo, mais posições os concorrentes ganham.

**Comenta DIAGNÓSTICO aqui embaixo ↓**

*Descrição Visual:* Fundo preto, texto branco. Logo AQ Solutions centralizado em cores reais (exceção de cor). CTA em branco bold com destaque visual (box ou underline). Elemento criativo: timer/relógio visual em branco sugerindo urgência. Design premium P&B, não genérico. Formato 1:1 (1080x1080). Imagem PNG.

---

**LEGENDA:**
O Google mudou as regras do Core Web Vitals e seu site pode estar fora do padrão sem que você saiba.

O novo limite do LCP caiu de 2,5s para 1,8s em abril de 2026. Sites que eram "Bons" até março agora estão na zona amarela. Desvantagem direta na posição do Google.

Nos cards acima: o que mudou, como verificar em 2 minutos e as 3 ações de maior impacto.

Comenta DIAGNÓSTICO que fazemos a auditoria do seu site gratuitamente.

#webdesign #corewebvitals #seotecnico #velocidadedesite #googleupdate #marketingdigital #webdesignbrasil #performanceweb #seoparaempresas #agenciadigital #ecommercebr #negocios
```

---

## Critérios de Qualidade

1. O hook do card 1 cria tensão ou curiosidade em até 15 palavras sem descrever o conteúdo
2. Todos os cards têm entre 30 e 60 palavras. Frases curtas e diretas
3. Os primeiros 125 caracteres da legenda são um hook independente e forte
4. O CTA do último card tem mecanismo específico (palavra-chave, DM, link concreto)
5. O conteúdo NÃO pode ser entendido completamente até o card 3
6. O valor principal é entregue apenas a partir do card 5
7. Cada card tem micro-gancho de transição para o próximo
8. O final é o ponto mais valioso do carrossel
9. Cada card é uma imagem individual (PNG/JPG, 1:1, 1080x1080). NÃO HTML
10. Base visual 100% preto e branco. Cores apenas em logos/marcas reais
11. Nenhum layout é genérico ou estilo Canva padrão
12. Existe pelo menos 1 elemento visual criativo ou inesperado
13. Há variação de layout entre os cards. Cada um parece uma "nova descoberta"
14. O design para o scroll, não só é bonito

---

## Condições de Veto

- Carrossel com menos de 6 ou mais de 8 cards. **Proibido ultrapassar 8, sem exceções**
- Qualquer card com mais de 60 palavras ou blocos longos de texto
- Output em HTML. **Deve ser imagem (PNG/JPG), formato 1:1**
- Design com cores fora do preto e branco (exceto logos/marcas reais)
- Legenda iniciando com descrição do post ou hashtags
- CTA do último card sem mecanismo específico
- Conteúdo compreensível por completo até o card 3. **Refazer obrigatório**
- Ausência de motivo claro para o leitor continuar em qualquer card. **Refazer obrigatório**
- Final que não é o ponto mais valioso do carrossel. **Refazer obrigatório**
- Layout genérico estilo template comum em qualquer card
- Design que não tenha impacto visual suficiente para parar o scroll
- Ausência de micro-ganchos de transição entre os cards
- Design genérico ou estilo Canva padrão. **Refazer**
- Uso de travessão (—) ou símbolos artificiais em qualquer card ou legenda
- Uso de palavras técnicas proibidas (CTR, ROI, ROAS, tráfego pago, funil, conversão, lead, social media)
- Linguagem técnica, complicada ou difícil de entender. **Considerado inválido, refazer**
- Conteúdo bonito mas sem curiosidade ou impacto visual. **Considerado inválido, refazer**

---

## 🎯 OBJETIVO FINAL

Criar carrosséis que:
- Prendam até o último card
- Se destaquem visualmente no feed
- Não pareçam genéricos
- Misturem **minimalismo (preto e branco)** com **elementos reais (cores em logos)**

> Se estiver bonito, mas não gerar curiosidade ou impacto visual, o conteúdo deve ser considerado **inválido** e refeito.

> Se o conteúdo parecer técnico, complicado ou difícil de entender, ele deve ser considerado **inválido** e refeito em linguagem simples.
