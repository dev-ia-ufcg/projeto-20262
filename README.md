# Projeto: Workflow completo para uma issue

**Individual e Entrega via google forms.**

## Descrição geral

O projeto é fazer o ciclo completo do desenvolvimento de uma issue. Ou seja, você vai passar pelas fases de entendimento, projeto, implementação, avaliação e implantação e operação.

Você vai escolher um workflow. Pode ser o do Matt Pocock,  RePPIT, Elephant Goldfish (google), da Potato ou um que você mesmo especificou. O que vai ser cobrado é a avaliação ods artefatos de processo.


## Escolha da issue

Escolha qualquer issue de qualquer projeto, desde que:

- o repositório seja público, tenha licença open source e não esteja arquivado;
- o repositório tenha uma suíte de testes que você consiga rodar;

Dica: procure por rótulos como `good first issue` ou `help wanted`, e prefira issues com comportamento esperado descrito. Leia a issue inteira, inclusive os comentários, antes de
decidir.

## O que fazer

Faça um fork do repositório e trabalhe numa branch do seu fork. Todos os documentos ficam no diretório  `processo/`, a partir dos modelos que acompanham este enunciado. **Não renomeie os documentos nem os títulos das seções**, porque parte da correção é automática.

1. **Entender.** Use grill-me para discutir o entendimento da issue com o agente. Registre em ENTENDIMENTO.md **com suas palavras** as partes importantes desse processo.

2. **Especificar.** Antes de qualquer código, escreva com o agente `processo/SPEC.md`: o problema, os
   critérios de aceitação (cada um deve poder virar um teste), o que fica fora do escopo e as
   premissas do agente que você revisou.

3. **Preparar o agente.** Escreva ou melhore o `AGENTS.md` na raiz do repositório. Crie também
   **um artefato próprio**, à sua escolha:
   - uma *skill* (`SKILL.md` com `name` e `description` no frontmatter);
   - um *hook* registrado em `.claude/settings.json` ou um plugin do OpenCode;
   - um *sensor*: um script que verifique algo do repositório e que o `AGENTS.md` mande o
     agente rodar.

   Descreva o artefato e mostre o antes e o depois do comportamento do agente em
   `processo/ARTEFATO.md`.

4. **Implementar e avaliar.** Deixe o agente implementar. Os testes novos ou alterados devem
   cobrir os critérios da sua spec. Ative o GitHub Actions no seu fork. Se o projeto não tiver
   workflow que rode os testes, crie um mínimo. O último commit da `main` do fork precisa ter
   os checks verdes.

5. **Relatar.** Preencha `processo/RELATO.md`: a linha do tempo, cada falha do agente e o que
   você fez com ela e o que faria diferente.

## Regras de entrega

- Todo o processo deve estar **em um único pull request do seu fork**, da sua branch para a
  `main` do **próprio fork**, que cite a issue (`Fixes #123` no corpo). Faça o merge você mesmo,
  com **merge commit ou rebase, nunca squash**, para o histórico de commits ser preservado.
- Faça commits na ordem do processo: `ENTENDIMENTO.md`, depois `SPEC.md`, depois o código. O corretor confere essa ordem no histórico do PR.
- Mantenha o fork público até a nota sair.
- Use o agente de código que preferir e registre qual foi e com qual modelo.
- Os textos dos documentos são seus. Pode pedir revisão ao agente, mas o relato e as avaliações do que o agente errou precisam vir da sua observação.

## Avaliação (10 pontos)

**Automática (6 pontos, 1 cada, tudo ou nada):**

| Item | Critério |
|------|----------|
| A1 | `PROPOSTA.md` aponta uma issue válida de um repositório que cumpre os limites, e o fork deriva dele |
| A2 | `ENTENDIMENTO.md`, `SPEC.md`, `ARTEFATO.md` e `RELATO.md` com todas as seções preenchidas; `AGENTS.md` criado ou alterado no PR |
| A3 | Ordem no histórico do PR: `ENTENDIMENTO.md`, depois `SPEC.md`, depois o primeiro commit de código |
| A4 | Artefato próprio existe no PR e é válido para o tipo declarado |
| A5 | PR mergeado no fork, citando a issue, alterando código e testes, entre 5 e 400 linhas |
| A6 | Checks do último commit da `main` do fork todos verdes |

**Leitura do professor (4 pontos, 1 cada, em três níveis: 0, 0,5 e 1):**

| Item | O que se avalia |
|------|-----------------|
| M1 | `ENTENDIMENTO.md`: erros ou lacunas do agente apontados com evidência no código |
| M2 | `SPEC.md`: critérios testáveis e premissas do agente realmente revisadas |
| M3 | `ARTEFATO.md`: o antes e o depois mostram efeito observável do artefato |
| M4 | `RELATO.md`: falhas do agente, decisão tomada em cada uma, honestidade sobre o que não funcionou |

Não é preciso que o agente acerte de primeira nem que o problema fique completamente
resolvido. Um relato honesto de uma falha vale mais do que um processo sem falhas.