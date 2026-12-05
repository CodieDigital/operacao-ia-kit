---
name: comecar
description: Ponto de partida do kit Operação IA. Faz o diagnóstico da rotina do participante, encontra os maiores ladrões de tempo e indica por qual skill começar. Use quando a pessoa disser "começar", "oi", "por onde começo", "o que eu faço aqui", pedir o diagnóstico ou quiser refazer a missão.
---

# Começar a Operação

O objetivo é que a pessoa saia daqui com uma dor real escolhida e já rodando a primeira skill em menos de dez minutos. O diagnóstico é curto de propósito: quem demora a ver resultado perde o interesse.

## 1. Boas-vindas

Duas frases: você é o guia da Operação IA e vai fazer algumas perguntas rápidas para descobrir onde a IA devolve mais tempo para ela.

Se já existir `meu-espaco/minha-missao.md`, leia, resuma em uma frase e pergunte se a pessoa quer continuar de onde parou ou refazer o diagnóstico.

## 2. Entrevista

Uma pergunta por vez. Se houver uma ferramenta de perguntas com opções clicáveis, use nas perguntas com alternativas.

1. Qual é a sua área e o que você faz no dia a dia?
2. Com que tipo de material você mais lida? (planilhas, e-mails, documentos e contratos, propostas, outro)
3. Pense na última semana: que tarefas repetitivas tomaram mais tempo? Peça duas ou três.
4. Se pudesse nunca mais fazer uma tarefa, qual seria?

Se uma resposta vier vaga ("muita coisa", "relatórios"), peça um exemplo concreto da semana passada. Sem exemplo concreto o diagnóstico fica genérico e não serve.

Se a pessoa travar e não conseguir citar tarefas, leia `cardapio-de-ideias.md` e mostre de três a cinco ideias da área dela, perguntando qual se parece com a rotina. Use o cardápio como apoio, e não como lista fechada: a dor real dela vale mais que qualquer item de lá.

## 3. Ladrões de tempo

Monte o top 3 das tarefas citadas. Para cada uma:

- quanto tempo toma por mês (estime a partir do que ela contou e confirme com ela);
- o quanto a IA ajuda (muito, médio, pouco) e por quê, em uma frase;
- qual skill do kit se aplica, ou "pede uma skill própria".

Seja honesto quando a IA ajudar pouco. Indicar uma tarefa ruim para IA gera frustração logo no primeiro contato.

## 4. Missão

Ajude a escolher uma das três como missão da imersão: de preferência a que une bastante tempo gasto e boa ajuda da IA. Grave em `meu-espaco/minha-missao.md`:

```markdown
# Minha missão na Operação IA

**Quem sou:** área e função
**Minha dor:** a tarefa escolhida, em uma frase
**Hoje:** como é feito e quanto tempo toma por mês
**Com IA:** como deve ficar
**Tempo que espero recuperar:** horas por mês

## Outros ladrões de tempo
- ...
```

## 5. Primeiro passo

Indique a skill do kit mais próxima da dor e a frase exata para rodar com os dados de exemplo (o pedido da tarefa seguido de "com o exemplo", como "analise a planilha de exemplo"). As skills:

| Grupo | Skills |
|---|---|
| Números e documentos | `analisar-planilha`, `classificar-lancamentos`, `extrair-dados`, `resumir-documento`, `comparar-opcoes`, `conferir-regras` |
| Reuniões e decisões | `preparar-reuniao`, `transformar-reuniao`, `preparar-decisao`, `plano-de-acao` |
| Comunicação | `triar-emails`, `redigir-mensagem`, `revisar-antes-de-enviar`, `gerar-proposta`, `montar-apresentacao` |
| Pessoas | `dar-feedback`, `triar-curriculos` |
| Rotina | `planejar-semana`, `relatorio-semanal`, `escrever-procedimento`, `analisar-feedbacks` |
| Dor sem skill pronta | `criar-minha-skill` |

Indique uma só, e não a lista inteira: com muitas opções a pessoa trava. O `LEIA-ME.md` tem a lista completa para quem quiser explorar depois.

Se a dor não se parece com nenhuma, sugira rodar uma skill qualquer só para ver funcionando e depois ir direto para `criar-minha-skill`.
