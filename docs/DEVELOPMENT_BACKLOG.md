# Backlog — Sistema de Gestão Empresarial

> **O que construir:** [Especificação](../Especificacao_Sistema_Gestao_Empresarial.md)
> **Como foi decidido:** [Decisões](decisions/README.md)
> **Onde estou agora:** [STATUS.md](STATUS.md)

As tarefas são escritas como as de um time: o problema, o que precisa estar verdadeiro no final e como provar. O jeito de resolver fica com quem desenvolve.

## Como o trabalho anda

1. Pegar a primeira tarefa da fila que não dependa de outra em aberto.
2. Ler a tarefa e as decisões citadas. Se algo não estiver claro, perguntar antes de codar.
3. Criar uma branch, por exemplo `feature/EMS-10-regras-do-login` ou `fix/EMS-9-resposta-do-login`.
4. Desenvolver junto com os testes, em commits pequenos.
5. Abrir um pull request contando o que mudou, por quê e como testar.
6. Passar pelo code review e corrigir o que for pedido.
7. Fazer o merge e atualizar o [STATUS.md](STATUS.md).

## Quando uma tarefa está pronta

- [ ] Todos os critérios de aceite foram conferidos.
- [ ] Os testes pedidos existem, passam e falhariam se o código estivesse errado.
- [ ] Build e lint passam.
- [ ] A documentação afetada foi atualizada.
- [ ] Não há senha, chave ou `.env` no commit.
- [ ] O pull request foi revisado.

## Regras que valem para todas

- Backend: a regra de negócio fica em Domain ou Application, o banco e a criptografia em Infrastructure, e o HTTP em Api.
- Quem autoriza é a API. Esconder um botão não protege nada.
- A especificação e as decisões mandam. O que não estiver definido vira pergunta.
- Tamanhos: **P** é pequena, **M** é média e **G** é grande. Uma tarefa G pode ser dividida ao começar.

## Fila

### Sprint 1 — Preparar o terreno

**Objetivo:** Qualquer pessoa do time consegue baixar, configurar, compilar e testar o backend.

| Tarefa | Tipo | Título | Tamanho | Depende de |
| --- | --- | --- | --- | --- |
| EMS-1 | Correção | Alinhar as variáveis do usuário inicial | P | nenhuma |
| EMS-2 | Técnica | Validar o build e auditar as dependências | P | nenhuma |
| EMS-3 | Técnica | Rodar o backend do zero na máquina local | P | EMS-1, EMS-2 |
| EMS-4 | Técnica | Criar o primeiro teste unitário: PasswordHasher | P | EMS-2 |
| EMS-5 | Técnica | Rodar build e testes a cada pull request | P | EMS-4 |

### Sprint 2 — Login no backend

**Objetivo:** A API autentica com segurança, e cada regra do login tem teste.

| Tarefa | Tipo | Título | Tamanho | Depende de |
| --- | --- | --- | --- | --- |
| EMS-6 | Bug | A validade do token ignora a configuração | P | EMS-4 |
| EMS-7 | História | Restringir os perfis a ADMIN e OPERATOR | P | EMS-4 |
| EMS-8 | História | Padronizar as respostas de erro da API | M | EMS-4 |
| EMS-9 | Bug | O login revela quais e-mails estão cadastrados | P | EMS-8 |
| EMS-10 | História | Completar as regras do login | M | EMS-6, EMS-7, EMS-9 |
| EMS-11 | Técnica | Testar o login com um PostgreSQL de verdade | M | EMS-1, EMS-10 |

### Sprint 3 — Sessão e segurança

**Objetivo:** O usuário continua conectado com segurança, e cada perfil acessa só o que pode.

| Tarefa | Tipo | Título | Tamanho | Depende de |
| --- | --- | --- | --- | --- |
| EMS-12 | História | Guardar e renovar a sessão do usuário | M | EMS-11 |
| EMS-13 | História | Entregar a sessão por cookies seguros | G | EMS-12 |
| EMS-14 | História | Sair do sistema | P | EMS-13 |
| EMS-15 | História | Controlar o acesso por perfil | M | EMS-13 |
| EMS-16 | Técnica | Aplicar CORS, HTTPS e headers de segurança | M | EMS-11 |
| EMS-17 | Técnica | Limitar tentativas de acesso | P | EMS-13 |
| EMS-18 | Técnica | Registrar o que acontece em cada requisição | P | EMS-8, EMS-10 |

### Sprint 4 — Tela de login

**Objetivo:** O usuário entra e sai pelo navegador. Primeira entrega para mostrar.

| Tarefa | Tipo | Título | Tamanho | Depende de |
| --- | --- | --- | --- | --- |
| EMS-19 | Técnica | Preparar os testes do frontend | P | nenhuma |
| EMS-20 | História | Montar a estrutura das telas | M | EMS-19 |
| EMS-21 | História | Conectar o frontend à API | P | EMS-8, EMS-13, EMS-19 |
| EMS-22 | História | Manter o usuário conectado no navegador | M | EMS-14, EMS-20, EMS-21 |
| EMS-23 | História | Entrar no sistema pela tela de login | M | EMS-15, EMS-16, EMS-17, EMS-22 |
| EMS-24 | Técnica | Testar o login de ponta a ponta | M | EMS-23 |

### Sprint 5 — Clientes

**Objetivo:** ADMIN e OPERATOR cadastram e consultam clientes PF e PJ.

| Tarefa | Tipo | Título | Tamanho | Depende de |
| --- | --- | --- | --- | --- |
| EMS-25 | História | Definir as regras de cliente PF e PJ | M | EMS-7 |
| EMS-26 | História | Cadastrar e consultar um cliente pela API | M | EMS-11, EMS-15, EMS-25 |
| EMS-27 | História | Listar e filtrar clientes pela API | M | EMS-26 |
| EMS-28 | História | Editar e excluir clientes pela API | P | EMS-26 |
| EMS-29 | História | Ver a lista de clientes na tela | M | EMS-23, EMS-27 |
| EMS-30 | História | Cadastrar, editar e excluir clientes na tela | M | EMS-28, EMS-29 |
| EMS-31 | Técnica | Testar o fluxo de clientes de ponta a ponta | P | EMS-24, EMS-30 |

