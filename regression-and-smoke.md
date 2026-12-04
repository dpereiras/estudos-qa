# Smoke, Sanity e Regression Testing

Anotações práticas aplicando diferentes níveis de verificação em um aplicativo de rede social (baseado no fluxo de login e publicação do **X**) e conectando com os relatos do [`bug-reports.md`](./bug-reports.md).

---

## 1. Comparativo Rápido

| Tipo de Teste | Objetivo Principal | Quando Executar | Profundidade |
| :--- | :--- | :--- | :--- |
| **Smoke Testing** | Verificar se as funcionalidades críticas funcionam e se a versão é estável para continuar testando. | Logo após receber uma nova *build* ou atualização. | Superficial e amplo (fluxos principais). |
| **Sanity Testing** | Confirmar se uma correção específica ou pequena mudança funcionou como esperado. | Após uma correção pontual de bug ou pequeno ajuste. | Estreito e focado na área alterada. |
| **Regression Testing** | Garantir que novas alterações não quebraram funcionalidades antigas que já funcionavam. | Antes de lançar uma versão ou após mudanças maiores no código. | Profundo e abrangente (fluxos novos + antigos). |

---

## 2. Exemplo Prático: Smoke Test (Fluxo Principal do X)

Cenário: Uma nova versão do aplicativo acabou de ser liberada para testes. Antes de testar regras detalhadas (como o limite de 280 caracteres), executamos este *Smoke Test* rápido:

* **[SMK-01] Abertura do aplicativo:** O app abre sem travar ou fechar sozinho (*crash*)?
* **[SMK-02] Autenticação (Login):** É possível entrar na conta com usuário e senha válidos?
* **[SMK-03] Carregamento do Feed:** A timeline principal carrega postagens recentes?
* **[SMK-04] Publicação básica:** É possível escrever um texto curto (ex.: `"Olá mundo"`) e publicar com sucesso?
* **[SMK-05] Logout:** O usuário consegue sair da conta normalmente?

> **Critério de decisão:** Se qualquer um desses itens falhar (por exemplo, o app fecha ao tentar postar), o *Smoke Test* falha e a versão é devolvida para correção antes de gastar tempo com testes detalhados.

---

## 3. Exemplo Prático: Sanity e Regression Test (Conectando com `bug-reports.md`)

Aplicando os conceitos aos defeitos documentados anteriormente:

* **Sanity Test no `[BUG-03]` (MEC Livros — botão "Devolver" sem resposta):**
  * **Situação:** A equipe de desenvolvimento corrigiu o clique do botão "Devolver".
  * **Execução:** Abrir o livro emprestado, tocar em "Devolver" e confirmar se o empréstimo é encerrado e o status do livro atualiza.

* **Regression Test após a correção do `[BUG-03]`:**
  * **Objetivo:** Garantir que o ajuste no botão "Devolver" não afetou outras funções da biblioteca do usuário.
  * **O que verificar novamente:**
    1. Pegar um novo livro emprestado ainda funciona?
    2. Abrir e ler um livro que continua emprestado carrega as páginas normalmente?
    3. A lista de histórico/meus livros exibe os títulos sem erro?
