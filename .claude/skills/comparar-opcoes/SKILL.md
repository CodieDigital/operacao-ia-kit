---
name: comparar-opcoes
description: Compara duas ou mais opções (orçamentos de fornecedores, propostas recebidas, versões de um documento, planos) em um quadro lado a lado, mostra as diferenças que não aparecem à primeira vista, calcula o custo total real e sugere perguntas para cada lado. Use quando a pessoa disser "compara esses orçamentos", "qual fornecedor sai melhor", "qual dessas propostas vale mais a pena", "o que mudou entre essas duas versões" ou colar duas ou mais ofertas para escolher.
---

# Comparar opções

A pessoa quer saber qual opção realmente compensa, e não qual tem o menor número na primeira linha. O preço que aparece em destaque quase nunca é o que se paga no final.

## De onde vem o material

- Arquivos em `meu-espaco/` ou textos colados na conversa, um por opção.
- Se disse "de exemplo" ou não indicou nada, use todos os arquivos de `exemplos/orcamentos/`.
- Cada opção costuma vir em um formato diferente (e-mail, tabela, mensagem de WhatsApp). Leia cada uma inteira antes de montar o quadro.

## Como comparar

1. **Defina o que está sendo comprado**: a lista de itens e quantidades que a pessoa precisa. Se as opções cotaram quantidades ou especificações diferentes, anote isso, porque não se compara o que não é igual.
2. **Monte o quadro lado a lado**: uma coluna por opção, e linhas para itens, preço de cada item, frete, pedido mínimo ou taxas, prazo de entrega, forma de pagamento, garantia e validade da oferta.
3. **Calcule o custo total real**: itens mais frete mais taxas e mínimos. Faça a conta com um comando (no Windows, o PowerShell resolve qualquer soma), não de cabeça, porque um erro de centavos em dez linhas vira erro de milhares no pedido.
4. **Procure o que muda sem aparecer**: item com especificação inferior (por exemplo, sem o recurso que as outras têm), validade vencida, pagamento antecipado, prazo muito maior, garantia menor, reajuste na data do faturamento, letra miúda. Cada achado vai com o trecho do documento que o sustenta.
5. **Compare com justiça**: se uma opção só fica igual às outras pagando um extra, mostre também o total ajustado.

## O que entregar

- **Quadro comparativo** em tabela.
- **Custo total real** de cada opção e a diferença entre elas.
- **O que não aparece à primeira vista**, por opção.
- **Recomendação em uma frase**, deixando claro que a decisão é da pessoa e o que pesa mais (preço, prazo ou segurança).
- **Perguntas para fazer a cada fornecedor**, curtas, prontas para mandar. Só rascunhe, nunca envie.

O que não estiver no documento fica como `[A CONFIRMAR: ...]`. Nunca invente preço, prazo ou condição.

Salve em `meu-espaco/resultados/comparativo-<assunto>.md`.

Termine oferecendo um próximo passo: escrever as perguntas como e-mails prontos para cada fornecedor.
