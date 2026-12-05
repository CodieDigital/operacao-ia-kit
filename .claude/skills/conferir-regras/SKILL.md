---
name: conferir-regras
description: Confere um material contra uma regra escrita (relatório de despesas contra a política, documento contra um checklist, peça contra um guia de marca) e lista tudo que está fora, citando o trecho da regra. Use quando a pessoa disser "vê se isso está de acordo com a política", "confere esse relatório", "o que está fora do padrão", "valida contra o checklist" ou tiver um conjunto de itens e um documento de regras.
---

# Conferir regras

A pessoa quer saber o que está fora da regra, com prova, para agir sem discutir. Uma lista de "suspeitas" sem a regra citada gera briga; uma lista com o trecho da regra ao lado resolve.

## De onde vem o material

- Dois arquivos: o material a conferir e a regra escrita. Podem estar em `meu-espaco/` ou colados na conversa.
- Se disse "de exemplo" ou não indicou nada, use `exemplos/politica-despesas.md` (a regra) e `exemplos/relatorio-despesas.csv` (o material).
- Se a pessoa só trouxe o material, pergunte onde está a regra. Sem regra escrita, não confira com base no que "costuma ser".

Se um `.xlsx` não abrir, peça para salvar como CSV no Excel (Arquivo > Salvar como > CSV).

## Como conferir

1. **Leia a regra inteira primeiro** e liste cada regra com seu número ou título. Se uma regra for vaga ou ela se contradizer, anote em vez de escolher uma leitura.
2. **Passe item por item**: confira cada linha contra todas as regras, e não só contra a primeira que parece se aplicar. A mesma linha pode quebrar duas regras.
3. **Calcule com comando**: prazos entre datas, dia da semana, valor por pessoa, totais. No Windows, o PowerShell com `Import-Csv` e `Get-Date` funciona em qualquer máquina. Atenção a separador ponto e vírgula e a vírgula decimal.
4. **Procure repetições**: o mesmo valor, data e descrição enviados duas vezes.
5. **Separe três tipos de resultado**: fora da regra com certeza, caso de fronteira que depende de julgamento humano, e itens que parecem errados mas estão dentro da regra (diga por que passaram, para a pessoa confiar na conferência).

## O que entregar

- **Resumo**: quantos itens foram conferidos, quantos estão fora, quantos em dúvida e o valor total envolvido.
- **Tabela de itens fora da regra**: identificação do item, o que aconteceu, a regra quebrada (número e trecho citado) e a ação sugerida (recusar, pedir comprovante, pedir justificativa).
- **Casos de fronteira**: o que falta saber e quem decide. Não decida pela pessoa.
- **Regras que não deu para conferir** com os dados disponíveis.

Salve em `meu-espaco/resultados/conferencia-<assunto>.csv` quando o material for uma tabela (para abrir no Excel), ou em `.md` nos demais casos. Nunca envie cobrança ou recusa para ninguém: só rascunhe.

Termine oferecendo um próximo passo: escrever a mensagem para o colaborador sobre os itens recusados.
