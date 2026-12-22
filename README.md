
#  Estudos de QA (Quality Assurance)

Repositório dedicado aos meus estudos, anotações, casos de teste e bug reports na área de Qualidade e Testes de Software.

---
## Semana 1

###  Dia 1 — Fundamentos: O que é Teste de Software?

#### 1. Diferentes visões sobre Testar
Não existe uma definição única de teste de software; cada abordagem complementa a atuação do QA no dia a dia:
* **Visão Destrutiva (Glenford Myers):** exercitar o software com entradas inválidas ou inesperadas para revelar falhas e inconsistências antes que cheguem ao usuário.
* **Visão Exploratória e de Aprendizado (Michael Bolton):** avaliar o produto aprendendo sobre ele por meio da exploração, observação, inferência, experimentação e anotações contínuas.
* **Visão Formal / Requisitos (ISTQB):** verificar se o software atende ao seu propósito, às regras de negócio e aos requisitos especificados, detectando defeitos.
* **Visão de Expectativas:** garantir que o produto atende às expectativas do time (desenvolvedores, PO, analistas) e do cliente final.

#### 2. Base de qualquer sistema: Entrada → Processamento → Saída
Antes de sair testando ou tentando quebrar uma funcionalidade, é fundamental mapear:
1. **Entradas:** quais dados (enviados por pessoas ou por outros sistemas) alimentam a aplicação.
2. **Processamento:** como o código transforma esses dados seguindo as regras de negócio.
3. **Saída:** qual resposta ou comportamento é esperado ao final.

#### 3. Pontos-chave para o dia a dia
* **Inconsistências:** termos como *bug*, defeito, falha ou *issue* apontam para comportamentos fora do esperado — o foco principal é identificar e relatar com clareza.
* **Testes estáticos e dinâmicos:** testar não envolve apenas executar o sistema na prática, mas também revisar requisitos, documentos e estruturas antes mesmo do código rodar.
* **Qualidade é responsabilidade do time todo:** o QA atua como facilitador e especialista crítico, mas a qualidade pertence à equipe inteira.
* **Mantra de evolução:** *Obter conhecimento → Aplicar na prática → Viver os problemas reais.*

*  #### 4. Verificação vs. Validação
Dois conceitos complementares na garantia da qualidade de software:

| Critério | Verificação | Validação |
| :--- | :--- | :--- |
| **Pergunta-chave** | *"Estamos construindo o produto certo (conforme o especificado)?"* | *"Estamos construindo o produto que o usuário realmente precisa?"* |
| **Foco** | Conformidade com requisitos, regras de negócio, documentação e padrões técnicos. | Utilidade real, experiência e atendimento às expectativas do cliente/usuário final. |
| **Como acontece** | Revisão de documentos, análise de código e testes estáticos (muitas vezes sem executar o software). | Execução do sistema na prática (testes dinâmicos, homologação, testes de aceitação). |

#### 5. Ciclo de Vida de um Bug
O caminho que uma inconsistência percorre desde a descoberta até a resolução definitiva:

1. **Novo (New):** O QA identifica o problema, registra o *bug report* com evidências e passos para reproduzir.
2. **Aberto / Atribuído (Open / Assigned):** O time analisa o relato, valida a prioridade e direciona para o desenvolvedor responsável corrigir.
3. **Em Correção (In Progress):** O desenvolvedor investiga a causa raiz e implementa a correção no código.
4. **Pronto para Reteste (Fixed / Ready for QA):** A correção é enviada para o ambiente de testes e o QA é acionado para verificar.
5. **Reteste (Retest):** O QA executa novamente o cenário do bug (e testes ao redor para garantir que nada mais quebrou).
   * *Se o erro persistir:* o bug volta para **Reaberto (Reopened)**.
   * *Se estiver funcionando:* segue para o fechamento.
6. **Fechado (Closed):** Correção validada com sucesso e defeito encerrado.

*(Obs.: dependendo do contexto, um bug também pode ser marcado como **Rejeitado**, **Duplicado** ou **Adiado** caso não seja um erro real ou fique para uma versão futura.)*



###  Dia 2 — Cenários de Teste, Casos de Teste e Primeira Suíte Prática

#### 1. Cenário de Teste vs. Caso de Teste
* **Cenário de Teste (O QUE testar):** visão de alto nível que descreve uma funcionalidade ou jornada do usuário a ser validada (ex.: *Validar login com credenciais válidas*).
* **Caso de Teste (COMO testar):** instrução detalhada e reproduzível para validar uma condição específica, contendo:
  * **Objetivo** e **Pré-condições**
  * **Dados de Entrada**
  * **Passo a Passo**
  * **Resultado Esperado** e **Status** (Passou / Falhou)

#### 2. Cenários Positivos vs. Cenários Negativos
* **Cenário Positivo (Caminho Feliz):** testa o fluxo principal usando dados válidos para confirmar que o sistema entrega o resultado esperado quando tudo ocorre corretamente.
* **Cenário Negativo (Caminho de Erro):** testa o sistema com dados inválidos, ausentes ou inesperados para garantir que ele bloqueia ações indevidas e orienta o usuário com mensagens claras.

