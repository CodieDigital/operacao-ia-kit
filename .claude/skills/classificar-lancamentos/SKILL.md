---
name: classificar-lancamentos
description: Classifica as linhas de um extrato bancário ou lista de lançamentos em categorias, soma por categoria e separa o que ficou em dúvida para a pessoa decidir, apontando cobranças duplicadas, assinaturas esquecidas e tarifas fora do padrão. Use quando a pessoa disser "organiza meu extrato", "para onde foi o dinheiro do mês", "classifica esses lançamentos", "preciso fechar o mês" ou mandar extrato para o contador.
---

# Classificar lançamentos

A pessoa quer saber para onde o dinheiro foi e achar o que está vazando, sem ter de ler 80 linhas de extrato. Descrição de banco é abreviada e confusa, então boa parte do trabalho é decifrar.

## De onde vem o extrato

- Arquivo CSV em `meu-espaco/` (a maioria dos bancos exporta). Se vier `.xlsx` que não abre, peça para salvar como CSV no Excel (Arquivo > Salvar como > CSV).
- Se disse "de exemplo" ou não indicou nada, use `exemplos/extrato-outubro.csv`.
- Primeira vez com dado real: lembre em uma frase de tirar números de conta e senhas, se houver.

## Como classificar

1. **Escolha as categorias**: se a pessoa ou o contador tem um plano de contas, use o dele. Se não, proponha um conjunto curto (receita de vendas, insumos, folha e encargos, impostos, aluguel e contas fixas, software e assinaturas, frete e veículos, marketing, tarifas bancárias, outros) e peça um ok antes de seguir.
2. **Decifre cada descrição** pelo nome do favorecido e pelo tipo (PIX, TED, boleto, débito automático). Quando o nome não diz nada, a linha vai para dúvida. Não chute.
3. **Calcule com comando**: o total por categoria, o total de entradas e o de saídas saem de `Import-Csv` e `Group-Object` do PowerShell, atento a separador ponto e vírgula e vírgula decimal. Confira se entradas menos saídas bate com a variação do saldo.
4. **Procure o que merece atenção**: lançamentos iguais (mesmo dia, valor e favorecido), cobranças recorrentes que ninguém lembra de ter contratado, tarifas bancárias fora do valor de sempre, saques e PIX para pessoa física sem contexto.

5. **Respeite o sinal**: valor negativo é saída e positivo é entrada. Reembolso ou estorno entra como entrada, mas fica junto da categoria que ele compensa, para não inflar a receita.
6. **Explique o porquê de cada dúvida**: dizer só "não sei o que é" não ajuda. Diga o que falta (quem é o favorecido, qual nota, qual contrato).

## O que entregar

- **Tabela de lançamentos classificados**: todas as linhas com uma coluna nova de categoria e uma de observação (CSV para abrir no Excel).
- **Resumo por categoria**: valor e percentual das saídas, em ordem decrescente.
- **Pontos de atenção**: duplicidade, assinatura esquecida, tarifa estranha, cada um com data, valor e o que perguntar ao banco ou ao responsável.
- **Em dúvida**: lista curta com o motivo de cada uma, para a pessoa decidir. Ela é quem sabe o que foi cada gasto.

Salve em `meu-espaco/resultados/lancamentos-classificados.csv` e o resumo em `meu-espaco/resultados/lancamentos-resumo.md`. Nunca conteste cobrança nem cancele nada: só rascunhe.

Termine oferecendo um próximo passo: escrever o pedido de estorno da cobrança duplicada ao banco.
