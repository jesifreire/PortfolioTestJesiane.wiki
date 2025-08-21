# 🧪 Rastreabilidade com Testes Automatizados (Cypress e k6)

**Legenda:** ✅ Coberto | ❌ Não coberto | ◐ Cobertura parcial | N/A Não aplicável

| User Story | Cypress | k6 | Observações de Cobertura |
|------------|:------:|:--:|---------------------------|
| **US 1.1 — Cadastro de Usuário** | ✅ | ✅ | `registerAndLogin()` + **POST /user** (200) |
| **US 1.2 — Login de Usuário** | ✅ | ✅ | Re-login após logout + **POST /login** (200) |
| **US 2.1 — Cadastro de Categorias** | ❌ | ❌ | Cypress seleciona **Cardio** já existente; não há criação em teste |
| **US 2.2 — Gerenciar Exercícios (Add/Edit/Del)** | ✅ | ✅ | Adicionar/Editar (prompt)/Excluir (confirm) + **POST /exercises** (200) |
| **US 2.3 — Seleção de Exercício da Lista** | ✅ | N/A | Seleção em `#exercise-select` |
| **US 3.1 — Registro de Exercício** | ✅ | ✅ | Categoria, dificuldade, dia, duração + **POST /records** (200) |
| **US 3.2 — Exercícios Recentes** | ✅ | N/A | Verifica `#recent-list` contém exercício registrado |
| **US 3.3 — Cálculo de Progresso** | ❌ | ❌ | Não há asserções de totais/minutos |
| **US 3.4 — Gráfico Semanal** | ❌ | ❌ | Não há asserções do gráfico/atualização |
| **US 4.1 — Persistência Temporária** | ◐ | ❌ | Usa dados após cadastro no mesmo fluxo; **não testa refresh** |
| **US 4.2 — Página Única** | ◐ | ❌ | Fluxos em `index.html` (cobertura indireta) |

---