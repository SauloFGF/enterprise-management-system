# Plano de Aprendizado

Uso este projeto para aprender construindo. Este arquivo diz o que quero desenvolver e como a IA deve me ajudar. A ordem do trabalho é a do [Development Backlog](DEVELOPMENT_BACKLOG.md), e este plano não muda as prioridades de lá.

## Como eu trabalho com a IA

1. A IA explica o conceito e indica um caminho.
2. Eu escrevo o código.
3. A IA revisa, como em um code review.
4. Eu tiro dúvidas, corrijo e só então fecho a tarefa.

### Regras para a IA

- Explicar o porquê antes do como, com um exemplo pequeno e fora do código do projeto.
- Não escrever a solução da tarefa. Se eu travar, dar uma dica de cada vez.
- Só mostrar a solução completa se eu pedir.
- Na revisão, separar o que é erro do que é melhoria ou gosto.
- Ao revisar testes, dizer qual cenário ficou de fora e se o teste falharia caso o código estivesse errado.
- Antes de fechar a tarefa, fazer duas ou três perguntas para eu responder com as minhas palavras.

## O que quero desenvolver

| Tema | Situação hoje | Quando entra |
| --- | --- | --- |
| Testes em .NET | Projeto xUnit criado, sem testes | Primeiro teste na EMS-4, depois junto com cada tarefa |
| Testes em React | Vitest e Testing Library ainda não instalados | Base na EMS-19, depois junto com cada tela |
| Testes de ponta a ponta | Playwright ainda não instalado | Base na EMS-24, depois um fluxo por módulo |
| CI/CD | Sem pipeline | Começa na EMS-5 e fecha na EMS-46 |

### Como os testes entram no desenvolvimento

- Seguir a ordem e as dependências do backlog. Não parar uma tarefa em andamento para adiantar testes.
- Quando a base de testes existir, cada funcionalidade nova já nasce com os seus testes.
- O que foi feito antes disso, como o login, ganha testes na tarefa que completa aquela parte.
- Uma tarefa só é considerada pronta quando os testes dela também estiverem.

## Testes unitários em .NET

**Quando:** começa na EMS-4, com o `PasswordHasher`. O token vem na EMS-6 e o login, na EMS-9 e na EMS-10.

**Estudar:** o que é teste unitário, Arrange/Act/Assert, `Fact` e `Theory`, e quando usar mock.

**Praticar:**

- [ ] `PasswordHasher`: a senha certa passa, a errada não, e o hash nunca é igual à senha.
- [ ] `JwtTokenService`: o token leva `sub`, `email` e `role`, com emissor e audiência corretos.
- [ ] `JwtTokenService`: a validade segue o valor configurado em `JwtOptions`.
- [ ] Login: com dados válidos, retorna 200.
- [ ] Login: e-mail inexistente e senha errada retornam exatamente a mesma resposta 401.

Se um teste falhar, primeiro descobrir se o erro está no teste ou no código.

**Sei que aprendi quando consigo explicar:** o que vale mockar, o que não vale, e por quê.

## Testes de integração em .NET

**Quando:** começa na EMS-11, com o login.

**Estudar:** diferença entre teste unitário e de integração, `WebApplicationFactory` e Testcontainers (ver [DEC-020](decisions/DEC-020.md)).

**Praticar:**

- [ ] Subir um PostgreSQL isolado para os testes.
- [ ] Testar `POST /api/auth/login` de ponta a ponta na API.
- [ ] Garantir que um teste não interfere no outro.

**Sei que aprendi quando consigo explicar:** por que o projeto não usa banco em memória nos testes.

## Testes em React

**Quando:** a base vem na EMS-19. A tela de login nasce com testes na EMS-23.

**Estudar:** Vitest, React Testing Library, e por que testar o que o usuário vê, e não o estado interno do componente.

**Praticar:**

- [ ] Configurar o ambiente e fazer o primeiro teste de renderização.
- [ ] Tela de login: validação dos campos, carregamento, erro da API e sucesso.
- [ ] Simular a API sem depender do backend.

**Sei que aprendi quando consigo explicar:** por que buscar elementos por papel ou texto é melhor do que por classe CSS.

## Um módulo completo com testes

**Quando:** no módulo de clientes, da EMS-25 à EMS-31. Aqui os testes são escritos junto com o código, do banco à tela.

- [ ] Regras de pessoa física e jurídica cobertas por testes unitários.
- [ ] API coberta por testes de integração, incluindo permissão e exclusão lógica.
- [ ] Tela coberta por testes de componente.

O fluxo no Playwright é a EMS-31. A execução automática no GitHub Actions começa na EMS-5.

## Registro

Uma linha por tarefa concluída, escrita por mim.

| Data | Tarefa | O que aprendi | O que ainda não está claro |
| --- | --- | --- | --- |