### Sprint 6 — Usuários

**Objetivo:** O ADMIN controla quem acessa o sistema.

| Tarefa | Tipo | Título | Tamanho | Depende de |
| --- | --- | --- | --- | --- |
| EMS-32 | História | Consultar usuários pela API | P | EMS-15, EMS-27 |
| EMS-33 | História | Cadastrar, editar e excluir usuários pela API | G | EMS-32 |
| EMS-34 | História | Gerenciar usuários na tela | M | EMS-30, EMS-33 |

### Sprint 7 — Produtos

**Objetivo:** O catálogo está pronto para ser usado nos pedidos.

| Tarefa | Tipo | Título | Tamanho | Depende de |
| --- | --- | --- | --- | --- |
| EMS-35 | História | Manter produtos pela API | M | EMS-27, EMS-28 |
| EMS-36 | História | Manter produtos na tela | M | EMS-30, EMS-35 |

### Sprint 8 — Pedidos

**Objetivo:** O operador registra pedidos e acompanha o andamento.

| Tarefa | Tipo | Título | Tamanho | Depende de |
| --- | --- | --- | --- | --- |
| EMS-37 | História | Definir as regras de pedido | M | EMS-25, EMS-35 |
| EMS-38 | História | Registrar um pedido pela API | G | EMS-26, EMS-37 |
| EMS-39 | História | Consultar pedidos pela API | M | EMS-38 |
| EMS-40 | História | Editar o pedido e mudar o status pela API | M | EMS-39 |
| EMS-41 | História | Consultar pedidos na tela | M | EMS-30, EMS-39 |
| EMS-42 | História | Registrar e acompanhar um pedido na tela | G | EMS-36, EMS-40, EMS-41 |

### Sprint 9 — Dashboard

**Objetivo:** A gestão vê os números do negócio ao entrar.

| Tarefa | Tipo | Título | Tamanho | Depende de |
| --- | --- | --- | --- | --- |
| EMS-43 | História | Calcular os indicadores pela API | M | EMS-39 |
| EMS-44 | História | Mostrar os indicadores na tela | P | EMS-23, EMS-43 |

### Sprint 10 — Entrega

**Objetivo:** O sistema está funcionando, documentado e pronto para apresentar.

| Tarefa | Tipo | Título | Tamanho | Depende de |
| --- | --- | --- | --- | --- |
| EMS-45 | Técnica | Revisar a segurança e a suíte de testes | M | EMS-18, EMS-34, EMS-42, EMS-44 |
| EMS-46 | Técnica | Completar o pipeline | P | EMS-45 |
| EMS-47 | Técnica | Fechar a documentação | P | EMS-45 |
| EMS-48 | Técnica | Validar e publicar a versão 1.0 | P | EMS-46, EMS-47 |

### Entregas que já dá para mostrar

| Entrega | Fim de | O que funciona |
| --- | --- | --- |
| 1 | EMS-24 | Login completo, da tela ao banco, com testes |
| 2 | EMS-31 | Primeiro cadastro completo, o de clientes |
| 3 | EMS-42 | Cadastros e pedidos |
| Versão 1.0 | EMS-48 | Sistema inteiro |

## Perguntas em aberto

Precisam de resposta antes da tarefa indicada.

| Pergunta | Antes de |
| --- | --- |
| Qual custo usar no BCrypt? A DEC-010 não define. | EMS-4 |
| O que responder a um logout repetido? | EMS-14 |
| Dois produtos podem ter o mesmo nome? | EMS-35 |
| O que fazer se o mesmo pedido for enviado duas vezes? | EMS-38 |

## Tarefas

# Sprint 1 — Preparar o terreno

## EMS-1 — Alinhar as variáveis do usuário inicial

**Tipo:** Correção · **Tamanho:** P · **Depende de:** nenhuma · **Decisões:** DEC-010, DEC-023

Quem segue o `.env.example` não consegue subir a API: o exemplo e a documentação usam `ADMIN_SEED_*`, mas o código procura outros nomes.

**Critérios de aceite**

- [ ] Código, `.env.example` e `backend-configuration.md` usam `ADMIN_SEED_EMAIL` e `ADMIN_SEED_PASSWORD`.
- [ ] O seed cria só o administrador, com e-mail e senha vindos do ambiente, e só em Development/Test.
- [ ] Se faltar uma variável, a mensagem de erro diz qual é, sem mostrar valores.
- [ ] A observação sobre nomes diferentes sai da documentação.

**Testes**

- Conferência manual: banco vazio com e sem as variáveis. O teste automático vem na EMS-11.

**Fora desta tarefa:** Mudar o cadastro de usuários.

## EMS-2 — Validar o build e auditar as dependências

**Tipo:** Técnica · **Tamanho:** P · **Depende de:** nenhuma · **Decisões:** DEC-022

Existe um alerta de segurança alto no `Microsoft.OpenApi`, sem decisão desde 01/10/2026. O time precisa saber se corrige agora ou se aceita o risco por um tempo.

**Critérios de aceite**

- [ ] Restore e build passam com o SDK do `global.json`, e o resultado está registrado.
- [ ] A auditoria foi refeita e `dependency-findings.md` está com a data nova.
- [ ] O alerta do `Microsoft.OpenApi` tem uma decisão escrita, com o motivo.

**Testes**

- `dotnet restore`, `dotnet build` e `dotnet list package --vulnerable --include-transitive`.

**Fora desta tarefa:** Atualizar todos os pacotes de uma vez.

## EMS-3 — Rodar o backend do zero na máquina local

**Tipo:** Técnica · **Tamanho:** P · **Depende de:** EMS-1, EMS-2 · **Decisões:** DEC-011, DEC-020, DEC-023

Um colega novo deve conseguir rodar a API seguindo só a documentação.

**Critérios de aceite**

- [ ] O passo a passo cobre banco, segredos, migration e execução.
- [ ] Um login feito à mão retorna 200 com o administrador criado pelo seed.
- [ ] Sem a chave do JWT, a API não sobe e o erro é claro.
- [ ] Nenhuma senha ou chave real foi para o Git.
- [ ] A solução não aponta para arquivos que não existem em um clone novo, como o `.env`.

