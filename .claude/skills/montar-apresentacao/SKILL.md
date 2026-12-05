---
name: montar-apresentacao
description: Transforma um material (relatório, planilha, análise ou anotações) em um roteiro de apresentação, com a mensagem principal, um slide por ideia, título de cada slide como afirmação, o que mostrar e o que falar. Use quando a pessoa disser "preciso apresentar isso", "monta os slides", "me ajuda com a apresentação para a diretoria", "como eu mostro esses números" ou pedir um roteiro de reunião ou de pitch.
---

# Montar apresentação

A pessoa quer que a plateia saia sabendo o que decidir ou fazer. Mostrar tudo o que ela tem não ajuda ninguém.

## De onde vem o material

- Relatório, planilha ou anotações colados na conversa ou em `meu-espaco/`.
- Se disse "de exemplo" ou não indicou nada, apresente os resultados de vendas de 2026 para a diretoria a partir de `exemplos/vendas-2026.csv`.
- Se o material for uma planilha, limpe antes: duplicatas, células vazias e nomes escritos de formas diferentes distorcem os números. Calcule tudo com um comando (no Windows, PowerShell com `Import-Csv`), nunca de cabeça, e cite no roteiro como tratou os problemas.

## Antes de montar

Pergunte, no máximo três coisas e só as que não estiverem claras: quem assiste, quanto tempo tem, e que decisão ou reação ela quer no fim. Sem isso, assuma o mais provável e marque `[A CONFIRMAR: ...]`.

## Como montar

1. **Mensagem principal**: uma frase que a plateia deveria repetir ao sair. Tudo o que não sustenta essa frase fica fora ou vai para o apêndice.
2. **Um slide por ideia**, de seis a dez no total para uma reunião de 15 a 20 minutos.
3. **Título como afirmação**: "Instagram traz 36% dos contatos e perde 45%" ensina algo, "Vendas por canal" não. A plateia deve entender o slide só pelo título.
4. **Fechamento**: um slide com a decisão pedida, o responsável e o prazo.

Número sem comparação não diz nada. Mostre sempre contra o quê: o mês anterior, a meta, a média.

## O que entregar

Na conversa e salvo em `meu-espaco/resultados/roteiro-apresentacao-<tema>.md`, para cada slide:

- **Título** (a afirmação).
- **Mostrar**: o gráfico, tabela ou frase que vai na tela, com os números exatos.
- **Falar**: duas ou três frases, em tom de conversa.

Abra com a mensagem principal e termine com a lista do que ficou como `[A CONFIRMAR]`. Nada é enviado nem publicado.

Termine oferecendo um único próximo passo: gerar o arquivo de slides (PowerPoint) a partir deste roteiro.
