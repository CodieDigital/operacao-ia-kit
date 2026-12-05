---
name: escrever-procedimento
description: Transforma uma explicação solta de como uma tarefa é feita em passo a passo pronto para treinar alguém, e aponta os buracos da explicação como perguntas. Use quando a pessoa disser "preciso documentar como se faz isso", "quero um passo a passo para o novo funcionário", "me ajuda a escrever o procedimento" ou colar um áudio, transcrição ou anotação explicando um processo.
---

# Escrever procedimento

A pessoa quer que um funcionário novo consiga fazer a tarefa sozinho, sem ligar para ninguém. Quem explicou de boca costuma pular o que acha óbvio, e é isso que o procedimento precisa recuperar.

## De onde vem o material

- Explicação colada na conversa, transcrição de áudio ou arquivo em `meu-espaco/`.
- Se disse "de exemplo" ou não indicou nada, use `exemplos/explicacao-processo.md`.

## Como fazer

1. **Leia a explicação inteira e refaça a ordem.** Quem fala vai e volta. Monte a sequência pelo que depende do quê: o que precisa existir antes de cada passo. Se a ordem real for duvidosa, diga qual escolheu e por quê.
2. **Separe regra de exceção.** Algo dito de passagem ("ah, mas se passar de tal valor...") pode ser a parte mais importante. Dê a ele um lugar de destaque.
3. **Procure os buracos.** Passos citados sem explicar como, siglas e botões sem nome, "aquele da tabela", "você já sabe", responsáveis sem nome, o que fazer se algo não existir ou não funcionar. Cada buraco vira uma pergunta.
4. **Nunca preencha com suposição.** Um procedimento com um passo inventado treina a pessoa para errar com confiança. Onde faltar, escreva `[A CONFIRMAR: ...]` no passo.
5. **Use linguagem de quem nunca fez.** Diga o que clicar, quem procurar, o que deve aparecer na tela.

## O que entregar

O procedimento, nesta ordem:

- **Objetivo**: para que serve, em uma frase.
- **Quando usar** e quando não usar.
- **O que ter em mãos** antes de começar.
- **Passos numerados**, curtos, um verbo por passo.
- **Pontos de atenção**: erros comuns e as exceções.
- **Se der errado**: o que fazer e quem avisar.

Depois, **Perguntas para quem explicou**: lista numerada dos buracos, para ela responder e o procedimento ficar completo. Priorize as que mais podem causar erro.

Esta skill só escreve o documento. Ela não envia nada a ninguém.

Salve em `meu-espaco/resultados/procedimento-<nome-da-tarefa>.md`.

Termine oferecendo um único próximo passo: rascunhar as perguntas em uma mensagem curta para quem explicou, ou montar um teste de três perguntas para o novato.