**Testes**

- Seguir o passo a passo com um banco vazio.

**Fora desta tarefa:** Publicar em servidor.

## EMS-4 — Criar o primeiro teste unitário: PasswordHasher

**Tipo:** Técnica · **Tamanho:** P · **Depende de:** EMS-2 · **Decisões:** DEC-010

O projeto de testes existe, mas está vazio. Começamos por uma classe pequena, que não depende de banco nem de internet.

**Critérios de aceite**

- [ ] `dotnet test` encontra e executa os testes.
- [ ] Os testes têm nomes que explicam o cenário e seguem Arrange/Act/Assert.
- [ ] O custo do BCrypt foi conferido e a escolha está registrada. A DEC-010 não define um número.
- [ ] O comando de teste está no README.

**Testes**

- Senha certa é aceita.
- Senha errada é recusada.
- O hash nunca é igual à senha.
- A mesma senha gera hashes diferentes.
- Entrada vazia tem comportamento definido.

**Fora desta tarefa:** Testes com banco.

## EMS-5 — Rodar build e testes a cada pull request

**Tipo:** Técnica · **Tamanho:** P · **Depende de:** EMS-4 · **Decisões:** DEC-021, DEC-022

O time quer saber que algo quebrou antes do merge, e não depois.

**Critérios de aceite**

- [ ] O GitHub Actions executa restore, build e testes do backend em pull requests e na `main`.
- [ ] Um teste quebrado deixa o pull request vermelho.
- [ ] Nenhum segredo aparece no arquivo ou nos logs.

**Testes**

- Abrir um pull request com um teste quebrado de propósito, ver falhar e corrigir.

**Fora desta tarefa:** Frontend, Playwright e publicação.

# Sprint 2 — Login no backend

## EMS-6 — A validade do token ignora a configuração

**Tipo:** Bug · **Tamanho:** P · **Depende de:** EMS-4 · **Decisões:** DEC-011

Ao mudar `AccessTokenMinutes` no `appsettings.json`, o token continua durando 15 minutos. O `ExpiresIn` da resposta também não acompanha.

**Critérios de aceite**

- [ ] A validade do token e o `ExpiresIn` seguem a configuração, com 15 minutos como valor do projeto.
- [ ] A tolerância de relógio também vem da configuração.
- [ ] Chave com menos de 32 bytes impede a API de subir, com erro claro.
- [ ] Existe um teste que falhava antes da correção e passa depois.

**Testes**

- O token leva `sub`, `email` e `role`, com emissor e audiência certos.
- Validade diferente na configuração muda o token.
- Token expirado ou com assinatura errada é recusado.

**Fora desta tarefa:** Refresh token.

## EMS-7 — Restringir os perfis a ADMIN e OPERATOR

**Tipo:** História · **Tamanho:** P · **Depende de:** EMS-4 · **Decisões:** DEC-003, DEC-004, DEC-010

Hoje o perfil é um texto livre, então um erro de digitação cria um perfil que não existe.

**Critérios de aceite**

- [ ] Só existem os perfis ADMIN e OPERATOR, com esses nomes também no banco e no token.
- [ ] E-mail é gravado em minúsculas e é único.
- [ ] Os limites do banco seguem a DEC-003: nome com até 120 caracteres e e-mail com até 254.
- [ ] Consultas normais não trazem usuário excluído.
- [ ] A migration aplica em banco vazio e em banco com o usuário inicial.

**Testes**

- Usuário válido.
- Perfil inválido.
- E-mail com maiúsculas.

**Fora desta tarefa:** Tela ou API de usuários.

## EMS-8 — Padronizar as respostas de erro da API

**Tipo:** História · **Tamanho:** M · **Depende de:** EMS-4 · **Decisões:** DEC-001, DEC-024

O frontend precisa tratar erros de um jeito só, e o suporte precisa localizar a requisição que falhou.

**Critérios de aceite**

- [ ] Erros saem em `application/problem+json`, com os campos da DEC-001.
- [ ] Erro de validação informa o campo.
- [ ] Toda resposta traz o `X-Correlation-ID`, recebido ou gerado, e ele também aparece no erro.
- [ ] Em produção, nenhum erro mostra stack trace.

**Testes**

- Mapeamento de 400, 401, 403, 404, 409 e 500.
- Correlation ID recebido e gerado.

**Fora desta tarefa:** Regras de cada módulo.

## EMS-9 — O login revela quais e-mails estão cadastrados

**Tipo:** Bug · **Tamanho:** P · **Depende de:** EMS-8 · **Decisões:** DEC-001

O QA percebeu que a resposta para e-mail inexistente é diferente da resposta para senha errada. Com isso, dá para descobrir quem tem conta.

**Critérios de aceite**

- [ ] Os dois casos retornam 401 com o mesmo conteúdo, fora o identificador da requisição.
- [ ] Existe um teste que falhava antes da correção e passa depois.

**Testes**

- E-mail inexistente e senha errada, comparando as duas respostas.

**Fora desta tarefa:** Bloqueio de conta por tentativas.

## EMS-10 — Completar as regras do login

**Tipo:** História · **Tamanho:** M · **Depende de:** EMS-6, EMS-7, EMS-9 · **Decisões:** DEC-003, DEC-010, DEC-019, DEC-024

Como usuário, quero entrar com meu e-mail e senha. Hoje a regra está dentro do controller e alguns casos não são tratados.

**Critérios de aceite**

- [ ] A regra do login fica na camada Application, e o controller cuida só do HTTP.
- [ ] Os dados de entrada têm um contrato próprio do projeto, com validação.
- [ ] O e-mail funciona com maiúsculas ou minúsculas.
- [ ] Usuário excluído não entra.
- [ ] Sucesso e falha geram registro de auditoria, sem senha nem token.

**Testes**

- Unitários com mock: sucesso, e-mail inexistente, senha errada e usuário excluído.
- Dados de entrada inválidos.

**Fora desta tarefa:** Refresh token e cookies.

## EMS-11 — Testar o login com um PostgreSQL de verdade