#### 3. Prática Realizada no Portfólio
* Criação e execução da minha primeira suíte de testes funcionais (5 casos de teste — 1 positivo e 4 negativos) aplicada ao fluxo de autenticação em duas etapas do Gmail:
  * 📄 [Suíte de Testes: Funcionalidade de Login (Gmail)](./casos-de-teste-login.md)



###  Dia 3 — Bug Reports e Severidade vs. Prioridade
* **Conceitos estudados:** Anatomia de um Bug Report de qualidade (título objetivo, ambiente, pré-condições, passos para reproduzir, resultado atual vs. esperado e evidências) e a diferença prática entre **Severidade** (impacto técnico) e **Prioridade** (urgência de negócio).
* **Prática aplicada:** Criação do arquivo [`bug-reports.md`](./bug-reports.md) documentando 3 falhas reais observadas em aplicativos mobile (Coursera, TikTok e MEC Livros), com classificação justificada e evidências anexadas.



###  Dia 4 — Técnicas de Teste e Ciclo de Vida do Bug
* **Conceitos estudados:** Particionamento de Equivalência (PE), Análise de Valor Limite (AVL) e **Bug Life Cycle** (estudos apoiados no canal *Learn and Enjoy*).
* **Prática aplicada:** Criação do arquivo [`test-techniques.md`](./test-techniques.md) com tabela de classes de equivalência e valores limite para o limite de caracteres da caixa de publicação do X (1 a 280 caracteres), fluxo do ciclo de vida do bug e conexão prática com os relatos do [`bug-reports.md`](./bug-reports.md).



###  Dia 5 — Smoke, Sanity e Regression Testing
* **Conceitos estudados:** Diferenças, objetivos e momentos de aplicação de **Smoke Testing** (*Build Verification*), **Sanity Testing** e **Regression Testing**.
* **Prática aplicada:** Criação do arquivo [`regression-and-smoke.md`](./regression-and-smoke.md) com tabela comparativa, checklist de *Smoke Test* para o fluxo crítico de login e publicação no X e cenários práticos de *Sanity* e *Regression Test* conectados ao [`bug-reports.md`](./bug-reports.md).

  


### Resumo da Semana 1
* **Fundamentos e Documentação:** Estrutura de cenários e casos de teste manuais aplicados a fluxos reais (login do Gmail).
* **Gestão de Defeitos:** Escrita de *Bug Reports* completos com passos para reproduzir, resultado esperado vs. atual, severidade, prioridade e *Bug Life Cycle*.
* **Técnicas e Estratégias de Teste:** Particionamento de Equivalência, Análise de Valor Limite, *Smoke*, *Sanity* e *Regression Testing*.

---

## Semana 2

###  Dia 6 — Testes Exploratórios e Heurísticas
* **Conceitos estudados:** *Exploratory Testing*, *Time-boxing* (*Session-Based Test Management*), elaboração de *Test Charter* e heurísticas de teste (*Zero-Um-Muitos*, limites de entrada e interrupções).
* **Prática aplicada:** Sessão cronometrada de 40 minutos explorando a barra de pesquisa e filtros do aplicativo **Shopee (Android)** documentada em [`exploratory-testing.md`](./exploratory-testing.md), resultando no registro do **`[BUG-04]`** no [`bug-reports.md`](./bug-reports.md) e na atualização do fluxo de acompanhamento em [`test-techniques.md`](./test-techniques.md).



###  Dia 7 — Testes de UI e Usabilidade (QA + UX)
* **Conceitos estudados:** Diferença entre testes funcionais e testes de UI/Usabilidade, alinhamento, contraste, teclado virtual, retorno visual e acessibilidade mobile.
* **Prática aplicada:** Criação do arquivo [`ui-ux-testing.md`](./ui-ux-testing.md) com checklist de UI e UX executado no aplicativo **TikTok (Android)**, identificando falha de adaptação à escala de fonte do sistema e registrando o **`[BUG-05]`** no [`bug-reports.md`](./bug-reports.md).



