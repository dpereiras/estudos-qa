# Técnicas de Teste: Particionamento de Equivalência e Valor Limite

**Funcionalidade analisada:** Caixa de publicação de post no X (Twitter) — Conta Padrão  
**Regra de Negócio:** O post deve conter no mínimo **1 caractere** e no máximo **280 caracteres** para habilitar a publicação.

---

## 1. Classes de Equivalência (PE)

| ID | Classe de Equivalência | Tipo | Exemplo de Entrada | Resultado Esperado |
| :--- | :--- | :--- | :--- | :--- |
| **CE-01** | Campo vazio (`0` caracteres) | Inválida | `""` (nenhum texto digitado) | Botão **Postar** permanece desabilitado; publicação não permitida. |
| **CE-02** | Texto dentro do intervalo (`1` a `280` caracteres) | Válida | `"Estudando QA na prática!"` (24 caracteres) | Contador exibe saldo restante positivo; botão **Postar** habilitado e post publicado com sucesso. |
| **CE-03** | Texto acima do limite (`>= 281` caracteres) | Inválida | Texto contínuo com `300` caracteres | Contador exibe número negativo (ex.: `-20`), trecho excedente é destacado e botão **Postar** fica desabilitado. |

---

## 2. Casos de Teste por Análise de Valor Limite (AVL)

| Caso de Teste | Limite Testado | Qtd. de Caracteres | Entrada | Resultado Esperado |
| :--- | :--- | :---: | :--- | :--- |
| **CT-AVL-01** | Abaixo do limite mínimo (`Min - 1`) | `0` | Campo em branco | Botão **Postar** desabilitado. |
| **CT-AVL-02** | Limite mínimo exato (`Min`) | `1` | `"A"` | Botão **Postar** habilitado; contador mostra `279` restantes. |
| **CT-AVL-03** | Logo acima do mínimo (`Min + 1`) | `2` | `"Oi"` | Botão **Postar** habilitado; contador mostra `278` restantes. |
| **CT-AVL-04** | Logo abaixo do máximo (`Max - 1`) | `279` | String com `279` caracteres | Botão **Postar** habilitado; contador mostra `1` restante. |
| **CT-AVL-05** | Limite máximo exato (`Max`) | `280` | String com `280` caracteres | Botão **Postar** habilitado; contador mostra `0` restante e permite publicar. |
| **CT-AVL-06** | Acima do limite máximo (`Max + 1`) | `281` | String com `281` caracteres | Botão **Postar** desabilitado; contador exibe `-1` e destaca o 281º caractere em vermelho. |

---

## 3. Cenário Bônus (Caso de Borda / Edge Case)
* **Apenas espaços em branco:** Digitar `5` espaços (`"     "`) sem nenhum caractere visível.
  * *Resultado Esperado:* O sistema deve tratar espaços isolados como campo vazio e manter o botão **Postar** desabilitado.
---

## 4. Ciclo de Vida do Bug (Bug Life Cycle)

```text
                ┌─────────────────────────┐
                │   NEW / OPEN (Novo)     │  <-- QA encontra o bug e registra o Bug Report
                └────────────┬────────────┘
                             │
                             ▼
                ┌─────────────────────────┐
                │   ASSIGNED (Atribuído)  │  <-- Triagem / Lead atribui a um Dev
                └────────────┬────────────┘
                             │
                             ▼
                ┌─────────────────────────┐
                │ IN PROGRESS (Em curso)  │  <-- Dev investiga e aplica a correção
                └────────────┬────────────┘
                             │
                             ▼
                ┌─────────────────────────┐
                │ FIXED / READY FOR QA    │  <-- Correção enviada para o ambiente de teste
                └────────────┬────────────┘
                             │
                             ▼
                ┌─────────────────────────┐
                │   RETEST (Reteste)      │  <-- QA executa o teste novamente (e regressão)
                └──────┬──────────┬───────┘
                       │          │
        (Passou)       │          │ (Falhou de novo)
                       ▼          ▼
         ┌──────────────────┐  ┌──────────────────┐
         │ CLOSED (Fechado) │  │ REOPENED (Reab.) │ --> Volta para Assigned / In Progress 
         └──────────────────┘  └──────────────────┘
```
* Casos paralelos na triagem:
    - DUPLICATE (Duplicado): já existe um bug igual aberto.
    - NOT A BUG / INVALID (Não é bug): comportamento está de acordo com os requisitos.
    - DEFERRED / POSTPONED (Adiado): válido, mas deixado para uma versão/sprint futura.
      

---

## Conexão com os Bug Reports do Portfólio (`bug-reports.md`)

Abaixo está como o **Ciclo de Vida do Bug** se aplicaria aos três bugs documentados no arquivo [`bug-reports.md`](./bug-reports.md):

* **`[BUG-01]` (Coursera — resumo exibido em inglês):**
  * Começaria em **New / Open** ao ser registrado e passaria por **Assigned** → **In Progress** quando a equipe de localização/produto investigasse o carregamento do resumo.
  * Após a correção, entraria em **Retest**: eu testaria novamente abrindo uma aula em português e verificando se o resumo aparece no idioma correto. Se funcionasse, iria para **Closed**; se continuasse em inglês, voltaria para **Reopened**.

* **`[BUG-02]` (TikTok — bloqueio na vinculação de aparelho a nova conta):**
  * Entraria como **New / Open** e passaria pela triagem. Como envolve regras de segurança/prevenção a abuso em programas de recompensa e possível retenção de *Device ID*, o time poderia classificá-lo como **Not a Bug** (se for uma regra intencional do sistema) ou **Deferred / Postponed** (caso exija alteração mais profunda na regra de desvinculação).

* **`[BUG-03]` (MEC Livros — botão "Devolver" sem resposta):**
  * Seguiria o fluxo padrão: **New / Open** → **Assigned** → **In Progress**.
  * Quando o time publicasse uma nova versão corrigindo o clique/ação do botão, eu faria o **Retest** no aplicativo: tentaria devolver um livro emprestado antes do prazo. Se o empréstimo fosse encerrado corretamente, o status iria para **Closed**; se o botão continuasse sem responder, seria **Reopened**.

 * **`[BUG-04]` (Shopee — erro ao pesquisar com o caractere `#`):**
  * Registrado como **New / Open** após sessão de teste exploratório e priorizado com baixa urgência na triagem.
  * Caso seja corrigido, seguirá para **Assigned** → **In Progress** (aplicando codificação/sanitização adequada na busca) e depois para **Retest**, onde eu repetiria a busca com `#` para confirmar se retorna resultados ou a mensagem padrão sem erro antes de mover para **Closed**.