**Tipo:** Técnica · **Tamanho:** M · **Depende de:** EMS-1, EMS-10 · **Decisões:** DEC-020, DEC-023

Os mocks não mostram problema de banco, de migration nem de configuração. Precisamos de um teste que passe por tudo.

**Critérios de aceite**

- [ ] Os testes sobem um PostgreSQL próprio com Testcontainers e apagam só o que criaram.
- [ ] Um teste não interfere no outro.
- [ ] As migrations são aplicadas no banco de teste.
- [ ] Os testes também rodam no GitHub Actions.
- [ ] O pré-requisito do Docker está documentado.

**Testes**

- `POST /api/auth/login` com sucesso e com falha.
- Seed com variáveis, sem variáveis e com banco já preenchido.
- O `ApplicationDbContext` é criado pela API.

**Fora desta tarefa:** EF InMemory ou SQLite.

# Sprint 3 — Sessão e segurança

## EMS-12 — Guardar e renovar a sessão do usuário

**Tipo:** História · **Tamanho:** M · **Depende de:** EMS-11 · **Decisões:** DEC-012

O token de acesso dura 15 minutos. Sem renovação, o usuário teria que entrar de novo várias vezes por dia.

**Critérios de aceite**

- [ ] O refresh token é aleatório, dura sete dias e só o hash SHA-256 vai para o banco.
- [ ] Cada renovação troca o token e invalida o anterior.
- [ ] Token expirado, revogado ou já usado é recusado.
- [ ] Existe uma sessão ativa por usuário.

**Testes**

- Emitir, renovar, expirar, revogar e reutilizar.
- Duas renovações ao mesmo tempo.

**Fora desta tarefa:** Endpoints e tela.

## EMS-13 — Entregar a sessão por cookies seguros

**Tipo:** História · **Tamanho:** G · **Depende de:** EMS-12 · **Decisões:** DEC-012, DEC-013

Tokens no JSON podem ser lidos por um script malicioso. A sessão deve ficar em cookies que o JavaScript não lê.

**Critérios de aceite**

- [ ] Login e `POST /api/auth/refresh` gravam os cookies com `HttpOnly`, `Secure` e `SameSite=Lax`.
- [ ] Nenhuma resposta mostra tokens no JSON.
- [ ] A API reconhece a sessão pelo cookie.
- [ ] Requisições que alteram dados exigem a proteção CSRF.
- [ ] Os endpoints estão no OpenAPI.

**Testes**

- Atributos dos cookies.
- Refresh válido, ausente, expirado e revogado.
- Requisição com e sem CSRF.

**Fora desta tarefa:** Tela de login.

## EMS-14 — Sair do sistema

**Tipo:** História · **Tamanho:** P · **Depende de:** EMS-13 · **Decisões:** DEC-012, DEC-013

Como usuário, quero encerrar minha sessão ao sair de um computador compartilhado.

**Critérios de aceite**

- [ ] `POST /api/auth/logout` revoga a sessão e limpa os cookies.
- [ ] Depois do logout, o refresh é recusado.
- [ ] O comportamento de um segundo logout seguido está definido e documentado.

**Testes**

- Logout seguido de refresh.
- Logout repetido.
- Logout sem sessão.

**Fora desta tarefa:** Encerrar sessões em outros aparelhos.

## EMS-15 — Controlar o acesso por perfil

**Tipo:** História · **Tamanho:** M · **Depende de:** EMS-13 · **Decisões:** DEC-010, DEC-011

O OPERATOR trabalha com clientes, produtos, pedidos e dashboard. Só o ADMIN gerencia usuários.

**Critérios de aceite**

- [ ] Existem regras de acesso para cada perfil, prontas para uso nos módulos.
- [ ] Sem sessão válida, a resposta é 401. Com perfil insuficiente, é 403.
- [ ] Um endpoint novo exige login por padrão, a menos que seja marcado como público.

**Testes**

- Matriz com ADMIN, OPERATOR, sem sessão, sessão expirada e perfil inválido.

**Fora desta tarefa:** Esconder menus na tela.

## EMS-16 — Aplicar CORS, HTTPS e headers de segurança

**Tipo:** Técnica · **Tamanho:** M · **Depende de:** EMS-11 · **Decisões:** DEC-014, DEC-016

As configurações já são lidas na `Program`, mas ainda não têm efeito.

**Critérios de aceite**

- [ ] Só as origens aprovadas acessam a API com credenciais.
- [ ] A origem de produção vem de `FRONTEND_ORIGIN`.
- [ ] As respostas trazem todos os headers da DEC-016.
- [ ] HTTPS vale fora de Development, e HSTS só em produção.

**Testes**

- Origem permitida e origem recusada.
- Presença e valor de cada header.
- Comportamento por ambiente.

**Fora desta tarefa:** Escolher hospedagem.

## EMS-17 — Limitar tentativas de acesso

**Tipo:** Técnica · **Tamanho:** P · **Depende de:** EMS-13 · **Decisões:** DEC-015

Sem limite, um robô pode testar milhares de senhas por minuto.

**Critérios de aceite**

- [ ] Login e refresh aceitam 10 requisições por minuto por IP.
- [ ] As rotas autenticadas aceitam 120 por minuto por usuário.
- [ ] Acima do limite, a resposta é 429 com `Retry-After`.
- [ ] Os limites vêm da configuração.

**Testes**

- Dentro do limite, acima dele e depois da janela.

**Fora desta tarefa:** Bloqueio permanente de IP.

## EMS-18 — Registrar o que acontece em cada requisição

**Tipo:** Técnica · **Tamanho:** P · **Depende de:** EMS-8, EMS-10 · **Decisões:** DEC-024

Quando algo falha, o time precisa investigar sem pedir ao usuário para repetir.

**Critérios de aceite**

- [ ] Cada requisição registra rota, status, tempo, correlation ID e usuário, quando houver.
- [ ] Senhas, tokens, chaves, conexão e documentos completos nunca aparecem nos logs.

**Testes**

- Um teste confere que dados sensíveis não vão para o log.

**Fora desta tarefa:** Ferramenta externa de monitoramento.

