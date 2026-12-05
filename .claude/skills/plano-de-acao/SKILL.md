---
name: plano-de-acao
description: Transforma um objetivo ou problema em um plano de ação com passos, responsável, prazo, custo estimado e como saber que deu certo. Use quando a pessoa disser "preciso de um plano para", "como resolvo isso", "o que fazer com esse problema", "monta um passo a passo com responsáveis" ou apontar um problema do negócio que quer resolver.
---

# Plano de ação

A pessoa quer sair com um plano que alguém possa começar amanhã. Uma lista de boas intenções não serve.

## De onde vem o problema

- Dito na conversa, ou em um arquivo em `meu-espaco/`.
- Se disse "de exemplo" ou não indicou nada, use o problema "o Instagram traz muito contato e fecha pouca venda", presente em `exemplos/vendas-2026.csv`. Meça o problema antes de planejar: quantos contatos vêm do Instagram, quantos fecham e quanto isso vale, comparando com os outros canais. Os números saem de um comando (PowerShell com `Import-Csv`), com atenção a linhas duplicadas e a vírgula decimal.
- Se faltar o básico, pergunte no máximo três coisas: qual o resultado desejado, até quando e que recursos existem (gente e dinheiro).

## Como montar

1. **Objetivo em uma frase, com número e data**. "Melhorar as vendas" não é objetivo. "Subir de X para Y até tal data" é.
2. **Causa provável**: por que o problema acontece. Se a causa ainda é hipótese, a primeira ação do plano é confirmá-la. Isso evita gastar em solução para o problema errado.
3. **Ações**: de cinco a oito, cada uma pequena o bastante para ser feita em poucas semanas. Para cada ação, na tabela:
   - o que será feito e por que isso ajuda;
   - responsável (um nome só; se não souber, `[A CONFIRMAR: responsável]`);
   - prazo (uma data, não "em breve");
   - custo estimado (dinheiro e horas; se não existir tabela de preço, marque como estimativa a confirmar);
   - como saber que deu certo (um número ou fato que se confere).
4. **Ordem**: o que destrava os demais vem primeiro. Inclua uma pequena ação de teste antes de qualquer investimento maior.
5. **Riscos e dependências**: o que pode atrapalhar e de quem depende.
6. **Acompanhamento**: um ponto de revisão marcado, com o número que será olhado.

Nunca invente custo, prazo ou nome de responsável. Quem executa o plano precisa confiar nele.

## O que entregar

Na conversa: objetivo, causa provável, tabela de ações e acompanhamento. Salve em `meu-espaco/resultados/plano-<assunto>.md`.

Esta skill só planeja e escreve. Não envia tarefas a ninguém: quem comunica a equipe é a pessoa.

Termine oferecendo um único próximo passo: escrever a mensagem para o responsável da primeira ação.
