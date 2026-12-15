# Estratégia de Automação: Seletores, Estabilidade, BDD e Estrutura E2E

Anotações práticas sobre como estruturar testes automatizados confiáveis, escolher seletores resilientes, escrever cenários em Gherkin (BDD) e organizar scripts E2E no padrão AAA.

---

## 1. Estratégia de Seletores (*Locators*)

Para que um script de automação não quebre a cada pequena alteração visual na interface, os seletores devem priorizar atributos estáveis em vez de caminhos estruturais ou classes de estilo.

| Tipo de Seletor | Exemplo | Classificação | Por que usar ou evitar? |
| :--- | :--- | :--- | :--- |
| **Atributo de Teste (`data-testid`)** | `data-testid="login-submit-button"` | **Recomendado (Ouro)** | Criado exclusivamente para testes; não depende de CSS nem de tradução de texto. |
| **ID Único / Papel Semântico** | `#email-input` ou `getByRole('button')` | **Recomendado** | Identificadores únicos ou papéis de acessibilidade são estáveis e semânticos. |
| **Texto Visível Puro** | `text="Entrar"` | **Usar com cautela** | Pode falhar se o sistema mudar de idioma ou sofrer ajustes de microcopy. |
| **Classes CSS de Estilo** | `.btn-azul-grande` / `.css-19x8a` | **Evitar (Frágil)** | Quebram facilmente quando o layout ou framework de estilos é atualizado. |
| **XPath Absoluto** | `/html/body/div[2]/form/button[1]` | **Evitar (Crítico)** | Qualquer nova `<div>` adicionada na página invalida o caminho e quebra o teste. |

---

## 2. Asserções (*Assertions*) e Critérios de Estabilidade

* **Asserções:** São as validações explícitas que comparam o resultado obtido com o esperado (ex.: verificar mudança de URL, visibilidade de mensagem ou código de resposta HTTP). Um script sem asserção apenas navega sem garantir qualidade.
* **Prevenção de *Flaky Tests* (Testes Instáveis):**
  1. **Esperas inteligentes (*Auto-waiting* / *Explicit Waits*):** Aguardar o estado do elemento (ex.: ficar visível ou clicável) em vez de usar pausas fixas cegas (`sleep`).
  2. **Independência entre testes:** Cada teste deve rodar isoladamente, sem depender da execução ou ordem de outro cenário.
  3. **Massa de dados controlada:** Utilizar dados dedicados ao ambiente de testes para evitar conflitos externos.
  4. **Escopo focado:** Validar um comportamento claro por caso de teste para facilitar o diagnóstico rápido em caso de falha.

---

## 3. BDD e Sintaxe Gherkin (`Dado / Quando / Então`)

O **BDD (*Behavior-Driven Development*)** alinha regras de negócio entre PO, Devs e QAs por meio de cenários legíveis escritos em **Gherkin**:

```gherkin
Funcionalidade: Autenticação de Usuário

  Cenário: Tentativa de login com senha inválida
    Dado que o usuário está na tela de login
    Quando ele informa um e-mail cadastrado e digita uma senha incorreta
    E clica no botão "Entrar"
    Então o sistema deve permanecer na tela de login
    E exibir uma mensagem informando que o e-mail ou a senha estão inválidos
```

---

## 4. Estrutura de um Script E2E (Padrão AAA)

Os scripts *End-to-End* (como em **Playwright** ou **Cypress**) seguem o padrão **AAA (*Arrange, Act, Assert*)**:

```javascript
import { test, expect } from '@playwright/test';

test('deve exibir erro ao tentar login com senha inválida', async ({ page }) => {
  // 1. ARRANGE (Preparar o cenário / Dado)
  await page.goto('[https://exemplo.com/login](https://exemplo.com/login)');

  // 2. ACT (Executar ações com seletores estáveis / Quando)
  await page.getByTestId('input-email').fill('qa.teste@exemplo.com');
  await page.getByTestId('input-password').fill('senhaErrada123');
  await page.getByTestId('btn-login').click();

  // 3. ASSERT (Validar o resultado esperado / Então)
  await expect(page).toHaveURL(/.*login/);
  await expect(page.getByTestId('error-banner')).toBeVisible();
});
```
