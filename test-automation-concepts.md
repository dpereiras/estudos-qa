# Fundamentos de Automação de Testes e Pirâmide de Testes

Anotações estratégicas sobre quando aplicar automação de testes, equilíbrio entre testes manuais e automatizados e a estrutura da Pirâmide de Testes.

---

## 1. Pirâmide de Testes (Test Pyramid)

A Pirâmide de Testes orienta como distribuir o esforço de qualidade para manter o feedback rápido, confiável e com baixo custo de manutenção:

```text
        /\
       /  \      Topo: Testes E2E / UI (Menos quantidade, mais lentos e sensíveis)
      /----\
     /      \    Meio: Testes de Integração e API (Rápidos e estáveis)
    /--------\
   /          \  Base: Testes Unitários (Maior quantidade, muito rápidos e baratos)
  /------------\

```

| Camada | O que valida | Velocidade e Custo | Quem costuma escrever |
| :--- | :--- | :--- | :--- |
| **1. Base — Unitários (*Unit*)** | Funções, métodos e regras isoladas do código. | Muito rápidos e baratos (alta quantidade). | Desenvolvedores |
| **2. Meio — Integração & API** | Comunicação entre serviços, banco de dados e contratos JSON/HTTP. | Rápidos e estáveis (não quebram por mudanças visuais). | Desenvolvedores e QAs |
| **3. Topo — Ponta a Ponta (*E2E / UI*)** | Fluxos completos simulando o usuário na interface (ex.: login até checkout). | Mais lentos e sensíveis a alterações de layout (menor quantidade). | QAs |

---

## 2. Testes Manuais vs. Testes Automatizados (Critérios de Decisão)

A automação não substitui o QA manual — os dois se complementam dentro do ciclo de qualidade:

### Quando Priorizar a Automação
* **Fluxos críticos de negócio (*Smoke Tests*):** Login, cadastro, busca e pagamento.
* **Testes de regressão repetitivos:** Cenários que precisam rodar a cada nova entrega.
* **Testes de API e validações de dados:** Verificação rápida de status codes e contratos JSON.
* **Funcionalidades estáveis:** Telas e regras que não sofrem mudanças estruturais constantes.

### Quando Manter o Foco Manual
* **Testes exploratórios:** Investigação livre baseada em heurísticas para descobrir falhas inesperadas.
* **Usabilidade (UX), estética e acessibilidade visual:** Avaliação de conforto visual, clareza e experiência real do usuário.
* **Funcionalidades novas ou em constante mudança:** Onde o custo de manter scripts quebrando a cada ajuste seria maior que o benefício.

---

## 3. Ferramentas Principais do Ecossistema (Mapa de Evolução)
* **Web E2E:** Playwright, Cypress, Selenium.
* **API:** Postman, Insomnia, RestAssured, Playwright API.
* **Mobile:** Appium, Maestro.
