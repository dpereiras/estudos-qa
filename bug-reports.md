# Relatórios de Bugs (Bug Reports) — Portfólio QA

---

## [BUG-01] Resumo da aula exibido em inglês em curso configurado para português (App Coursera)

* **Aplicativo / Módulo:** Coursera (Mobile) — Player de Vídeo / Aba de Resumo
* **Ambiente:** Android 16 | Versão do App: 6.17.0 | Conexão: Wi-Fi
* **Severidade:** Média (Funcionalidade secundária de apoio ao estudo apresenta falha de localização/idioma, sem impedir a reprodução da aula)
* **Prioridade:** Média (Impacta diretamente a experiência de aprendizado de usuários que não dominam o inglês)

### Pré-condições
* Usuário logado no aplicativo Coursera.
* Idioma do aplicativo/curso configurado para **Português (Brasil)**.
* Estar matriculado em um curso com suporte de tradução para português (ex.: Google UX Design).

### Passos para Reproduzir
1. Abrir o aplicativo Coursera no dispositivo Android.
2. Acessar um curso configurado em **Português** e abrir uma aula em vídeo.
3. Confirmar que a interface, legendas e materiais ao redor estão exibidos em português.
4. Selecionar a opção/aba **Resumo do vídeo**.

### Resultado Atual
O texto do resumo do vídeo é carregado e exibido inteiramente em **inglês**, ignorando a preferência de idioma (português) aplicada ao restante do curso.

### Resultado Esperado
O resumo do vídeo deveria ser exibido em **português**, acompanhando a configuração de idioma escolhida pelo usuário para o curso.

### Evidências
* ![Evidência Bug 01](Screenshot_20261202_154326_Coursera~2.jpg)

---

## [BUG-02] Bloqueio de vinculação de aparelho a nova conta no programa de recompensas após desvinculação (App TikTok)

* **Aplicativo / Módulo:** TikTok (Mobile) — Programa de Recompensas / Moedas
* **Ambiente:** Android 16 | Versão do App: 48.0.4
* **Severidade:** Alta (Bloqueia completamente o acesso do usuário à funcionalidade de recompensas no dispositivo)
* **Prioridade:** Alta (Afeta o engajamento e a retenção de usuários no programa de incentivo/monetização do app)

### Pré-condições
* Dispositivo anteriormente vinculado a uma conta antiga do TikTok.
* Conta antiga devidamente desvinculada nas configurações.
* Nova conta criada/logada no aplicativo.

### Passos para Reproduzir
1. Desvincular o aparelho da conta antiga do TikTok.
2. Executar o procedimento orientado pela Central de Ajuda do aplicativo, incluindo **desinstalar e reinstalar** o TikTok.
3. Realizar login na nova conta no mesmo aparelho.
4. Acessar a área de **Recompensas / Moedas** e tentar vincular o dispositivo à nova conta.

### Resultado Atual
O sistema bloqueia a operação e exibe a mensagem informando que o aparelho já está vinculado a outra conta, mesmo após a desvinculação e reinstalação do aplicativo.

### Resultado Esperado
Após desvincular o dispositivo da conta anterior e seguir o fluxo oficial da Central de Ajuda, o sistema deveria permitir a vinculação do aparelho à nova conta sem erro de duplicidade.

### Observação Técnica (Hipotética para investigação)
* Possível persistência de identificador único do dispositivo (*Device ID*) no servidor que não está sendo limpo ou atualizado quando o usuário solicita a desvinculação.

### Evidências
* ![Evidência Bug 02](Screenshot_20261202_154423_TikTok~2.jpg) 

---

## [BUG-03] Botão "Devolver" não responde ao toque em livros emprestados (App MEC Livros)

* **Aplicativo / Módulo:** MEC Livros (Mobile) — Meus Empréstimos / Devolução de Obra
* **Ambiente:** Android 16 | Versão do App: 1.0.11
* **Severidade:** Média (Impede a devolução antecipada voluntária, obrigando o usuário a aguardar o vencimento automático do prazo; possui contorno temporal, mas trava a liberação do exemplar para outros leitores)
* **Prioridade:** Média (Prejudica a rotatividade do acervo digital e a usabilidade da gestão de empréstimos)

