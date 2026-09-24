# 📌 Documentação do Projeto: Kanban MVC em TypeScript

Aplicação web de gerenciamento de tarefas no estilo **Kanban** desenvolvida em **TypeScript** com **Express**, estruturada sob o padrão arquitetural **MVC (Model-View-Controller)**, com desacoplamento via **Ports & Adapters (Inversão de Dependência)**, aderência ao padrão **Post/Redirect/Get (PRG)** e suíte de testes automatizados com **100% de cobertura**.

---

## 🚀 Tecnologias Utilizadas

- **Linguagem:** [TypeScript](https://www.typescriptlang.org/) (ESM nativo)
- **Backend / Servidor:** [Node.js](https://nodejs.org/) com [Express](https://expressjs.com/)
- **Camada de Visão (View):** [EJS](https://ejs.co/) (Embedded JavaScript) estilizado com [Tailwind CSS](https://tailwindcss.com/)
- **Testes Automatizados:** [Vitest](https://vitest.dev/) com provedor de cobertura `@vitest/coverage-v8`
- **Testes de Integração HTTP:** [Supertest](https://github.com/ladjs/supertest)

---

## 🏛️ Arquitetura e Decisões de Design

A aplicação foi organizada com separação rígida de responsabilidades:

- **Model (`src/boards`, `src/cards`):** Entidades de domínio ricas (`Board`, `Column`, `Card`) com encapsulamento estrito (protegendo dados internos e permitindo alterações apenas por métodos de negócio como `rename()`, `changePriority()` e `changeColumn()`). A persistência é gerenciada por repositórios (`BoardRepository`, `CardRepository`).
- **View (`src/views`):** Templates EJS que consom ViewModels preparados (`boardView.ts`, `cardView.ts`), evitando expor métodos internos de domínio diretamente à camada de apresentação.
- **Controller (`src/boards/BoardController.ts`, `src/cards/CardController.ts`):** Orquestram o fluxo de entrada HTTP, acionam as validações de domínio e retornam instruções de renderização ou redirecionamento via padrão PRG.
- **Desacoplamento via Ports & Adapters (DIP):** Para evitar acoplamento direto entre os módulos `cards` e `boards`, o `CardController` depende da interface/porta `ColumnChecker`, implementada pelo adaptador `BoardColumnChecker`.

