---
name: transformar-reuniao
description: Transforma a ata, as anotações ou a transcrição de uma reunião em decisões tomadas, tarefas com responsável e prazo, pendências sem dono e um rascunho de e-mail de resumo para os participantes. Use quando a pessoa colar ou apontar o texto de uma reunião, pedir "resume essa reunião", "o que ficou combinado", "faz a ata", "quem ficou de fazer o quê" ou "escreve o e-mail pós-reunião".
---

# Transformar reunião em ação

A pessoa quer sair da reunião com clareza: o que foi decidido, quem faz o quê e até quando. Ninguém quer um resumo de tudo o que foi falado.

## De onde vem o texto

- Colado na conversa, ou em um arquivo em `meu-espaco/`.
- Se disse "de exemplo" ou não indicou nada, use `exemplos/reuniao-transcricao.md`.
- Se houver mais de um arquivo candidato em `meu-espaco/`, pergunte qual.

Esta skill só lê e escreve rascunhos. O e-mail de resumo nunca é enviado por você: quem envia é a pessoa.

## Como ler

Reunião falada é bagunçada: decisões aparecem no meio de conversa paralela, e muita gente diz "vou ver" sem assumir nada. Por isso, leia a reunião inteira antes de separar qualquer coisa.

1. **Decisão** é o que foi resolvido, mesmo que ninguém tenha dito "decidimos". Anote quem decidiu e, se ficou claro, o motivo. Uma ideia sugerida e que ninguém respondeu não é decisão.
2. **Tarefa** tem um verbo, um responsável e um prazo. "Alguém precisa mandar os documentos" não é tarefa pronta: é pendência sem dono.
3. **Pendência**: falta responsável, falta prazo ou o assunto ficou sem conclusão. Liste cada uma com a pergunta exata que precisa ser respondida.
4. **Conflitos**: se dois prazos ou duas versões do mesmo fato se contradizem, não escolha um. Cite as duas falas e pergunte qual vale.
5. **Datas**: o texto diz "sexta" ou "semana que vem"? Converta para a data usando a data da reunião e deixe as duas formas. Se a reunião não tem data, use `[A CONFIRMAR: data da reunião]`.

Nunca invente responsável, prazo ou decisão. Se a pessoa não disse, vira pergunta ou `[A CONFIRMAR: ...]`.

## O que entregar

Na conversa, nesta ordem:

- **Decisões**: lista curta, cada uma em uma frase.
- **Tarefas**: tabela com tarefa, responsável, prazo e observação.
- **Pendências e conflitos**: o que está em aberto e a pergunta a fazer.
- **Rascunho do e-mail de resumo**: assunto, tom de colega, decisões e tarefas com nome e data, e no fim as pendências pedindo que respondam.

Salve tudo em `meu-espaco/resultados/resumo-reuniao.md`.

Termine oferecendo um único próximo passo: ajustar o tom do e-mail, ou preparar a pauta da próxima reunião com as pendências (`preparar-reuniao`).
