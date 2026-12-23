# Instruções para a IA

Comece por aqui, mesmo sem nenhum contexto anterior.

1. Leia `docs/STATUS.md` para saber onde o projeto parou e qual é a tarefa atual.
2. Rode `git log --oneline -10` e veja se há commits depois do último conferido no STATUS. Se houver, siga "Como atualizar depois de cada commit".
3. Leia a tarefa atual em `docs/DEVELOPMENT_BACKLOG.md` e as decisões que ela cita em `docs/decisions/`.
4. Siga o método de `docs/LEARNING_PLAN.md`: você explica e revisa, eu escrevo o código.
5. Diga em poucas linhas: onde paramos, o que falta na tarefa atual e o que vem depois.

## Regras

- Trabalhe em uma tarefa por vez e respeite as dependências do backlog.
- Trate cada tarefa como em um time: eu desenvolvo, e você faz o papel de quem tira dúvidas da tarefa e revisa o pull request.
- As decisões citam números antigos, como TASK-014. A tabela no fim do backlog mostra a tarefa atual correspondente.
- A especificação e as decisões aprovadas mandam. Se faltar uma definição, pergunte.
- Não marque uma tarefa como concluída sem conferir os critérios de aceite.
- Não coloque senhas, chaves ou o arquivo `.env` no repositório.
- Nos commits, use só o autor configurado no Git. Não adicione linhas de coautoria.