###  Dia 8 — Fundamentos de API REST e JSON
* **Conceitos estudados:** Arquitetura cliente-servidor, métodos HTTP (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`), estrutura de dados JSON e códigos de status HTTP (`2xx`, `4xx`, `5xx`).
* **Prática aplicada:** Criação do guia [`api-basics.md`](./api-basics.md) com exemplos reais de requisições e respostas JSON comentadas da API pública ViaCEP.



###  Dia 9 — Testes de API na Prática
* **Conceitos estudados:** Pilares de validação de API (Endpoint, Parâmetros, Status Code HTTP e Contrato/Conteúdo JSON) e aplicação de cenários positivos e negativos.
* **Prática aplicada:** Expansão do arquivo [`api-basics.md`](./api-basics.md) com a execução e documentação de **5 casos de teste de API (`[API-01]` a `[API-05]`)** nas APIs públicas ViaCEP e JSONPlaceholder.



###  Dia 10 — Automação de Testes, Pirâmide de Testes e Revisão
* **Conceitos estudados:** Pirâmide de Testes (Unitários, Integração/API e E2E), critérios de priorização para automação e complementaridade entre QA manual e automatizado.
* **Prática aplicada:** Criação do guia [`test-automation-concepts.md`](./test-automation-concepts.md) .



### Resumo da Semana 2
* **Testes Exploratórios e UI/UX:** Sessões estruturadas com *Test Charter* e *time-boxing* no app Shopee, além de checklists visuais e de acessibilidade aplicados ao TikTok (Android).
* **Testes de API e JSON:** Fundamentos da arquitetura cliente-servidor, métodos HTTP, status codes e execução prática de casos de teste validando contratos JSON nas APIs públicas ViaCEP e JSONPlaceholder.
* **Estratégia de Automação:** Conceitos da Pirâmide de Testes (Unitários, Integração/API e E2E) e critérios de decisão para priorizar fluxos automatizados versus validação manual.

---

## Semana 3

### Dias 11 e 12 — Estratégia de Automação, Seletores, BDD/Gherkin e Estrutura E2E
* **Conceitos estudados:** Escolha de seletores resilientes (`data-testid`, `id`, semântica vs. XPath/CSS frágeis), asserções, combate a *Flaky Tests*, sintaxe Gherkin (`Dado / Quando / Então`) e estrutura de scripts E2E no padrão AAA (*Arrange, Act, Assert*).
* **Prática aplicada:** Criação do guia [`automation-locator-strategy.md`](./automation-locator-strategy.md) com tabela comparativa de *locators*, cenário negativo de login escrito em Gherkin e exemplo comentado de script E2E com Playwright.



### Dias 13 e 14 — SQL Básico, Git/GitHub e Fluxo Ágil (Scrum / Kanban)
* **Conceitos estudados:** Estrutura relacional (`PK`, `FK`), consultas SQL de leitura para validação de dados (`SELECT`, `WHERE`, `AND/OR`, `ORDER BY`, `COUNT`), fluxo básico de Git/GitHub (`branch`, `commit`, `PR`) e diferenças práticas entre Scrum e Kanban.
* **Prática aplicada:** Criação do guia [`sql-and-git-for-qa.md`](./sql-and-git-for-qa.md) com exemplos de queries SQL voltadas para testes e resumo dos comandos essenciais de terminal e metodologias ágeis.



### Dia 15 — Revisão e Fechamento da Semana 3
* **Conceitos revisados:** Estratégia de seletores resilientes (`data-testid`), estrutura BDD/Gherkin (*Given / When / Then*), consultas SQL de validação, versionamento com Git/GitHub (*branch* e *Pull Request*) e fluxos ágeis Scrum e Kanban.
* **Prática aplicada:** Resolução de revisão técnica simulando entrevista de QA Júnior e consolidação do Resumo da Semana 3 no portfólio `estudos-qa`.



### Resumo da Semana 3
* **Estratégia de Automação e BDD:** Escolha de seletores resilientes (`data-testid`, `id`, semântica), combate a *Flaky Tests*, cenários em Gherkin (`Dado / Quando / Então`) e estrutura de scripts E2E no padrão AAA (*Arrange, Act, Assert*).
* **Banco de Dados e SQL para QA:** Conceitos relacionais (`PK`, `FK`) e consultas de leitura (`SELECT`, `WHERE`, `AND/OR`, `ORDER BY`, `COUNT(*)`) para validar persistência e detectar duplicidades.
* **Git/GitHub e Fluxo Ágil:** Comandos essenciais de versionamento (`clone`, `status`, `add`, `commit`, `push`) e atuação do QA nos fluxos Scrum e Kanban.

---

## Semana 4

###  Dia 16 — Primeiros Passos com Playwright 
* **Conceitos estudados:** Arquitetura do Playwright (*Browser*, *Browser Context*, *Page*), *auto-waiting*, *locators* semânticos (`getByRole`, `getByLabel`, `getByTestId`), asserções *web-first*, uso de `await` em JavaScript assíncrono e estrutura do projeto (`tests/`, `playwright.config.js`, `package.json`).
* **Prática aplicada:** Inicialização do projeto `playwright-estudos` com JavaScript no VS Code, resolução da política de execução do PowerShell no Windows, execução do teste de exemplo em modo `--headed` e inspeção do relatório visual HTML via `npx playwright show-report`.


###  Dia 17 — Primeiro Teste E2E do Zero com Playwright
* **Conceitos estudados:** Estrutura de testes no Playwright (`test`, `async/await`, fixture `page`), *locators* semânticos e acessíveis (`getByRole`, `getByLabel`) e asserções *web-first* (`expect` com `toHaveURL` e `toBeVisible`).
* **Prática aplicada:** Criação do arquivo `tests/login.spec.js` no projeto `playwright-estudos` seguindo o padrão AAA (*Arrange, Act, Assert*), automatizando o fluxo de login válido no ambiente de testes *The Internet (Herokuapp)* e executando com sucesso em modo `--headed`.