# Sprint 4 — Tela de login

## EMS-19 — Preparar os testes do frontend

**Tipo:** Técnica · **Tamanho:** P · **Depende de:** nenhuma · **Decisões:** DEC-021, DEC-022

As telas vão nascer com testes, então a base vem antes delas.

**Critérios de aceite**

- [ ] Vitest e React Testing Library estão configurados.
- [ ] `npm test` executa um teste de renderização.
- [ ] O pull request também roda lint, testes e build do frontend.
- [ ] A versão do Node está fixada.

**Testes**

- Renderização do `App`.

**Fora desta tarefa:** Playwright.

## EMS-20 — Montar a estrutura das telas

**Tipo:** História · **Tamanho:** M · **Depende de:** EMS-19 · **Decisões:** DEC-018

O frontend hoje mostra só um título. Precisamos das rotas, do tema e dos layouts para receber as páginas.

**Critérios de aceite**

- [ ] As rotas da DEC-018 existem, com páginas provisórias.
- [ ] Há um layout público e um para a área logada.
- [ ] Rota desconhecida mostra página não encontrada.
- [ ] Um erro inesperado mostra uma mensagem, e não uma tela branca.

**Testes**

- Rota conhecida, rota desconhecida e erro de renderização.

**Fora desta tarefa:** Conteúdo dos módulos.

## EMS-21 — Conectar o frontend à API

**Tipo:** História · **Tamanho:** P · **Depende de:** EMS-8, EMS-13, EMS-19 · **Decisões:** DEC-001, DEC-013

Todas as telas vão chamar a API do mesmo jeito e tratar os erros do mesmo jeito.

**Critérios de aceite**

- [ ] O endereço da API vem do ambiente.
- [ ] As chamadas enviam os cookies e a proteção CSRF.
- [ ] Os erros da API viram um formato único para as telas.

**Testes**

- Sucesso, 400, 401, 403, 404, 409, 429, 500 e falha de rede, com a API simulada.

**Fora desta tarefa:** Telas.

## EMS-22 — Manter o usuário conectado no navegador

**Tipo:** História · **Tamanho:** M · **Depende de:** EMS-14, EMS-20, EMS-21 · **Decisões:** DEC-012, DEC-013

Ao atualizar a página ou passar dos 15 minutos, o usuário não deve perder o trabalho.

**Critérios de aceite**

- [ ] A aplicação sabe se há sessão e qual é o perfil.
- [ ] Um 401 tenta renovar uma vez só, mesmo com várias chamadas ao mesmo tempo.
- [ ] Se a renovação falhar, a sessão é limpa e o usuário volta ao login.
- [ ] Nenhum token é lido ou guardado pelo JavaScript.

**Testes**

- Login, logout, renovação com sucesso, renovação com falha e chamadas simultâneas.

**Fora desta tarefa:** Layout da tela de login.

## EMS-23 — Entrar no sistema pela tela de login

**Tipo:** História · **Tamanho:** M · **Depende de:** EMS-15, EMS-16, EMS-17, EMS-22 · **Decisões:** DEC-003, DEC-018

Como usuário, quero informar e-mail e senha para acessar o sistema.

**Critérios de aceite**

- [ ] O formulário valida os campos antes de enviar.
- [ ] A tela mostra carregamento e erro, e não permite envio duplo.
- [ ] Depois do login, o usuário vai para o dashboard.
- [ ] Página protegida sem sessão leva ao login.
- [ ] OPERATOR não acessa `/users`.

**Testes**

- Campos inválidos, carregamento, erro e sucesso.
- Rota protegida com sessão, sem sessão e com perfil insuficiente.

**Fora desta tarefa:** Recuperar senha e criar conta.

## EMS-24 — Testar o login de ponta a ponta

**Tipo:** Técnica · **Tamanho:** M · **Depende de:** EMS-23 · **Decisões:** DEC-020

Queremos ter certeza de que tela, API e banco funcionam juntos.

**Critérios de aceite**

- [ ] O Playwright sobe o sistema com um banco isolado.
- [ ] O teste cobre entrar, errar a senha, sair e tentar voltar.
- [ ] Uma falha guarda imagem e trace.
- [ ] O comando está documentado.

**Testes**

- Os quatro fluxos acima.

**Fora desta tarefa:** Demais módulos.

# Sprint 5 — Clientes

## EMS-25 — Definir as regras de cliente PF e PJ

**Tipo:** História · **Tamanho:** M · **Depende de:** EMS-7 · **Decisões:** DEC-003, DEC-004, DEC-006

O comercial atende pessoas e empresas. Um documento inválido no cadastro vira problema no pedido.

**Critérios de aceite**

- [ ] O cliente é PF ou PJ.
- [ ] CPF e CNPJ são validados pelos dígitos verificadores e guardados só com números.
- [ ] Nome é obrigatório. E-mail e telefone são opcionais, com os limites da DEC-003.

**Testes**

- `Theory` com documentos válidos e inválidos, com e sem pontuação.
- Tipo inválido e campos fora do limite.

**Fora desta tarefa:** Endereço, crédito e consulta à Receita.

## EMS-26 — Cadastrar e consultar um cliente pela API

**Tipo:** História · **Tamanho:** M · **Depende de:** EMS-11, EMS-15, EMS-25 · **Decisões:** DEC-001, DEC-004, DEC-006, DEC-019

Como operador, quero cadastrar um cliente e abrir os dados dele depois.

**Critérios de aceite**

- [ ] A tabela de clientes nasce por uma migration.
- [ ] `POST /api/clients` e `GET /api/clients/{id}` funcionam para os dois perfis.
- [ ] Documento repetido retorna 409, mesmo que o outro cliente esteja excluído.
- [ ] Os endpoints estão no OpenAPI.

**Testes**

- Integração: PF, PJ, inválido, repetido, não encontrado e sem sessão.

**Fora desta tarefa:** Listagem.

## EMS-27 — Listar e filtrar clientes pela API

**Tipo:** História · **Tamanho:** M · **Depende de:** EMS-26 · **Decisões:** DEC-002, DEC-004

Com centenas de clientes, o operador precisa achar um rapidamente.

