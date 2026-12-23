# Onde estou e para onde vou

Mostra em que ponto o projeto parou, qual é a tarefa atual e o que vem depois. Os detalhes de cada tarefa ficam no [Backlog](DEVELOPMENT_BACKLOG.md). Se os dois divergirem sobre o andamento, vale este arquivo.

## Agora

- **Último commit de código conferido:** `979247e` (01/10/2026)
- **Sprint:** 1 de 10, Preparar o terreno
- **Tarefa atual:** EMS-1, Alinhar as variáveis do usuário inicial
- **Tarefas concluídas:** 0 de 48

O backlog foi reorganizado em 23/12/2026. A contagem recomeçou, mas o código que já existe continua valendo.

## Próximas tarefas

| Ordem | Tarefa | Já existe no código | O que falta |
| --- | --- | --- | --- |
| 1 | EMS-1, variáveis do usuário inicial | Seed com outros nomes | Usar os nomes da DEC-023 e criar só o administrador |
| 2 | EMS-2, build e dependências | SDK fixado e auditoria de 01/10/2026 | Refazer a auditoria e decidir sobre o `Microsoft.OpenApi` |
| 3 | EMS-3, rodar do zero | Docker Compose e guia de configuração | Conferir o passo a passo com um banco vazio |
| 4 | EMS-4, primeiro teste unitário | `PasswordHasher` e projeto xUnit vazio | Os testes |
| 5 | EMS-5, build e testes no pull request | Nada | O workflow |

### Adiantado, mas ainda não concluído

Não refazer: completar quando a vez da tarefa chegar.

| O que existe | Completa em |
| --- | --- |
| Emissão do token JWT | EMS-6 |
| Entidade `User`, tabela e migration | EMS-7 |
| Rota de login | EMS-9 e EMS-10 |
| Classes de configuração de CORS, headers e limite de requisições | EMS-16 e EMS-17 |
| Projeto do frontend com as bibliotecas instaladas | EMS-19 e EMS-20 |

## Caminho até o projeto ficar pronto

- [ ] **1. Preparar o terreno** (EMS-1 a EMS-5)
- [ ] **2. Login no backend** (EMS-6 a EMS-11)
- [ ] **3. Sessão e segurança** (EMS-12 a EMS-18)
- [ ] **4. Tela de login** (EMS-19 a EMS-24)
- [ ] **5. Clientes** (EMS-25 a EMS-31)
- [ ] **6. Usuários** (EMS-32 a EMS-34)
- [ ] **7. Produtos** (EMS-35 a EMS-36)
- [ ] **8. Pedidos** (EMS-37 a EMS-42)
- [ ] **9. Dashboard** (EMS-43 a EMS-44)
- [ ] **10. Entrega** (EMS-45 a EMS-48)

**Primeiro ponto para mostrar a alguém:** fim da EMS-24, com o login completo da tela ao banco.

**O projeto está pronto** quando a EMS-48 fechar.

## Como atualizar depois de cada commit

1. Ver o que mudou desde o último commit conferido: `git log --oneline 979247e..HEAD` (trocar pelo hash atual).
2. Comparar a mudança com os critérios de aceite da tarefa no backlog.
3. Marcar aqui o que ficou pronto. Código escrito sem teste, quando a tarefa pede teste, não conta como concluído.
4. Se a tarefa fechou, marcar os critérios dela no backlog, mover a próxima para "Agora" e atualizar a contagem.
5. Atualizar o hash do último commit conferido.
