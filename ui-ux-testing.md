# Testes de UI e Usabilidade (QA + UX) — App TikTok

## 1. Conceitos Aplicados
* **Testes de UI (User Interface):** verificação de alinhamento, espaçamento, contraste visual, truncamento de texto e adaptação ao teclado virtual.
* **Testes de Usabilidade & Acessibilidade (UX):** avaliação do retorno visual (*feedback*), clareza durante carregamentos e suporte às configurações de acessibilidade do sistema operacional.

---

## 2. Ficha de Execução
* **Alvo do Teste:** TikTok (App Android)
* **Escopo:** Feed principal ("Para Você"), painel de comentários, barra de pesquisa e configurações de acessibilidade do sistema.

---

## 3. Checklist e Resultados Observados

| ID | Categoria | O que foi verificado | Resultado Observado | Status |
| :--- | :--- | :--- | :--- | :--- |
| **`[UI-01]`** | Layout / Toque | Alinhamento e espaçamento dos ícones laterais e barra inferior. | Ícones bem alinhados e com área de toque confortável, sem sobreposição com a barra inferior. | **Aprovado (OK)** |
| **`[UI-02]`** | Contraste | Legibilidade da legenda e nome do áudio sobre vídeos com fundo claro. | Textos permanecem legíveis com sombra/contraste adequado sobre diferentes fundos. | **Aprovado (OK)** |
| **`[UI-03]`** | Truncamento | Exibição de nomes de usuários e títulos de áudio longos. | O app aplica reticências (`...`) de forma limpa, sem cortar caracteres pela metade. | **Aprovado (OK)** |
| **`[UI-04]`** | Modais | Abertura e fechamento do painel de comentários. | O painel sobe suavemente, exibe a contagem correta e mantém o botão de fechar acessível. | **Aprovado (OK)** |
| **`[UI-05]`** | Teclado Virtual | Comportamento do campo de texto ao abrir o teclado do Android nos comentários. | O teclado empurra a caixa de digitação e o botão de envio para cima, mantendo ambos visíveis. | **Aprovado (OK)** |
| **`[UI-06]`** | Navegação / Busca | Posicionamento e resposta dos ícones limpar (`X`), voltar e pesquisar. | Botões respondem ao toque na primeira tentativa e sem desalinhamento. | **Aprovado (OK)** |
| **`[UX-01]`** | Feedback Visual | Resposta imediata ao curtir vídeo, salvar nos favoritos ou seguir perfil. | A mudança de cor e estado do botão ocorre instantaneamente após o toque. | **Aprovado (OK)** |
| **`[UX-02]`** | Carregamento | Indicador de progresso durante carregamento de vídeo ou perfil. | O app exibe indicador visual claro de carregamento sem parecer congelado. | **Aprovado (OK)** |
| **`[UX-03]`** | Acessibilidade | Adaptação da interface ao aumentar o tamanho da fonte nas configurações do Android. | Ao alterar o tamanho da fonte no sistema Android, o tamanho dos textos dentro do TikTok permaneceu inalterado. | **Falha de Acessibilidade / Melhoria de UX** |

---

## 4. Análise e Conclusão (Visão QA + UX)
* **Pontos fortes:** O aplicativo apresentou excelente consistência visual, boa resposta ao teclado virtual e retorno imediato nas interações principais.
* **Ponto de melhoria identificado (`[UX-03]`):** O aplicativo ignora a escala de fonte configurada no sistema Android, impactando a acessibilidade para usuários que dependem de fontes ampliadas. Este achado pode ser documentado como melhoria de acessibilidade / bug de UI de baixa severidade funcional, mas relevante impacto em UX.