**Critérios de aceite**

- [ ] `GET /api/clients` pagina conforme a DEC-002.
- [ ] Filtra por texto, tipo e documento.
- [ ] Clientes excluídos não aparecem.
- [ ] O formato de página pode ser usado pelos outros módulos.

**Testes**

- Lista vazia, primeira página, página seguinte, filtros e limite de `pageSize`.

**Fora desta tarefa:** Exportar.

## EMS-28 — Editar e excluir clientes pela API

**Tipo:** História · **Tamanho:** P · **Depende de:** EMS-26 · **Decisões:** DEC-004, DEC-005

Dados mudam, e cadastros errados precisam sair da lista sem apagar o histórico.

**Critérios de aceite**

- [ ] `PUT` e `DELETE /api/clients/{id}` funcionam para os dois perfis.
- [ ] A exclusão só marca o cliente como excluído.
- [ ] Cliente excluído retorna 404 nas consultas normais.

**Testes**

- Edição válida, inválida e com documento de outro cliente.
- Exclusão seguida de consulta.

**Fora desta tarefa:** Restaurar excluídos.

## EMS-29 — Ver a lista de clientes na tela

**Tipo:** História · **Tamanho:** M · **Depende de:** EMS-23, EMS-27 · **Decisões:** DEC-002, DEC-018

Como operador, quero encontrar um cliente pela tela.

**Critérios de aceite**

- [ ] A lista tem busca, filtro de tipo e paginação.
- [ ] Carregamento, lista vazia, erro e tentar de novo estão visíveis.

**Testes**

- Lista, filtro, troca de página e os quatro estados.

**Fora desta tarefa:** Cadastro.

## EMS-30 — Cadastrar, editar e excluir clientes na tela

**Tipo:** História · **Tamanho:** M · **Depende de:** EMS-28, EMS-29 · **Decisões:** DEC-003, DEC-006

Como operador, quero manter o cadastro sem depender do time técnico.

**Critérios de aceite**

- [ ] O formulário se adapta a PF e PJ.
- [ ] Erros da API aparecem no campo certo, inclusive documento repetido.
- [ ] Excluir pede confirmação.
- [ ] A lista reflete a mudança.

**Testes**

- Envio válido e inválido, documento repetido, edição e confirmação de exclusão.

**Fora desta tarefa:** Importar planilha.

## EMS-31 — Testar o fluxo de clientes de ponta a ponta

**Tipo:** Técnica · **Tamanho:** P · **Depende de:** EMS-24, EMS-30 · **Decisões:** DEC-020

É o primeiro módulo completo e serve de modelo para os próximos.

**Critérios de aceite**

- [ ] O Playwright cadastra, busca, edita e exclui um cliente.
- [ ] O fluxo passa com ADMIN e com OPERATOR.

**Testes**

- O fluxo acima.

**Fora desta tarefa:** Outros módulos.

# Sprint 6 — Usuários

## EMS-32 — Consultar usuários pela API

**Tipo:** História · **Tamanho:** P · **Depende de:** EMS-15, EMS-27 · **Decisões:** DEC-002, DEC-003, DEC-004

Como administrador, quero ver quem tem acesso.

**Critérios de aceite**

- [ ] `GET /api/users` e `GET /api/users/{id}` funcionam só para ADMIN.
- [ ] A lista filtra por texto, perfil e excluídos.
- [ ] O hash da senha e os tokens nunca aparecem.

**Testes**

- Paginação, filtros, não encontrado, 401 e 403.
- Resposta sem dados sensíveis.

**Fora desta tarefa:** Tela.

## EMS-33 — Cadastrar, editar e excluir usuários pela API

**Tipo:** História · **Tamanho:** G · **Depende de:** EMS-32 · **Decisões:** DEC-003, DEC-004, DEC-010, DEC-012, DEC-024

Como administrador, quero dar, mudar e retirar acessos.

**Critérios de aceite**

- [ ] `POST`, `PUT` e `DELETE /api/users` funcionam só para ADMIN.
- [ ] A senha segue a DEC-010 e é guardada com BCrypt.
- [ ] E-mail repetido retorna 409.
- [ ] O último ADMIN ativo não pode ser excluído nem rebaixado.
- [ ] Trocar senha ou perfil, ou excluir, encerra a sessão do usuário.
- [ ] As mudanças geram auditoria.

**Testes**

- Unitários da regra do último ADMIN e da senha.
- Integração de cada operação, incluindo 403 e 409.

**Fora desta tarefa:** Recuperar senha.

## EMS-34 — Gerenciar usuários na tela

**Tipo:** História · **Tamanho:** M · **Depende de:** EMS-30, EMS-33 · **Decisões:** DEC-010, DEC-018

Como administrador, quero fazer tudo isso pela tela.

**Critérios de aceite**

- [ ] Lista, filtros, cadastro, edição e exclusão funcionam.
- [ ] OPERATOR não vê o menu nem acessa a página.
- [ ] A senha nunca é exibida.

**Testes**

- Lista, formulário, erros da API e bloqueio do OPERATOR.
- Playwright com ADMIN e OPERATOR.

**Fora desta tarefa:** Tela de perfil.

# Sprint 7 — Produtos

## EMS-35 — Manter produtos pela API

**Tipo:** História · **Tamanho:** M · **Depende de:** EMS-27, EMS-28 · **Decisões:** DEC-002, DEC-003, DEC-004, DEC-007

Como operador, quero manter o catálogo com preço correto. O MVP não controla estoque.

**Critérios de aceite**

- [ ] As cinco rotas de `/api/products` funcionam para os dois perfis.
- [ ] Preço é positivo e gravado com duas casas decimais.
- [ ] A lista tem paginação e busca.
- [ ] A exclusão só marca o produto como excluído.

**Testes**

- Unitários de preço e campos.
- Integração das cinco rotas e da precisão do preço.

**Fora desta tarefa:** Estoque, SKU e moeda.

## EMS-36 — Manter produtos na tela

**Tipo:** História · **Tamanho:** M · **Depende de:** EMS-30, EMS-35 · **Decisões:** DEC-007, DEC-018

