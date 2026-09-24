| Atividade | Descrição | Arquivos Modificados / Criados |
| :--- | :--- | :--- |
| **Atividade 1** | Criação de novos cartões em coluna específica via `POST /cards` com redirecionamento PRG. | `src/cards/CardController.ts`, `src/views/board/index.ejs` |
| **Atividade 2** | Movimentação de cartões entre colunas via `POST /cards/:id/move`. | `src/cards/CardController.ts`, `src/cards/Card.ts`, `src/views/board/index.ejs` |
| **Atividade 3** | Edição de título, descrição e prioridade via `POST /cards/:id/update`. | `src/cards/CardController.ts`, `src/cards/Card.ts`, `src/views/board/index.ejs` |
| **Atividade 4** | Exclusão de cartões via `POST /cards/:id/delete` com diálogo nativo de confirmação (`confirm()`). | `src/cards/CardController.ts`, `src/views/board/index.ejs` |
| **Atividade 5** | Limite de WIP (*Work in Progress*) com bloqueio HTTP 409 (*Conflict*) no `move` e no `create`. | `src/cards/CardController.ts`, `src/cards/errors.ts`, `src/shared/errorHandler.ts` |
| **Atividade 6** | Prevenção de cartões com títulos duplicados na mesma coluna (HTTP 409 Conflict). | `src/cards/CardRepository.ts`, `src/cards/CardController.ts` |
| **Atividade 7** | Criação dinâmica de novas colunas com limite opcional de WIP via `POST /columns`. | `src/boards/Board.ts`, `src/boards/BoardController.ts`, `src/views/board/index.ejs` |
| **Atividade 8** | Página dedicada para exibição dos detalhes de um cartão (`GET /cards/:id`). | `src/cards/CardController.ts`, `src/cards/cardView.ts`, `src/views/cards/show.ejs` |
| **Atividade 9** | Mecanismo de busca global de cartões por título com filtro *case-insensitive* (`GET /cards/search`). | `src/cards/CardController.ts`, `src/views/cards/search.ejs` |
| **Atividade 10** | Desacoplamento estrutural aplicando Inversão de Dependência (DIP) com `ColumnChecker`. | `src/cards/ColumnChecker.ts`, `src/boards/BoardColumnChecker.ts`, `src/server.ts` |
| **Atividade 11** | Suporte a múltiplos quadros isolados com rotas parametrizadas (`/boards/:boardId`). | `src/boards/BoardRepository.ts`, `src/routes.ts`, `src/views/board/index.ejs` |

---

## 🧪 Suíte de Testes e Relatório de Cobertura

A cobertura de código cobre 100% de linhas, ramificações, funções e instruções:

```bash
# Executar a suíte de testes completa
npm test

# Executar a verificação com relatório de cobertura
npm run test:coverage