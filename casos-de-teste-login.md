# Suíte de Testes: Funcionalidade de Login (Gmail)

**Módulo:** Autenticação (Fluxo em 2 etapas: E-mail → Palavra-passe)  
**Ambiente:** Web / Mobile  
**Autor:** [Dayane Pereira]  

---

### CT-001: Login com e-mail e palavra-passe válidos (Cenário Positivo)
* **Objetivo:** Validar que o usuário consegue acessar a caixa de entrada utilizando credenciais válidas.
* **Pré-condições:** O usuário possui uma conta Google ativa e está na tela inicial de login.
* **Passo a Passo:**
  1. Na primeira tela (campo de e-mail), preencher um endereço de e-mail válido.
  2. Clicar em "Seguinte".
  3. Na segunda tela (campo de palavra-passe), preencher a senha correta.
  4. Clicar em "Seguinte".
* **Resultado Esperado:** O sistema autentica o usuário e redireciona para a página da caixa de entrada do Gmail.
* **Status:** [x] Passou | [ ] Falhou

---

### CT-002: Login com palavra-passe incorreta (Cenário Negativo)
* **Objetivo:** Garantir que o sistema bloqueia o acesso e exibe mensagem orientativa quando a senha está errada.
* **Pré-condições:** O usuário está na tela de login com um e-mail válido.
* **Passo a Passo:**
  1. Na primeira tela, preencher um e-mail válido e clicar em "Seguinte".
  2. Na segunda tela, preencher uma palavra-passe incorreta.
  3. Clicar em "Seguinte".
* **Resultado Esperado:** O usuário permanece na tela de palavra-passe e o sistema exibe a mensagem: *"Palavra-passe incorreta. Tente novamente ou clique em 'Esqueceu-se da palavra-passe?' para ver mais opções."*
* **Status:** [x] Passou | [ ] Falhou

---

### CT-003: Login com e-mail inexistente ou formato inválido (Cenário Negativo)
* **Objetivo:** Verificar o comportamento do sistema ao informar um endereço de e-mail não cadastrado ou inválido.
* **Pré-condições:** O usuário está na primeira tela de login (campo de e-mail).
* **Passo a Passo:**
  1. Preencher o campo de e-mail com um endereço inválido ou não cadastrado.
  2. Clicar em "Seguinte".
* **Resultado Esperado:** O sistema não avança para a tela de senha, permanece na mesma página e exibe a mensagem: *"Não foi possível encontrar esta conta. Esqueceu o e-mail?"*
* **Status:** [x] Passou | [ ] Falhou

---

### CT-004: Tentativa de login com campo de e-mail vazio (Cenário Negativo)
* **Objetivo:** Validar que o sistema impede o avanço quando nenhum e-mail ou telefone é informado.
* **Pré-condições:** O usuário está na primeira tela de login com o campo de e-mail em branco.
* **Passo a Passo:**
  1. Manter o campo de e-mail vazio.
  2. Clicar em "Seguinte".
* **Resultado Esperado:** O usuário permanece na mesma tela e o sistema exibe o alerta *"Introduza um e-mail ou número de telefone"* junto à opção *"Esqueceu o e-mail?"*.
* **Status:** [x] Passou | [ ] Falhou

---

### CT-005: Tentativa de avançar com campo de palavra-passe vazio (Cenário Negativo)
* **Objetivo:** Validar que o sistema impede o envio do formulário quando o campo de senha está em branco.
* **Pré-condições:** O usuário informou um e-mail válido na primeira etapa e está na tela de palavra-passe.
* **Passo a Passo:**
  1. Manter o campo "Introduza a sua palavra-passe" vazio.
  2. Clicar em "Seguinte".
* **Resultado Esperado:** O sistema não realiza o login, permanece na tela de senha e exibe mensagem solicitando o preenchimento da palavra-passe.
* **Status:** [x] Passou | [ ] Falhou
