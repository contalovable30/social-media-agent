---
task: "Generate Content Angles"
order: 1
input: |
  - selected_story: The news story chosen by the user (from news-selection.md)
output: |
  - five_angles: 5 distinct emotional angles for content production
---

# Tarefa: Gerar Ângulos de Conteúdo

## Objetivo

Analisar a notícia selecionada pelo usuário e gerar exatamente 5 ângulos emocionais distintos para produção de conteúdo no Instagram, cada um com hook e resumo narrativo que mostre como a história é contada através daquela perspectiva.

---

## Processo

### Passo 1 — Ler a Notícia Selecionada
Leia o arquivo `output/news-selection.md` para extrair:
- O título e dado central da notícia
- O resumo e contexto
- Os ângulos pré-identificados por Felipe Fonte (use como ponto de partida, não como limite)

### Passo 2 — Rodar o Diagnóstico de Copywriting
Antes de gerar qualquer ângulo, faça uma análise rápida da notícia:
- **Nível de consciência da audiência:** A audiência (empresários brasileiros com presença digital) já sabe que esse problema existe? Ou está inconsciente? (Define o quão agressivo pode ser o hook)
- **Sofisticação de mercado:** Esse tema já foi muito discutido no segmento? (Define se o ângulo precisa ser mais diferenciado)
- **Driver psicológico dominante:** O que move a audiência nesse tema — medo de perder posição, desejo de crescer, curiosidade técnica, ou validação de uma crença?

### Passo 3 — Gerar os 5 Ângulos
Crie exatamente 5 ângulos, usando obrigatoriamente estas categorias:

**Ângulo 1: Medo / Risco**
A história como ameaça ao negócio do cliente. O que ele perde, como está em desvantagem, o que já está acontecendo sem que ele saiba. Este ângulo responde a pergunta: "Por que eu deveria me preocupar com isso agora?"

**Ângulo 2: Oportunidade / Ganho**
A história como janela de vantagem competitiva. O que pode ser ganho, como a maioria está perdendo e quem age primeiro leva vantagem. Responde: "Como eu posso me beneficiar disso agora?"

**Ângulo 3: Educacional / Tutorial**
A história como ponto de entrada para aprender como algo funciona. Foco em explicar o mecanismo de forma acessível ao não-técnico. Responde: "Como isso funciona e o que eu preciso saber?"

**Ângulo 4: Contrarian / Hot Take**
A história como munição para contradizer uma crença amplamente aceita no mercado. Gera tensão intelectual. Responde: "O que a maioria pensa errado sobre esse tema?"

**Ângulo 5: Inspiracional / Transformação**
A história como evidência de que mudança é possível. Cases, dados de resultado, ou a narrativa de quem já resolveu esse problema. Responde: "O que é possível alcançar com isso?"

### Passo 4 — Escrever o Hook de Cada Ângulo
Para cada ângulo, escreva uma frase de abertura (hook) de até 2 linhas que:
- Incorpora o dado ou fato central da notícia de forma específica
- Cria a tensão emocional adequada ao ângulo (medo, oportunidade, curiosidade, tensão intelectual, esperança)
- Passa no scroll-stop test: alguém rolando rapidamente o feed pararia para ler?

### Passo 5 — Escrever o Resumo Narrativo
Para cada ângulo, escreva 1 parágrafo (4–6 frases) mostrando como a mesma notícia é contada através do prisma desse ângulo: qual é o ponto de partida, como a narrativa se desenvolve, qual é o desdobramento central, e como termina o post (CTA implícito).

### Passo 6 — Formatar e Salvar
Escrever o output completo em `output/angles.md` seguindo o formato abaixo.

---

## Formato de Output

```
# Ângulos de Conteúdo — [Título da Notícia Selecionada]
**Data:** [data atual]
**Notícia:** [resumo em 1 linha]
**Diagnóstico:** [driver psicológico dominante + nível de consciência]

---

## Ângulo 1: Medo / Risco — [Título do Ângulo]

**Hook:** [frase de abertura em 1–2 linhas]

**Resumo Narrativo:** [parágrafo de 4–6 frases descrevendo como a história é contada por este ângulo]

---

[Repetir para os 5 ângulos]
```

---

## Exemplo de Output

