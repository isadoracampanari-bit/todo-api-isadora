# API de Tarefas

**Aluno(a):** Isadora Costa Campanari

API de gestão de tarefas feita com Node.js, Express e MySQL, no padrão MVC.

## Como rodar

1. `npm install`
2. Copie o arquivo `.env.example` para `.env` e coloque a senha do seu MySQL.
3. No MySQL Workbench, abra e rode o arquivo `src/database/todo.sql` (raio ⚡).
4. `npm run dev` → o terminal mostra `Conectado ao MySQL!`.
5. Para conferir a API, em outro terminal: `npm run conferir`.

## Endpoints

| Método | Rota | O que faz | Status de sucesso |
|---|---|---|:---:|
| GET | /tarefas | Lista todas as tarefas (aceita `?status=` e `?prioridade=`) | 200 |
| GET | /tarefas/:id | Busca uma tarefa pelo id | 200 |
| POST | /tarefas | Cadastra uma tarefa | 201 |
| PUT | /tarefas/:id | Substitui todos os dados de uma tarefa | 200 |
| PATCH | /tarefas/:id | Altera só os campos enviados de uma tarefa | 200 |
| DELETE | /tarefas/:id | Apaga uma tarefa | 204 |
| GET | /categorias | Lista todas as categorias | 200 |
| GET | /categorias/:id | Busca uma categoria pelo id | 200 |
| POST | /categorias | Cadastra uma categoria | 201 |
| PUT | /categorias/:id | Altera o nome de uma categoria | 200 |
| PATCH | /categorias/:id | Altera o nome de uma categoria | 200 |
| DELETE | /categorias/:id | Apaga uma categoria (409 se ela tiver tarefas) | 204 |

## Diagrama de classes

![Diagrama de classes](docs/diagrama-classes.png)

---

# Acompanhamento do projeto

**Quadro usado:** GitHub Projects

## Sprint 1 — Tarefas

**Quadro no início:**

![Quadro no início do Sprint 1](docs/sprint1-inicio.png)

**Quadro no fim:**

![Quadro no fim do Sprint 1](docs/sprint1-fim.png)

**Placar do `npm run conferir`:** Sprint 1: 14 de 14 · Bônus: 2 de 5

## Sprint 2 — Categorias e relacionamento

**Quadro no início:**

![Quadro no início do Sprint 2](docs/sprint2-inicio.png)

**Quadro no fim:**

![Quadro no fim do Sprint 2](docs/sprint2-fim.png)

**Placar do `npm run conferir`:** Sprint 1: 14 de 14 · Sprint 2: 8 de 8 · Bônus: 5 de 5

## Reflexão final

- **O que aprendi:** Estruturar uma API seguindo a arquitetura MVC (separando rotas, controllers e services), relacionar tabelas no banco de dados usando chave estrangeira e `JOIN`, além de mapear erros do MySQL para os códigos de status HTTP adequados (como 400 e 409). Também entendi na prática o valor de manter um histórico de commits organizado por tarefa.
- **O que foi mais difícil:** O desenvolvimento do Sprint 2, especialmente na hora de integrar os dados da categoria na consulta das tarefas utilizando `JOIN` com `WHERE tarefas.id`, e de garantir as validações de integridade referencial entre as tabelas.
- **O que eu faria diferente:** Faria commits menores e mais frequentes, concluindo e validando cada história individualmente com o `npm run conferir` antes de avançar para a próxima etapa.
