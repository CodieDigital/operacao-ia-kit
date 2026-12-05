---
name: extrair-dados
description: Lê um lote de documentos (notas fiscais, boletos, recibos, contratos, formulários, em texto, PDF ou imagem) e devolve uma tabela com os campos pedidos, marcando o que não conseguiu ler com certeza e o que parece errado. Use quando a pessoa disser "tira os dados dessas notas", "passa essas notas para uma planilha", "preciso lançar esses boletos", "extrai o valor e o vencimento" ou tiver uma pasta de documentos para digitar.
---

# Extrair dados

A pessoa quer parar de digitar. Quer uma tabela pronta para conferir e lançar, e quer saber onde não pode confiar.

## De onde vêm os documentos

- Uma pasta em `meu-espaco/` ou arquivos indicados na conversa.
- Se disse "de exemplo" ou não indicou nada, use todos os arquivos de `exemplos/notas/`.
- Documento em imagem ou PDF escaneado: leia o que for legível e diga o que não foi. Se um arquivo não abrir, peça uma foto mais nítida ou o documento em outro formato, sem instalar nada.

## Quais campos

Pergunte quais campos ela quer, em uma frase. Se ela não souber, sugira estes e siga: fornecedor, CNPJ, tipo do documento, número, data de emissão, vencimento, valor total e descrição resumida. Se a pessoa for usar a tabela para pagar, a data de vencimento e o valor são os campos que mais importam.

## Como extrair

1. **Um documento por linha**, com o nome do arquivo na primeira coluna, para dar para voltar à origem.
2. **Copie, não deduza**: se o campo não está no documento (um recibo pago em dinheiro não tem vencimento), deixe vazio. Preencher com um palpite é pior que deixar em branco.
3. **Marque a confiança**: onde um trecho está borrado, cortado ou ambíguo, escreva `[ILEGÍVEL]` ou `[A CONFIRMAR: ...]` na célula e explique em uma coluna de observações.
4. **Confira a conta de cada documento**: some os itens com um comando (PowerShell resolve) e compare com o total impresso. Se não bater, aponte a diferença, porque pagar o valor errado é o erro mais caro deste trabalho.
5. **Confira as datas**: use a data de hoje do computador para ver se algum vencimento já passou e calcule os dias de atraso. Nos arquivos de exemplo, considere que hoje é 09/11/2026, a data da caixa de entrada de exemplo.

## O que entregar

- **Tabela** em CSV, separador ponto e vírgula, valores como `1234,56`, para abrir direto no Excel.
- **Pontos de atenção** na conversa: vencimentos já passados, totais que não batem, campos ilegíveis, documentos duplicados.
- **Total a pagar** da tabela, calculado com comando.

Salve em `meu-espaco/resultados/dados-extraidos-<assunto>.csv` e os pontos de atenção em `meu-espaco/resultados/dados-extraidos-<assunto>-atencao.md`. A skill só lê e organiza: nunca paga nem envia nada.

Termine oferecendo um próximo passo: montar a lista de pagamentos por data de vencimento.
