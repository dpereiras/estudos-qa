# SQL Básico, Git/GitHub e Fluxo Ágil para QA

Guia prático com consultas SQL de leitura para validação de dados no banco, comandos essenciais de Git no dia a dia de automação e comparação entre os fluxos ágeis Scrum e Kanban.

---

## 1. Banco de Dados Relacional e SQL para QA

No trabalho de QA, validar apenas a interface (UI) ou a resposta da API nem sempre é suficiente — muitas vezes é necessário confirmar diretamente no banco de dados se o registro foi gravado corretamente e sem duplicidade.

### Conceitos Essenciais
* **Tabela (`TABLE`):** estrutura que armazena registros de um mesmo assunto (ex.: `usuarios`, `pedidos`).
* **Coluna (`COLUMN`):** atributo ou campo da tabela (ex.: `id`, `nome`, `email`, `status`).
* **Registro / Linha (`ROW`):** cada item salvo na tabela.
* **Chave Primária (`PK`):** identificador único de cada registro (não se repete).
* **Chave Estrangeira (`FK`):** referência à `PK` de outra tabela para relacionar dados (ex.: `usuario_id` dentro de `pedidos`).

### Consultas SQL mais usadas por QA (Somente Leitura)

| Objetivo do Teste | Consulta SQL | O que o QA valida |
| :--- | :--- | :--- |
| **Listar colunas específicas** | `SELECT nome, email FROM usuarios;` | Se os dados básicos estão sendo retornados. |
| **Validar cadastro recém-criado** | `SELECT * FROM usuarios WHERE email = 'maria.qa@exemplo.com';` | Se o registro foi realmente persistido após o cadastro na tela. |
| **Filtrar por múltiplas regras** | `SELECT * FROM pedidos WHERE status = 'pago' AND valor > 100;` | Se a regra de negócio de filtro/status está correta. |
| **Ver registros mais recentes** | `SELECT * FROM pedidos ORDER BY data_criacao DESC;` | Se os últimos pedidos criados aparecem no topo. |
| **Detectar duplicidade** | `SELECT COUNT(*) FROM usuarios WHERE email = 'maria.qa@exemplo.com';` | Garante que um clique duplo não criou mais de `1` cadastro igual. |

---

## 2. Git e GitHub no Dia a Dia de QA

O controle de versão permite clonar projetos, desenvolver scripts automatizados em paralelo (como em **Playwright**) e enviar alterações com segurança sem impactar o código principal da equipe.

### Fluxo Básico
* **Repositório:** pasta do projeto com todo o histórico de versões.
* **Branch:** ramo isolado onde os novos testes são escritos (ex.: `feat/login-tests`) sem alterar a `main`.
* **Commit:** ponto de salvamento com descrição clara da mudança.
* **Pull Request (PR):** solicitação para revisar e integrar a branch de testes na `main`.

### 5 Comandos Essenciais de Terminal
1. `git clone <url>` — baixa o repositório do GitHub para o computador.
2. `git status` — verifica quais arquivos foram criados ou alterados.
3. `git add .` — prepara as alterações para o commit.
4. `git commit -m "mensagem"` — salva as alterações no histórico local.
5. `git push` — envia os commits para o repositório remoto no GitHub.

---

## 3. Fluxos Ágeis: Scrum vs. Kanban na Visão de QA

| Aspecto | Scrum | Kanban |
| :--- | :--- | :--- |
| **Ritmo** | Ciclos fixos (*Sprints* de 1 a 2 semanas) | Fluxo contínuo (sem prazo fixo de ciclo) |
| **Reuniões / Cerimônias** | *Planning*, *Daily*, *Review* e *Retrospective* | Sem cerimônias obrigatórias |
| **Mudanças no Escopo** | Evita alterações durante a Sprint | Mais flexível para priorizar urgências |
| **Foco do QA** | Garantir que as tarefas da Sprint saiam testadas e dentro dos critérios de aceite | Puxar tarefas no quadro visual e evitar gargalos na coluna *Em Teste (QA)* |
