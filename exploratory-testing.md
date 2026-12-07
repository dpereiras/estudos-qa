# Teste Exploratório — Sessão Prática (App Shopee)

## 1. Conceitos Aplicados
* **Exploratory Testing:** aprendizado, desenho e execução simultânea de testes guiados pela análise crítica do usuário.
* **Time-boxing:** sessão cronometrada de 40 minutos com objetivo definido (*Session-Based Test Management*).
* **Heurísticas utilizadas:** Zero-Um-Muitos, Limites de Entrada e Interrupções de Navegação.

---

## 2. Ficha da Sessão (SBTM)

* **Alvo do Teste:** Shopee (App Android) — Barra de Pesquisa e Filtros de Produtos
* **Duração (Time-box):** 40 minutos
* **Test Charter (Missão):** Explorar a barra de pesquisa e os filtros de produtos do app da Shopee com entradas vazias, textos longos, caracteres especiais, faixas de preço inválidas e interrupções de navegação para identificar falhas funcionais ou pontos de atenção de usabilidade.

---

## 3. Diário de Execução e Achados

| Tempo | Ação Executada | Resultado Observado | Status / Observação |
| :--- | :--- | :--- | :--- |
| 00–15 min | **Pesquisa com entradas limite:** busca usando apenas espaços em branco, texto gigante e símbolos (`@#$%`). | Com **apenas espaços**, o app não avança para a tela de resultados (comportamento seguro). Com **texto gigante e símbolos**, retorna anúncios que contêm partes das palavras ou os símbolos no título/descrição — **exceto com o caractere `#`**, que exibe uma mensagem de erro. | **Ponto de atenção / Possível Bug** (tratamento inconsistente do `#`) |
| 15–28 min | **Validação de faixa de preço:** inserir valor mínimo maior que o valor máximo nos filtros (ex.: Mín. R$ 200 / Máx. R$ 50). | O aplicativo bloqueia a aplicação do filtro e exibe uma mensagem clara informando que o valor mínimo deve ser menor que o valor máximo. | **OK** (Boa validação funcional e de UX) |
| 28–40 min | **Interrupção após filtragem:** aplicar um filtro na listagem de produtos e pressionar o botão **Voltar** do aparelho. | O aplicativo retorna para a tela anterior e remove o filtro que havia sido aplicado. | **Observação de UX** (comportamento esperado de navegação para trás, mas exige reaplicar filtros se o usuário voltar por engano) |

---

## 4. Conclusão e Próximos Passos

* **Resumo geral:** O fluxo de busca e filtros da Shopee apresentou boas validações contra entradas vazias e faixas de preço invertidas. Porém, o tratamento de caracteres especiais na busca mostrou inconsistência ao retornar mensagem de erro especificamente para o símbolo `#`.
* **Ação recomendada:** Avaliar a abertura de um *Bug Report* específico (`[BUG-04]`) detalhando a mensagem de erro exibida ao pesquisar pelo caractere `#`, verificando se ocorre falha de requisição ou bloqueio de caractere reservado na API de busca.
