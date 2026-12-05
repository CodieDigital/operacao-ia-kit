---
name: analisar-planilha
description: Lê uma planilha (CSV ou Excel) e devolve os problemas nos dados, os achados que importam e as perguntas que vale fazer. Use quando a pessoa pedir para analisar, entender, resumir ou "olhar" uma planilha, relatório de vendas, controle financeiro ou qualquer tabela, mesmo sem dizer a palavra "analisar".
---

# Analisar planilha

A pessoa quer saber o que a planilha está dizendo e o que fazer com isso. Ela não quer uma descrição das colunas.

## Qual arquivo

- Se ela indicou um arquivo, use esse.
- Se disse "de exemplo" ou não indicou nada, use `exemplos/vendas-2026.csv`.
- Se houver vários candidatos em `meu-espaco/`, pergunte qual.

Se um `.xlsx` não abrir, peça para salvar como CSV no Excel (Arquivo > Salvar como > CSV) e tente de novo.

## Como analisar

1. **Entenda a tabela**: o que cada linha representa, quais colunas existem, qual o período.
2. **Cheque a qualidade antes de concluir qualquer coisa**: linhas duplicadas, células vazias, o mesmo nome escrito de formas diferentes, datas ou valores fora do padrão. Dado sujo muda o resultado, então diga como tratou cada problema (por exemplo, "juntei as duas grafias de Carla").
3. **Calcule, não estime**: totais, médias e contagens saem de um comando. No Windows, o PowerShell com `Import-Csv`, `Group-Object` e `Measure-Object` funciona em qualquer máquina. Atenção a separador ponto e vírgula e a valores com vírgula decimal. Se não der para calcular, avise que o número é aproximado.
4. **Procure o que foge do esperado**: quem ou o que está muito acima ou abaixo da média, o que mudou ao longo do tempo, onde se perde mais.

## O que entregar

Na conversa, nesta ordem:

- **Em uma frase**: o que essa planilha mostra.
- **Problemas nos dados**: lista curta, com quantidade e como foi tratado.
- **Achados**: de três a cinco, cada um com o número que o sustenta e por que importa para o negócio. Prefira "Instagram traz 40% dos contatos e fecha só 1 em cada 5" a "o canal Instagram tem baixa conversão".
- **Perguntas que vale fazer**: três perguntas que os dados levantam mas não respondem.

Salve o mesmo conteúdo em `meu-espaco/resultados/analise-<nome-do-arquivo>.md`.

Termine oferecendo um próximo passo: aprofundar um dos achados, montar um resumo para a diretoria ou rodar com uma planilha dela.