Como operador, quero cadastrar e atualizar produtos pela tela.

**Critérios de aceite**

- [ ] Lista, busca, cadastro, edição e exclusão funcionam.
- [ ] O preço aparece em reais.
- [ ] Os estados de tela seguem o padrão de clientes.

**Testes**

- Lista, formulário, preço inválido e exclusão.
- Playwright do fluxo completo.

**Fora desta tarefa:** Fotos de produto.

# Sprint 8 — Pedidos

## EMS-37 — Definir as regras de pedido

**Tipo:** História · **Tamanho:** M · **Depende de:** EMS-25, EMS-35 · **Decisões:** DEC-004, DEC-005, DEC-007, DEC-008, DEC-009

É a regra mais importante do sistema: total errado vira prejuízo.

**Critérios de aceite**

- [ ] O pedido tem cliente, itens, total e um dos três status.
- [ ] Quantidade vai de 1 a 9.999, e o produto não se repete no pedido.
- [ ] O preço é copiado do produto na hora da venda.
- [ ] O total segue a DEC-007.
- [ ] Só Pendente pode mudar, e só para Concluído ou Cancelado.

**Testes**

- `Theory` com cálculos e limites.
- Todas as combinações de status.

**Fora desta tarefa:** Desconto, frete e pagamento.

## EMS-38 — Registrar um pedido pela API

**Tipo:** História · **Tamanho:** G · **Depende de:** EMS-26, EMS-37 · **Decisões:** DEC-005, DEC-007, DEC-009

Como operador, quero registrar a venda de vários produtos para um cliente.

**Critérios de aceite**

- [ ] `POST /api/orders` grava pedido e itens juntos ou não grava nada.
- [ ] O total é calculado no servidor.
- [ ] Cliente ou produto inexistente ou excluído é recusado.
- [ ] As tabelas usam `RESTRICT`, e excluir cliente ou produto mantém o histórico.

**Testes**

- Sucesso, produto repetido, quantidade inválida e falha no segundo item.
- Mudança de preço do produto não altera o pedido antigo.

**Fora desta tarefa:** Estoque.

## EMS-39 — Consultar pedidos pela API

**Tipo:** História · **Tamanho:** M · **Depende de:** EMS-38 · **Decisões:** DEC-002, DEC-004, DEC-005

Como operador, quero achar um pedido e ver os itens.

**Critérios de aceite**

- [ ] `GET /api/orders` e `GET /api/orders/{id}` funcionam para os dois perfis.
- [ ] A lista filtra por status, cliente e documento.
- [ ] Pedidos antigos continuam legíveis se o cliente ou o produto foi excluído.

**Testes**

- Paginação, filtros, detalhe, não encontrado e histórico com excluídos.

**Fora desta tarefa:** Relatórios.

## EMS-40 — Editar o pedido e mudar o status pela API

**Tipo:** História · **Tamanho:** M · **Depende de:** EMS-39 · **Decisões:** DEC-008, DEC-009

Como operador, quero corrigir um pedido pendente e marcar quando for concluído ou cancelado.

**Critérios de aceite**

- [ ] `PUT /api/orders/{id}` só aceita pedido Pendente e recalcula o total.
- [ ] `PATCH /api/orders/{id}/status` segue a DEC-008.
- [ ] Repetir o mesmo status não dá erro, e mudança proibida retorna 409.
- [ ] Duas alterações ao mesmo tempo não corrompem o pedido.

**Testes**

- Edição em cada status, matriz de status e concorrência.

**Fora desta tarefa:** Excluir pedido.

## EMS-41 — Consultar pedidos na tela

**Tipo:** História · **Tamanho:** M · **Depende de:** EMS-30, EMS-39 · **Decisões:** DEC-018

Como operador, quero acompanhar os pedidos do dia a dia.

**Critérios de aceite**

- [ ] A lista tem filtros e paginação.
- [ ] O detalhe mostra cliente, itens, status e total da API.

**Testes**

- Lista, filtros, detalhe e estados de tela.

**Fora desta tarefa:** Criar pedido.

## EMS-42 — Registrar e acompanhar um pedido na tela

**Tipo:** História · **Tamanho:** G · **Depende de:** EMS-36, EMS-40, EMS-41 · **Decisões:** DEC-008, DEC-009, DEC-018

Como operador, quero montar o pedido, conferir o total e mudar o status.

**Critérios de aceite**

- [ ] Dá para escolher o cliente e adicionar vários produtos.
- [ ] O total final é o que a API devolve.
- [ ] Só aparecem as mudanças de status permitidas.
- [ ] Se algo falhar, os dados digitados continuam na tela.

**Testes**

- Criação válida e inválida, erro da API e mudança de status.
- Playwright: criar, consultar e concluir um pedido.

**Fora desta tarefa:** Impressão.

# Sprint 9 — Dashboard

## EMS-43 — Calcular os indicadores pela API

**Tipo:** História · **Tamanho:** M · **Depende de:** EMS-39 · **Decisões:** DEC-004, DEC-007, DEC-017

Como gestor, quero ver totais confiáveis de clientes, produtos, pedidos e receita.

**Critérios de aceite**

- [ ] `GET /api/dashboard` retorna os sete indicadores da DEC-017 para os dois perfis.
- [ ] A receita soma só pedidos Concluído.
- [ ] Excluídos ficam de fora.
- [ ] Banco vazio retorna zeros.

**Testes**

- Cada indicador com dados conhecidos, banco vazio, excluídos e sem sessão.

**Fora desta tarefa:** Gráficos e filtro por período.

## EMS-44 — Mostrar os indicadores na tela

**Tipo:** História · **Tamanho:** P · **Depende de:** EMS-23, EMS-43 · **Decisões:** DEC-017, DEC-018

Como gestor, quero entender a situação em poucos segundos.

**Critérios de aceite**

- [ ] A tela inicial mostra os sete cards.
- [ ] A receita aparece em reais.
- [ ] Carregamento, vazio, erro e tentar de novo funcionam.

**Testes**

- Cards e estados de tela.
- Playwright confere os números depois de um pedido concluído.

**Fora desta tarefa:** Gráficos.

