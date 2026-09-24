# 📌 Documentação do Projeto: Kanban MVC em TypeScript

Bem-vindo à documentação oficial do projeto **Kanban Web**. Esta aplicação foi desenvolvida com foco em boas práticas de engenharia de software, aderência ao padrão arquitetural **MVC (Model-View-Controller)**, desacoplamento via **Ports & Adapters (Inversão de Dependência)** e cobertura total de testes automatizados.

---

## 🚀 Tecnologias Utilizadas

- **Linguagem:** [TypeScript](https://www.typescriptlang.org/) (ESM nativo)
- **Backend / Servidor:** [Node.js](https://nodejs.org/) com [Express](https://expressjs.com/)
- **Renderização e Interface:** [EJS](https://ejs.co/) (Embedded JavaScript) + [Tailwind CSS](https://tailwindcss.com/)
- **Testes & Cobertura:** [Vitest](https://vitest.dev/) + [Supertest](https://github.com/ladjs/supertest)
- **Padrões de Fluxo:** Post/Redirect/Get (PRG) e Ports & Adapters (DIP)

---

## 🏛️ Arquitetura e Decisões de Design

A aplicação segue uma divisão clara de responsabilidades:

- **Model (`src/boards`, `src/cards`):** Entidades (`Board`, `Column`, `Card`) com encapsulamento estrito e regras de domínio invariantes. A persistência é gerenciada por repositórios desacoplados (`BoardRepository`, `CardRepository`).
- **View (`src/views`):** Templates EJS que recebem ViewModels pré-formatados, desacoplando a interface das entidades de domínio diretas.
- **Controller (`src/boards/BoardController.ts`, `src/cards/CardController.ts`):** Orquestram o fluxo de dados, interpretam as requisições HTTP e definem as respostas ou redirecionamentos.
- **Ports & Adapters:** Para evitar dependência circular entre módulos, o `CardController` não consome o repositório de quadros diretamente. Ele depende da porta (interface) `ColumnChecker`, implementada pelo adaptador `BoardColumnChecker`.

---

## 📋 Atividades Implementadas

| Atividade | Descrição | Arquivos-Chave |
| :--- | :--- | :--- |
| **Atividade 1** | Criação de novos cartões em colunas específicas via `POST /cards`. | `CardController.ts`, `index.ejs` |
| **Atividade 2** | Movimentação de cartões entre colunas via `POST /cards/:id/move`. | `Card.ts`, `CardController.ts`, `index.ejs` |
| **Atividade 3** | Edição de título, descrição e prioridade via `POST /cards/:id/update`. | `CardController.ts`, `index.ejs` |
| **Atividade 4** | Exclusão de cartões com confirmação de segurança via `POST /cards/:id/delete`. | `CardController.ts`, `index.ejs` |
| **Atividade 5** | Limite de WIP (*Work in Progress*) com bloqueio HTTP 409. | `CardController.ts`, `errors.ts` |
| **Atividade 6** | Prevenção de cartões com títulos duplicados na mesma coluna (409 Conflict). | `CardRepository.ts`, `CardController.ts` |
| **Atividade 7** | Criação dinâmica de novas colunas com limite de WIP opcional via `POST /columns`. | `Board.ts`, `BoardController.ts`, `index.ejs` |

---

## 🧪 Suíte de Testes e Cobertura

O projeto adota testes em múltiplos níveis (Unitários, Integração e End-to-End) garantindo **100% de cobertura** de branches, statements, funções e linhas:

```bash
# Executar todos os testes
npm test

# Executar testes com relatório detalhado de cobertura
npm run test:coverage

-------------------|---------|----------|---------|---------|-------------------
File               | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s 
-------------------|---------|----------|---------|---------|-------------------
All files          |     100 |      100 |     100 |     100 |                   
 src               |     100 |      100 |     100 |     100 |                   
 src/boards        |     100 |      100 |     100 |     100 |                   
 src/cards         |     100 |      100 |     100 |     100 |                   
 src/shared        |     100 |      100 |     100 |     100 |                   
-------------------|---------|----------|---------|---------|-------------------

