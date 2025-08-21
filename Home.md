# 📌 Requisitos, Épicos, User Stories, Critérios de Aceite e Rastreabilidade de Testes

Este documento descreve os requisitos da aplicação, organizados em épicos, histórias de usuário, critérios de aceite e a rastreabilidade com os testes automatizados (Cypress e k6) **conforme o que está implementado hoje**.

---

## 📍 Épico 1: Autenticação de Usuário
**Descrição:** Garantir que o usuário consiga se cadastrar e acessar o sistema de forma segura, utilizando e-mail e senha.

---

### User Story 1.1 — Cadastro de Usuário
**Como** usuário,  
**quero** me cadastrar com e-mail válido e senha de 6 dígitos,  
**para** poder acessar a aplicação.  

**Critérios de Aceite:**
- O sistema deve validar que o e-mail está em formato válido.  
- A senha deve ter exatamente 6 caracteres numéricos.  
- Após cadastro bem-sucedido, os dados devem ser salvos em `localStorage`.  
- Se o e-mail já estiver cadastrado, deve exibir mensagem de erro.  

---

### User Story 1.2 — Login de Usuário
**Como** usuário,  
**quero** realizar login com meu e-mail e senha cadastrados,  
**para** acessar as funcionalidades do sistema.  

**Critérios de Aceite:**
- O sistema deve validar se o e-mail e a senha existem no `localStorage`.  
- Caso os dados estejam incorretos, deve exibir mensagem de erro.  
- Após login, o usuário deve visualizar a tela principal (**Dashboard**).  

---

## 📍 Épico 2: Gerenciamento de Exercícios
**Descrição:** Permitir que o usuário crie categorias, cadastre exercícios e registre suas práticas, organizando o histórico de treinos.

---

### User Story 2.1 — Cadastro de Categorias
**Como** usuário,  
**quero** criar categorias de exercícios (ex: Cardio, Força, Flexibilidade),  
**para** organizar meus treinos por tipo.  

**Critérios de Aceite:**
- O sistema deve permitir criar uma nova categoria.  
- O nome da categoria deve ser único.  
- As categorias criadas devem ser armazenadas no `localStorage`.  

> **Cobertura atual de testes:** não há criação de categoria via Cypress/k6; os testes usam uma categoria existente (“Cardio”).

---

### User Story 2.2 — Gerenciar Exercícios (Adicionar/Editar/Excluir)
**Como** usuário,  
**quero** adicionar um exercício informando apenas o **nome**, e depois poder **editar** ou **excluir**,  
**para** manter a lista de exercícios atualizada.  

**Critérios de Aceite:**
- Permitir **adicionar** exercício informando o nome pelo formulário de gerenciamento.  
- Exibir o exercício recém-adicionado na lista.  
- Permitir **editar** o nome do exercício (via diálogo de edição) e refletir a alteração na lista.  
- Permitir **excluir** um exercício com confirmação e removê-lo da lista.  

> **Observação:** o vínculo com categoria acontece no **registro do exercício**, não no cadastro/gerenciamento.

---

### User Story 2.3 — Seleção de Exercício da Lista
**Como** usuário,  
**quero** selecionar um exercício existente da lista (ou cadastrar um novo),  
**para** registrar minha prática.  

**Critérios de Aceite:**
- Exibir lista de exercícios cadastrados para seleção.  
- Permitir selecionar um exercício existente.  
- Permitir cadastrar manualmente um novo exercício (quando necessário).  

---

## 📍 Épico 3: Registro e Histórico de Exercícios
**Descrição:** Permitir que o usuário registre a execução de exercícios, visualize histórico recente e acompanhe métricas de progresso.

---

### User Story 3.1 — Registro de Exercício Realizado
**Como** usuário,  
**quero** registrar um exercício realizado informando seus detalhes,  
**para** acompanhar meu histórico de treinos.  

**Critérios de Aceite:**
- Selecionar ou cadastrar um exercício.  
- Escolher a **categoria** do exercício.  
- Indicar o **nível de dificuldade** (Fácil, Médio ou Difícil).  
- Informar o **dia da semana** em que o exercício foi feito.  
- Informar a **duração** do exercício em minutos.  
- Armazenar o registro no `localStorage`.  

---

### User Story 3.2 — Visualização de Exercícios Recentes
**Como** usuário,  
**quero** ver os exercícios mais recentes na tela inicial,  
**para** acompanhar meus últimos treinos.  

**Critérios de Aceite:**
- Exibir lista dos últimos exercícios realizados.  
- Cada item deve mostrar ao menos o **nome** e a **duração**.  

---

### User Story 3.3 — Cálculo de Progresso
**Como** usuário,  
**quero** ver o total de exercícios completados e o tempo total acumulado,  
**para** acompanhar minha evolução.  

**Critérios de Aceite:**
- Somar a quantidade total de exercícios realizados.  
- Calcular o tempo total acumulado (min).  
- Exibir essas informações na interface.  