### Pré-condições
* Usuário autenticado no aplicativo MEC Livros.
* Possuir ao menos um livro digital com empréstimo ativo na estante/conta.

### Passos para Reproduzir
1. Abrir o aplicativo MEC Livros.
2. Acessar a seção de livros emprestados / detalhes do livro atualmente ativo.
3. Tocar no botão **Devolver** (ou equivalente para encerrar o empréstimo antecipadamente).

### Resultado Atual
O botão não executa nenhuma ação ao ser pressionado (sem resposta visual, confirmação ou remoção do livro da lista de empréstimos), forçando o usuário a aguardar a expiração automática do prazo de empréstimo.

### Resultado Esperado
Ao tocar no botão de devolução, o sistema deveria exibir uma confirmação (ou processar imediatamente) e encerrar o empréstimo, devolvendo o exemplar ao acervo e liberando o slot do usuário.

### Evidências
*![Evidência Bug 03](Screenshot_20261202_155644_MECLivros~2.jpg) 

---

---

## `[BUG-04]` Erro ao realizar pesquisa utilizando o caractere `#` na barra de busca

* **Aplicativo / Plataforma:** Shopee (App Android)
* **Módulo / Funcionalidade:** Barra de Pesquisa (Busca de Produtos)
* **Severidade:** Baixa (Low) — *não impede o uso principal do app, mas falha ao tratar um caractere comum usado em hashtags/códigos de produto.*
* **Prioridade:** Baixa (Low) — *impacta apenas buscas que utilizam o caractere `#` isoladamente ou sem tratamento.*

### Pré-condições
* Aplicativo da Shopee instalado e aberto em um dispositivo Android com acesso à internet.

### Passos para Reproduzir
1. Abrir o aplicativo da Shopee no Android.
2. Tocar na barra de pesquisa na tela inicial.
3. Digitar o caractere `#` (ou uma pesquisa contendo `#`).
4. Confirmar a busca tocando no ícone de lupa / botão de pesquisar no teclado.

### Resultado Atual
* O aplicativo exibe uma mensagem de erro na tela em vez de retornar resultados ou a tela padrão de busca sem correspondência.

### Resultado Esperado
* O aplicativo deveria realizar a busca normalmente por anúncios que contenham o termo pesquisado ou exibir a mensagem padrão de *"Nenhum resultado encontrado"* caso não existam itens correspondentes — assim como ocorre com outros caracteres especiais (`@`, `$`, `%`).

---

## `[BUG-05]` Tamanho da fonte do aplicativo não acompanha a escala de fonte do sistema Android

* **Aplicativo / Plataforma:** TikTok (App Android)
* **Módulo / Funcionalidade:** Interface Geral / Acessibilidade (Escala de Texto do Sistema)
* **Severidade:** Baixa (Low) — *não impede o funcionamento central do aplicativo, mas compromete a acessibilidade de leitura para usuários que dependem de textos maiores.*
* **Prioridade:** Baixa / Média (Low–Medium) — *relevante sob a ótica de inclusão e acessibilidade (UX), embora com impacto funcional pontual.*

### Pré-condições
* Aplicativo do TikTok instalado em um dispositivo Android com acesso à internet.

### Passos para Reproduzir
1. Acessar as configurações do sistema Android e alterar o **Tamanho da fonte** (ex.: aumentar para uma escala maior).
2. Abrir o aplicativo do TikTok.
3. Observar os textos exibidos no feed, menus e rótulos da interface.

### Resultado Atual
* Ao alterar o tamanho da fonte no sistema Android, o tamanho das fontes dentro do aplicativo do TikTok permanece inalterado.

### Resultado Esperado
* Os textos da interface deveriam respeitar ou refletir a escala de fonte configurada no sistema operacional Android, facilitando a leitura de usuários com necessidade de fontes ampliadas.

### Observações Técnicas (Análise de QA + UX)
* O comportamento sugere que os componentes visuais do aplicativo utilizam tamanhos de fonte fixos ou não reagem dinamicamente à alteração da escala de fonte do sistema operacional durante a execução/sessão, impactando a acessibilidade mobile.