```
# Ângulos de Conteúdo — Google atualiza limites do Core Web Vitals (LCP: 2,5s → 1,8s)
**Data:** 10/04/2026
**Notícia:** Google reduziu o threshold "Bom" do LCP de 2,5s para 1,8s em abril de 2026, afetando sites que estavam aprovados pelo critério anterior.
**Diagnóstico:** Driver dominante = medo de perder posição (concorrência por ranking). Audiência em nível médio de consciência — sabe que CWV existe, mas não monitora ativamente.

---

## Ângulo 1: Medo / Risco — "Seu site estava aprovado ontem. Hoje pode não estar."

**Hook:**
O Google mudou as regras do Core Web Vitals em abril de 2026.
Sites com LCP de 2,0s eram aprovados até março — agora estão na zona de risco.

**Resumo Narrativo:**
A narrativa começa com a informação de mudança sem aviso: o Google atualizou o threshold do LCP de 2,5s para 1,8s e o critério já está em vigor. O conteúdo então quantifica o impacto: sites que estavam confortavelmente na zona verde podem já ter saído dela sem que o proprietário tenha feito nada diferente. A narrativa avança para o que isso significa na prática — impacto no ranking orgânico, perda de tráfego para concorrentes que otimizaram. Termina com CTA de urgência: verificar o PageSpeed Insights agora, antes de perder mais posições.

---

## Ângulo 2: Oportunidade / Ganho — "Enquanto a maioria não sabe dessa mudança, você pode agir primeiro."

**Hook:**
O Google atualizou o Core Web Vitals e a maioria das agências ainda não sabe.
Isso cria uma janela de 30 dias para você ganhar posições que a concorrência vai perder.

**Resumo Narrativo:**
A narrativa posiciona a mudança do Google como uma oportunidade de mercado, não como ameaça. O argumento central: sempre que o Google muda os critérios, há uma janela em que poucos sabem e a maioria ainda não agiu. Quem age primeiro nessa janela ganha posições que outros perdem. O conteúdo mostra os dados concretos do novo threshold e explica o que fazer agora para aproveitar essa janela. Termina com CTA de ação imediata: auditar o site hoje, antes que os concorrentes façam o mesmo.

---

## Ângulo 3: Educacional / Tutorial — "O que é o LCP e por que 1,8 segundos mudam tudo para o seu site."

**Hook:**
LCP. Três letras que determinam se o Google considera seu site rápido ou lento.
Em abril de 2026, o critério ficou mais rigoroso. Aqui está o guia completo.

**Resumo Narrativo:**
A narrativa começa definindo o LCP (Largest Contentful Paint) de forma acessível — o tempo que o conteúdo principal leva para aparecer na tela, como a primeira impressão visual do site. Em seguida, explica o que mudou: o Google reduziu o threshold de 2,5s para 1,8s. O conteúdo avança para como verificar o LCP atual do próprio site (PageSpeed Insights, passo a passo simples). Termina com as 3 ações de maior impacto para melhorar o LCP rapidamente, com CTA para quem quiser ajuda profissional.

---

## Ângulo 4: Contrarian / Hot Take — "Você está investindo no lugar errado no seu site."

**Hook:**
Gastou R$15.000 em um site bonito e ele está perdendo para o site feio do concorrente no Google.
Não é azar. É LCP. E o novo critério do Google acabou de tornar isso mais caro.

**Resumo Narrativo:**
A narrativa desafia a lógica predominante de que design bonito = bom site. O argumento contrarian: agências e empresários frequentemente priorizam estética sobre performance, mas o Google — e os usuários — medem performance primeiro. A mudança do Core Web Vitals (LCP de 2,5s para 1,8s) agrava essa contradição: sites visuualmente impactantes mas tecnicamente lentos acabam de ficar ainda mais penalizados. O conteúdo apresenta dados concretos de como performance supera design em impacto de negócio. Termina com o provocação que convida ao comentário: "Você sabe qual é o LCP do seu site?"

---

## Ângulo 5: Inspiracional / Transformação — "De 4,2 segundos para 0,9 segundos — e o que mudou no negócio depois."

**Hook:**
O e-commerce tinha 78% de taxa de abandono no mobile.
Resolvemos o LCP. Em 60 dias, a taxa caiu para 41%. Aqui está o que fizemos.

**Resumo Narrativo:**
A narrativa começa com o estado "antes": um e-commerce com LCP de 4,2s, taxa de abandono de 78% no mobile, sem entender o porquê. O ponto de virada é o diagnóstico que revelou o LCP como problema central. A narrativa detalha as 3 intervenções técnicas que reduziram o LCP para 0,9s — com os dados do "depois": abandono de 41%, aumento de 37% na taxa de conversão, sem nenhum aumento de investimento em tráfego. A mensagem central: o gargalo não era o produto, a campanha ou o preço — era o site. Termina com CTA de diagnóstico gratuito.
```

---

## Critérios de Qualidade

1. Os 5 ângulos são emocionalmente distintos — nenhum dos dois tem o mesmo driver emocional
2. O hook de cada ângulo usa o dado ou fato específico da notícia — não é genérico
3. O resumo narrativo mostra uma história completa, não apenas um tema
4. Cada ângulo passa no scroll-stop test do hook — cria tensão, curiosidade ou contradição

---

## Condições de Veto

- Menos de 5 ângulos entregues
- Dois ou mais ângulos usando o mesmo apelo emocional primário (ex: dois ângulos de medo com formulações diferentes)