---

### User Story 3.4 — Gráfico Semanal de Progresso
**Como** usuário,  
**quero** visualizar um gráfico de barras com a duração dos exercícios por dia da semana,  
**para** entender meu padrão de treinos.  

**Critérios de Aceite:**
- Exibir dias da semana no eixo X.  
- Exibir a duração total por dia no eixo Y.  
- Atualizar o gráfico quando novos registros forem adicionados.  

---

## 📍 Épico 4: Estrutura da Aplicação
**Descrição:** Garantir que a aplicação funcione em página única, com dados armazenados em memória local, sem necessidade de banco de dados.

---

### User Story 4.1 — Persistência Temporária (localStorage)
**Como** usuário,  
**quero** que meus dados fiquem salvos enquanto navego,  
**para** não perder informações ao atualizar a página.  

**Critérios de Aceite:**
- Armazenar dados no `localStorage`.  
- Manter dados visíveis após **refresh**.  
- Dados não devem estar disponíveis em outro dispositivo/navegador limpo.  

> **Cobertura atual de testes:** a persistência é usada para login após cadastro no mesmo fluxo, mas não é testado **após refresh**.

---

### User Story 4.2 — Página Única
**Como** usuário,  
**quero** que toda a aplicação rode em uma única página,  
**para** ter uma navegação rápida e fluida.  

**Critérios de Aceite:**
- Rodar em uma única página HTML.  
- Utilizar apenas HTML, CSS e JavaScript.  
- Não depender de banco de dados externo.  

---

# 🔗 Tabela de Rastreabilidade (Requisitos → User Stories → Critérios)

| ID Requisito | Título do Requisito             | User Story Relacionada                       | Critérios de Aceite |
|--------------|---------------------------------|----------------------------------------------|---------------------|
| 1            | Cadastro de Usuário             | US 1.1 — Cadastro de Usuário                 | 4                   |
| 2            | Login de Usuário                | US 1.2 — Login de Usuário                    | 3                   |
| 3            | Cadastro de Categorias          | US 2.1 — Cadastro de Categorias              | 3                   |
| 4            | Cadastro de Exercícios          | US 2.2 — Gerenciar Exercícios (Add/Edit/Del) | 4                   |
| 5            | Definir Nível de Dificuldade    | *(coberto no registro — US 3.1)*             | —                   |
| 6            | Registro de Exercício Realizado | US 3.1 — Registro de Exercício               | 6                   |
| 7            | Seleção de Exercício da Lista   | US 2.3 — Seleção de Exercício                | 3                   |
| 8            | Visualização de Exercícios      | US 3.2 — Visualização de Exercícios Recentes | 2                   |
| 9            | Cálculo de Progresso            | US 3.3 — Cálculo de Progresso                | 3                   |
| 10           | Gráfico Semanal de Progresso    | US 3.4 — Gráfico Semanal                     | 3                   |
| —            | Persistência Temporária         | US 4.1 — Persistência Temporária             | 3                   |
| —            | Página Única                    | US 4.2 — Página Única                        | 3                   |

---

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

## 🔎 Matriz de Cobertura por Teste (Cypress)

- **`deve realizar cadastro e login`**  
  Cobre: **US 1.1**, **US 1.2** e **US 4.1 (parcial)**  
  Passos-chave: `registerAndLogin()` → `#logout-btn` → re-login com `#auth-btn`.

- **`deve adicionar, editar e excluir um exercício`**  
  Cobre: **US 2.2**  
  Passos-chave: `#manage-exercise-name` → submit `#exercise-manage-form` → editar com `.edit-ex` (prompt) → excluir com `.del-ex` (confirm).

- **`deve registrar um exercício`**  
  Cobre: **US 2.3**, **US 3.1**, **US 3.2**  
  Passos-chave: selecionar `#exercise-select` → `#category-select` → `#difficulty-select` → `#day-select` → `#duration` → submit `#exercise-form` → verificar `#recent-list`.

---

## 🚀 Matriz de Cobertura por Endpoint (k6)

- **POST `/user`** → **US 1.1 — Cadastro de Usuário**  
- **POST `/login`** → **US 1.2 — Login de Usuário**  
- **POST `/exercises`** → **US 2.2 — Gerenciar Exercícios (Add)**  
- **POST `/records`** → **US 3.1 — Registro de Exercício**

> **Cenário k6:** 15 VUs por 30s, validação de `status === 200` para cada endpoint.

---

## 🧭 Notas de Alinhamento (funcionalidade vs. testes)

- O **vínculo com categoria e dificuldade** acontece **no registro (US 3.1)**, não no cadastro/gerenciamento de exercícios (**US 2.2**).  
- **Persistência (US 4.1)** ainda **não** está validada com **refresh**; considere adicionar um caso de teste que faça `cy.reload()` e revalide a tela.  
- **Cálculo de progresso (US 3.3)** e **Gráfico semanal (US 3.4)** não possuem asserções atualmente.

---

