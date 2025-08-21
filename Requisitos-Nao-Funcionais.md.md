# ⚙️ Requisitos Não Funcionais

Os requisitos não funcionais complementam os funcionais, garantindo qualidade, segurança e desempenho da aplicação.

---
## 🎯 Usabilidade
- RNF-01: A interface deve ser responsiva, funcionando corretamente em dispositivos móveis, tablets e desktops.  
- RNF-02: Todas as funcionalidades principais devem ser acessíveis em no máximo 3 cliques a partir da tela inicial.  
- RNF-03: Mensagens de erro devem ser claras e indicar a ação que o usuário precisa tomar.  
---

## ⚡ Performance
- RNF-04: O tempo de resposta para salvar/excluir dados no `localStorage` deve ser inferior a **1 segundo**.  
- RNF-05: A renderização do gráfico de progresso deve ser concluída em até **2 segundos** após novo registro.  

---

## 🌐 Compatibilidade
- RNF-06: O sistema deve ser compatível com os navegadores mais utilizados (Chrome, Edge, Firefox).  
---
## 🛠️ Manutenibilidade
- RNF-07: O código deve seguir um padrão de nomenclatura e estar documentado para facilitar futuras evoluções.  
  
---
## 🛡️ Confiabilidade
- RNF-08: A aplicação deve manter os dados salvos em `localStorage` mesmo após fechamento do navegador.  
- RNF-09: O sistema deve garantir que os cálculos de progresso e estatísticas retornem resultados consistentes.  

---