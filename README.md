# API de Tarefas

**Aluno(a):** Victor Hugo Gonçalves Vichi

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
| GET | `/tarefas` | Lista todas as tarefas (aceita filtros `status` e `prioridade`) | 200 |
| GET | `/tarefas/:id` | Busca uma tarefa pelo id | 200 |
| POST | `/tarefas` | Cadastra uma nova tarefa | 201 |
| PUT | `/tarefas/:id` | Atualiza todos os dados de uma tarefa | 200 |
| PATCH | `/tarefas/:id` | Atualiza parcialmente uma tarefa | 200 |
| DELETE | `/tarefas/:id` | Apaga uma tarefa | 204 |
| GET | `/categorias` | Lista todas as categorias | 200 |
| GET | `/categorias/:id` | Busca uma categoria pelo id | 200 |
| POST | `/categorias` | Cadastra uma nova categoria | 201 |
| PUT | `/categorias/:id` | Atualiza o nome de uma categoria | 200 |
| PATCH | `/categorias/:id` | Atualiza o nome de uma categoria | 200 |
| DELETE | `/categorias/:id` | Apaga uma categoria | 204 |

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

- **O que aprendi:** A estruturar uma API REST no padrão MVC com Node.js, Express e MySQL, relacionando tabelas com chave estrangeira (FOREIGN KEY), usando LEFT JOIN para trazer dados relacionados e tratando erros do banco no middleware para retornar os status HTTP corretos 
- **O que foi mais difícil:** Entender a ordem dos middlewares e como capturar os erros certos no tratarErros.js antes do 500 para devolver 400 ou 409 em vez de erro interno do servidor
- **O que eu faria diferente:** Teria testado as rotas e validado o script SQL logo após cada etapa pequena, em vez de deixar para conferir tudo de uma vez
