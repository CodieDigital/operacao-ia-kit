---
name: analisar-feedbacks
description: Lê um lote de avaliações, comentários, respostas de pesquisa ou reclamações, agrupa por tema, conta quantos falam de cada um, separa elogios de problemas e indica onde agir primeiro. Use quando a pessoa disser "o que os clientes estão falando", "analisa essas avaliações", "quero entender as reclamações" ou apontar uma planilha de pesquisa de satisfação.
---

# Analisar feedbacks

A pessoa quer saber o que os clientes realmente dizem e onde mexer primeiro. A média das notas sozinha não responde isso.

## Qual arquivo

- Se ela indicou um arquivo, use esse. Se houver vários candidatos em `meu-espaco/`, pergunte qual.
- Se disse "de exemplo" ou não indicou nada, use `exemplos/avaliacoes-clientes.csv`.
- Se um `.xlsx` não abrir, peça para salvar como CSV no Excel (Arquivo > Salvar como > CSV).

## Como analisar

1. **Cheque os dados.** Linhas vazias ou sem comentário, canais escritos de formas diferentes, datas fora do padrão. Diga o que tratou.
2. **Leia todos os comentários, um por um.** Não procure só palavras-chave: "demorou", "atrasou" e "prazo estourou" são o mesmo tema. Uma avaliação pode falar de mais de um tema, e conta nos dois.
3. **Não confie só na nota.** Nota 4 ou 5 com comentário de reclamação existe e vale tanto quanto uma nota baixa. Aponte esses casos.
4. **Conte com comando.** Médias, totais por mês e por canal saem do PowerShell (`Import-Csv -Delimiter ';'`). A contagem por tema vem da sua leitura: diga que é uma contagem manual e dê as linhas de exemplo.
5. **Olhe o tempo.** Um tema que só aparece nos últimos meses é um alerta novo, mesmo com poucos casos.

## O que entregar

- **Em uma frase**: o que os clientes estão dizendo.
- **Problemas nos dados**, com quantidade.
- **Problemas por tema**: quantos falam de cada um, nota média, uma ou duas frases reais de clientes entre aspas.
- **Elogios por tema**, no mesmo formato.
- **Alertas**: temas novos e notas que não combinam com o comentário.
- **Onde agir primeiro**: uma recomendação por tema, na ordem de impacto, com o número que a sustenta.
- **Perguntas que vale fazer**: no máximo três, sobre o que os comentários não respondem.

Não invente motivo nem número que o texto não mostre. "Parece que o lote novo de dobradiças é pior" é hipótese, e deve vir marcada assim.

Esta skill só lê e escreve rascunhos. Ela não responde a nenhum cliente.

Salve em `meu-espaco/resultados/analise-feedbacks-<nome-do-arquivo>.md`.

Termine oferecendo um único próximo passo: rascunhar respostas aos clientes mais insatisfeitos ou montar um plano de ação para o problema número um.