# Sprint 10 — Entrega

## EMS-45 — Revisar a segurança e a suíte de testes

**Tipo:** Técnica · **Tamanho:** M · **Depende de:** EMS-18, EMS-34, EMS-42, EMS-44 · **Decisões:** DEC-014, DEC-015, DEC-016, DEC-020, DEC-024

Antes de entregar, o time confere o sistema inteiro, e não só cada parte.

**Critérios de aceite**

- [ ] As auditorias do NuGet e do npm foram refeitas, e todo alerta alto tem correção ou decisão.
- [ ] Não há segredo no repositório, nos logs ou nas respostas.
- [ ] Toda rota tem teste de acesso por perfil.
- [ ] Testes repetidos ou instáveis foram corrigidos.

**Testes**

- Suítes completas do backend, do frontend e do Playwright.

**Fora desta tarefa:** Funcionalidades novas.

## EMS-46 — Completar o pipeline

**Tipo:** Técnica · **Tamanho:** P · **Depende de:** EMS-45 · **Decisões:** DEC-021, DEC-022

O pipeline deve barrar qualquer coisa que quebre o sistema.

**Critérios de aceite**

- [ ] O pull request roda build, testes, lint, auditoria e Playwright.
- [ ] Uma falha bloqueia o merge.
- [ ] Os relatórios ficam guardados na execução.

**Testes**

- Falha proposital em um pull request de teste.

**Fora desta tarefa:** Publicar em produção.

## EMS-47 — Fechar a documentação

**Tipo:** Técnica · **Tamanho:** P · **Depende de:** EMS-45 · **Decisões:** DEC-020, DEC-023

Quem abrir o repositório deve entender o sistema e conseguir rodá-lo.

**Critérios de aceite**

- [ ] O README explica o que é, como rodar e como testar.
- [ ] `architecture.md` descreve backend, banco e segurança.
- [ ] As rotas do OpenAPI conferem com as da API.
- [ ] Migrations, rollback e problemas comuns estão documentados.

**Testes**

- Seguir o README em um clone novo.

**Fora desta tarefa:** Mudar a especificação.

## EMS-48 — Validar e publicar a versão 1.0

**Tipo:** Técnica · **Tamanho:** P · **Depende de:** EMS-46, EMS-47 · **Decisões:** DEC-021, DEC-023

Última conferência antes de dizer que está pronto.

**Critérios de aceite**

- [ ] Os seis fluxos foram conferidos à mão: login, usuários, clientes, produtos, pedidos e dashboard.
- [ ] Cada requisito da especificação tem tarefa e teste.
- [ ] O que ficou pendente está escrito.
- [ ] A versão 1.0 está marcada no GitHub, com notas.

**Testes**

- Roteiro manual dos seis fluxos.

**Fora desta tarefa:** Hospedagem, que depende de uma decisão nova.

# Numeração antiga

As decisões citam os números antigos, de TASK-001 a TASK-060. O texto original está em [archive/backlog-2026-12.md](archive/backlog-2026-12.md), só para consulta.

| Antes | Agora |
| --- | --- |
| TASK-001 | concluída |
| TASK-002 | EMS-1, EMS-2 |
| TASK-003 | EMS-11 |
| TASK-004 | EMS-8, EMS-27 |
| TASK-005 | EMS-8, EMS-16, EMS-17, EMS-18 |
| TASK-006 | EMS-7 |
| TASK-007 | EMS-25 |
| TASK-008 | EMS-35 |
| TASK-009 | EMS-37 |
| TASK-010 | EMS-7, EMS-26, EMS-35, EMS-38 |
| TASK-011 | EMS-1, EMS-7, EMS-26, EMS-35, EMS-38 |
| TASK-012 | EMS-20 |
| TASK-013 | EMS-21 |
| TASK-014 | EMS-4, EMS-11 |
| TASK-015 | EMS-19, EMS-24 |
| TASK-016 | EMS-4 |
| TASK-017 | EMS-6 |
| TASK-018 | EMS-9, EMS-10, EMS-11, EMS-13 |
| TASK-019 | EMS-12 |
| TASK-020 | EMS-13 |
| TASK-021 | EMS-14 |
| TASK-022 | EMS-15 |
| TASK-023 | EMS-22 |
| TASK-024 | EMS-23 |
| TASK-025 | EMS-4, EMS-6 e EMS-9 a EMS-24 |
| TASK-026 | EMS-33 |
| TASK-027 | EMS-32 |
| TASK-028 | EMS-32, EMS-33 |
| TASK-029 | EMS-34 |
| TASK-030 | EMS-32 a EMS-34 |
| TASK-031 | EMS-25, EMS-26 |
| TASK-032 | EMS-26 a EMS-28 |
| TASK-033 | EMS-26 a EMS-28 |
| TASK-034 | EMS-29, EMS-30 |
| TASK-035 | EMS-25 a EMS-31, EMS-38 |
| TASK-036 | EMS-35 |
| TASK-037 | EMS-35, EMS-38 |
| TASK-038 | EMS-35 |
| TASK-039 | EMS-36 |
| TASK-040 | EMS-35, EMS-36, EMS-38 |
| TASK-041 | EMS-37 |
| TASK-042 | EMS-39 |
| TASK-043 | EMS-38 |
| TASK-044 | EMS-37, EMS-40 |
| TASK-045 | EMS-38 a EMS-40 |
| TASK-046 | EMS-41, EMS-42 |
| TASK-047 | EMS-37 a EMS-42 |
| TASK-048 | EMS-43 |
| TASK-049 | EMS-43 |
| TASK-050 | EMS-44 |
| TASK-051 | EMS-43, EMS-44 |
| TASK-052 | EMS-45 |
| TASK-053 | EMS-45 |
| TASK-054 | EMS-24, EMS-31, EMS-34, EMS-36, EMS-42, EMS-44 |
| TASK-055 | EMS-2, EMS-45 |
| TASK-056 | EMS-3, EMS-47 |
| TASK-057 | EMS-47 |
| TASK-058 | EMS-5, EMS-19, EMS-46 |
| TASK-059 | EMS-48 |
| TASK-060 | EMS-48 |
