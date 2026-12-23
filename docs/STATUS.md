# Onde estou e para onde vou

Mostra em que ponto o projeto parou, qual é a tarefa atual e o que vem depois. Os detalhes de cada tarefa ficam no [Development Backlog](DEVELOPMENT_BACKLOG.md). Se os dois divergirem sobre o andamento, vale este arquivo.

## Agora

- **Último commit de código conferido:** `979247e` (01/10/2026)
- **Fase:** 1 de 7, Foundation
- **Tarefa atual:** TASK-002, Configurar packages e ambiente do backend
- **Tarefas concluídas:** 1 de 60

### O que falta para fechar a TASK-002

- [ ] Usar os mesmos nomes de variáveis do seed no código, no `.env.example` e na documentação, conforme a [DEC-023](decisions/DEC-023.md).
- [ ] Corrigir a versão do SDK em `backend-configuration.md`, que está diferente da do `global.json`.
- [ ] Rodar a auditoria de dependências de novo e decidir o que fazer com o `Microsoft.OpenApi`.
- [ ] Rodar restore e build e anotar o resultado.

## Próximas tarefas

Quando a tarefa atual fechar, a de cima da lista vira a atual.

| Ordem | Tarefa | Já existe no código | O que falta |
| --- | --- | --- | --- |
| 1 | TASK-014, base de testes do backend | Projeto xUnit vazio | Primeiro teste, banco isolado e comando documentado |
| 2 | TASK-003, EF Core e Npgsql | `ApplicationDbContext` registrado | Teste que confirma o registro |
| 3 | TASK-004, contratos da API | Nada | Formato de erro, paginação e filtros |
| 4 | TASK-006, User e roles | Entidade `User` | Roles restritas a ADMIN e OPERATOR, e testes |
| 5 | TASK-007 a TASK-009, Client, Product e Order | Nada | Entidades e regras |
| 6 | TASK-010, relacionamentos | Mapeamento de `User` | Demais entidades e filtro de exclusão lógica |
| 7 | TASK-011, migration e seed | Migration de `users` e seed | Demais tabelas e seed conforme a DEC-023 |
| 8 | TASK-005, pipeline e segurança HTTP | Classes de configuração | Aplicar CORS, rate limit, headers e tratamento de erro |
| 9 | TASK-012, TASK-013 e TASK-015, base do frontend | Projeto Vite | Rotas, layouts, cliente da API e testes |

A TASK-014 vem cedo porque as tarefas seguintes pedem teste para serem fechadas.

### Adiantado, mas ainda não concluído

Este código é da fase 2 e já existe. Não refazer: completar quando a vez da tarefa chegar.

| Tarefa | O que falta |
| --- | --- |
| TASK-016, senha com BCrypt | Conferir o custo do hash e criar os testes |
| TASK-017, JWT | Ler a validade da configuração e criar os testes |
| TASK-018, login | Refresh token, bloqueio de usuário excluído, e-mail em minúsculas, erro padronizado e testes |

## Caminho até o projeto ficar pronto

- [ ] **1. Foundation** (TASK-002 a TASK-015): configuração, banco, base das telas e dos testes
- [ ] **2. Autenticação** (TASK-016 a TASK-025): login, refresh, logout e permissões
- [ ] **3. Cadastros** (TASK-026 a TASK-040): usuários, clientes e produtos
- [ ] **4. Pedidos** (TASK-041 a TASK-047)
- [ ] **5. Dashboard** (TASK-048 a TASK-051)
- [ ] **6. Qualidade** (TASK-052 a TASK-055): testes finais e segurança
- [ ] **7. Entrega** (TASK-056 a TASK-060): documentação, CI/CD e publicação

**Primeiro ponto para mostrar a alguém:** fim do módulo de clientes, na TASK-035. Ali já existe login, uma tela completa, API e testes.

**O projeto está pronto** quando a TASK-060 fechar.

## Como atualizar depois de cada commit

1. Ver o que mudou desde o último commit conferido: `git log --oneline 979247e..HEAD` (trocar pelo hash atual).
2. Comparar a mudança com os critérios de aceite da tarefa no backlog.
3. Marcar aqui o que ficou pronto. Código escrito sem teste, quando a tarefa pede teste, não conta como concluído.
4. Se a tarefa fechou, mover a próxima para "Agora" e atualizar o status dela no backlog.
5. Atualizar o hash do último commit conferido.
