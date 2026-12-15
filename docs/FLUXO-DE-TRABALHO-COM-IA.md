# Fluxo de trabalho com IA

## Papel de cada parte

| Quem | O que fez |
| --- | --- |
| Autor (Gustavo) | Definiu o tema e a pergunta, escolheu e conferiu as fontes, decidiu a estrutura, revisou tecnicamente cada trecho e assumiu a autoria |
| LLMs (ChatGPT e Google AI Studio) | Apoiaram a produção de rascunhos, a organização do texto e a iteração de prompts, sempre sob curadoria do autor |

## Princípios adotados

1. **O autor é gerente, curador e revisor.** Nenhum trecho gerado entra sem leitura crítica.
2. **Fontes verificadas por humano.** As citações e os dados vêm de artigos e normas conferidos pelo autor, não da memória do modelo. LLMs podem inventar referências; por isso a conferência é obrigatória.
3. **Iteração de prompts.** O texto evolui em ciclos: pedido, rascunho, crítica, ajuste do pedido.
4. **Validação técnica.** Conteúdo de biologia e legislação é checado contra as fontes antes de entrar na monografia.

## Limites e transparência

- Este documento descreve o processo em linhas gerais. Os prompts e as conversas originais não foram arquivados, e por isso não estão aqui.
- A monografia não é uma avaliação de desempenho dos modelos; o foco do repositório é mostrar a prática de usar IA com revisão humana.
- Uso de IA em trabalhos acadêmicos deve seguir as regras da instituição. O orientador autorizou a publicação deste material.

## Exemplos ilustrativos de prompts

> **Atenção:** os três exemplos abaixo **não são o registro real das conversas do autor**, que não foram guardadas. São modelos ilustrativos do tipo de prompt e da etapa de validação que o fluxo descrito acima prevê.

**1. Rascunho a partir de fontes já selecionadas pelo autor**

```text
Estou escrevendo a seção "Medidas compensatórias" de uma monografia de Ciências Biológicas.
Use APENAS os trechos abaixo, que selecionei dos artigos X e Y. Resuma em 2 parágrafos
os problemas apontados. Não cite nenhum autor que não esteja nos trechos.
[trechos colados pelo autor]
```

*Validação humana:* o autor confere cada afirmação do rascunho contra o trecho original.

**2. Crítica do texto**

```text
Leia o parágrafo abaixo e liste afirmações sem fonte, generalizações e trechos ambíguos.
Não reescreva; só aponte.
[parágrafo do autor]
```

*Validação humana:* o autor decide o que corrigir e reescreve com as próprias palavras.

**3. Checagem de consistência**

```text
Compare a conclusão abaixo com os resultados descritos. Há alguma conclusão que
os resultados não sustentam? Responda em tópicos.
[resultados e conclusão do autor]
```

*Validação humana:* o autor volta às fontes e ajusta o texto onde a crítica procede.
