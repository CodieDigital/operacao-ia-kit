---
name: criar-minha-skill
description: Conduz o participante na criação da própria skill para uma tarefa repetitiva da rotina dele, da entrevista ao teste. Use quando a pessoa disser "quero criar minha skill", "quero automatizar tal tarefa", "como faço uma skill para X" ou quando a dor dela não for coberta pelas skills do kit.
---

# Criar minha skill

Uma skill é um roteiro escrito que ensina a IA a fazer uma tarefa do jeito da pessoa, para ela não ter que explicar tudo de novo a cada vez. Aqui a pessoa cria a dela e sai com algo que funciona na rotina real.

Conduza como conversa, uma pergunta por vez. Quem escreve o arquivo é você; a pessoa decide o conteúdo.

## 1. Escolher a tarefa

Se existir `meu-espaco/minha-missao.md`, leia e proponha a dor registrada lá. Senão, pergunte qual tarefa repetitiva ela quer resolver. Se ela não tiver ideia, mostre algumas opções da área dela em `cardapio-de-ideias.md`.

Uma boa primeira skill é uma tarefa que se repete, tem entrada e saída claras e cabe em uma conversa. Se a ideia for grande demais ("cuidar do meu financeiro"), ajude a recortar um pedaço ("classificar os lançamentos do extrato do mês").

## 2. Entrevista

1. **O que entra?** Que material ela entrega para a tarefa: planilha, e-mail, texto colado, documento.
2. **O que sai?** Como é um resultado bom. Peça um exemplo real de algo que ela já fez e gostou; um exemplo vale mais que qualquer descrição.
3. **Como você faz hoje?** O passo a passo, incluindo o que ela confere e os erros que já aconteceram.
4. **Regras da casa**: tom, formato, coisas que nunca podem acontecer.

## 3. Escrever

Proponha um nome curto, com letras minúsculas e hífen, que comece com verbo (por exemplo `classificar-extrato`). Crie `.claude/skills/<nome>/SKILL.md` neste formato:

```markdown
---
name: nome-da-skill
description: O que a skill faz e quando usar, com as frases que a pessoa costuma dizer ao pedir essa tarefa.
---

# Título

Para que serve e o que é um bom resultado.

## O que entra
## Como fazer
## O que entregar
```

Ao escrever:

- A `description` é o que faz a IA lembrar da skill na hora certa. Inclua as palavras que a pessoa realmente usa.
- Explique o porquê das regras, em vez de só listar ordens. A IA acerta mais quando entende o motivo.
- Se ela deu um exemplo de resultado bom, salve na pasta da skill e mencione no roteiro.
- Mantenha curto. Uma página resolve a maioria das skills.

Mostre o arquivo e explique em linguagem simples o que cada parte faz. Esse é o momento em que ela liga o que aprendeu na imersão com o que acabou de criar.

## 4. Testar e ajustar

Rode a skill na hora, seguindo o arquivo criado, com um material real dela ou com algo de `exemplos/`. Pergunte o que ficou diferente do que ela faria e ajuste o roteiro. Repita até ela dizer que usaria o resultado. Duas ou três rodadas costumam bastar.

## 5. Fechar

- Diga como chamar: pedindo a tarefa em linguagem normal ou digitando `/<nome>`. Se o comando não aparecer, basta abrir uma conversa nova na mesma pasta.
- Atualize `meu-espaco/minha-missao.md` com o nome da skill criada.
- Lembre que a skill melhora com o uso: sempre que o resultado sair diferente do esperado, vale pedir para ajustar o roteiro.
