# Fundamentos de API REST e JSON para QA

Anotações práticas sobre como aplicações cliente (mobile/web) se comunicam com servidores por meio de APIs REST, formatos de dados JSON e códigos de status HTTP.

---

## 1. Principais Métodos HTTP (Operações)

| Método | Ação (CRUD) | Exemplo Prático no Dia a Dia |
| :--- | :--- | :--- |
| **`GET`** | **Read** (Consultar) | Buscar dados de um CEP, listar produtos ou carregar perfil de usuário. |
| **`POST`** | **Create** (Criar) | Cadastrar um novo usuário, criar um pedido ou enviar um comentário. |
| **`PUT` / `PATCH`** | **Update** (Atualizar) | Editar endereço de entrega (`PUT` substitui tudo; `PATCH` altera só um campo). |
| **`DELETE`** | **Delete** (Remover) | Excluir um item do carrinho ou apagar uma publicação. |

---

## 2. Status Codes HTTP mais Validados por QA

* **Família `2xx` (Sucesso):**
  * **`200 OK`:** Requisição bem-sucedida (comum em `GET`, `PUT`, `DELETE`).
  * **`201 Created`:** Novo recurso criado com sucesso no servidor (comum em `POST`).
* **Família `4xx` (Erro do Cliente / Dados Inválidos):**
  * **`400 Bad Request`:** Dados enviados com formato inválido ou campo obrigatório ausente.
  * **`401 Unauthorized`:** Usuário não autenticado (token inválido ou ausente).
  * **`403 Forbidden`:** Usuário autenticado, mas sem permissão para acessar aquele recurso.
  * **`404 Not Found`:** Rota ou registro solicitado não existe.
* **Família `5xx` (Erro do Servidor):**
  * **`500 Internal Server Error`:** Falha inesperada no servidor ao processar a requisição (alerta crítico para reporte de bug).

---

## 3. Exemplo Prático de Requisição e Resposta JSON (API ViaCEP)

### Cenário A — Consulta de CEP válido
* **Requisição:** `GET https://viacep.com.br/ws/01001010/json/`
* **Status HTTP esperado:** `200 OK`
* **Resposta JSON retornada:**

```json
{
  "cep": "01001-010",
  "logradouro":"Rua Filipe de Oliveira",
  "complemento": "",
  "unidade": "",
  "bairro": "Sé",
  "localidade": "São Paulo",
  "uf": "SP",
  "estado": "São Paulo",
  "regiao": "Sudeste",
  "ibge": "3550308",
  "ddd": "11"
}
```

### Cenário B — Consulta de CEP inexistente
* **Requisição:** `GET https://viacep.com.br/ws/99999999/json/`
* **Status HTTP esperado:** `200 OK`
* **Resposta JSON retornada:**

```json
{
  "erro": "true"
}
```

---

## 4. Casos de Teste de API Executados na Prática

Execução de 5 cenários de teste (`GET`) utilizando as APIs públicas **ViaCEP** e **JSONPlaceholder** para validar códigos HTTP, estrutura (contrato) do JSON e tratamento de entradas inválidas.

| ID | Cenário | Método e Endpoint | Resultado Esperado | Resultado Obtido | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`[API-01]`** | Consulta de CEP válido (Caminho Feliz) | `GET` `https://viacep.com.br/ws/01001000/json/` | Status `200 OK` e JSON contendo os campos `cep`, `logradouro`, `bairro`, `localidade` e `uf` preenchidos corretamente. | Retornou `200 OK` com os dados completos de Praça da Sé, São Paulo - SP. | **Passou** |
| **`[API-02]`** | Consulta de CEP mal formatado (< 8 dígitos) | `GET` `https://viacep.com.br/ws/123/json/` | Erro do cliente `400 Bad Request` indicando formato de CEP inválido, sem quebrar o servidor (`500`). | API rejeitou a requisição e retornou erro `400 Bad Request`. | **Passou** |
| **`[API-03]`** | Buscar postagem específica por ID válido | `GET` `https://jsonplaceholder.typicode.com/posts/1` | Status `200 OK` e objeto JSON único com `"id": 1` e chaves `userId`, `title` e `body`. | Retornou `200 OK` com o objeto JSON correspondente ao `id: 1`. | **Passou** |
| **`[API-04]`** | Buscar postagem com ID inexistente | `GET` `https://jsonplaceholder.typicode.com/posts/999999` | Status `404 Not Found` e resposta vazia `{}` sem expor erro interno do servidor. | Retornou `404 Not Found` com objeto JSON vazio `{}`. | **Passou** |
| **`[API-05]`** | Filtrar lista de postagens por `userId` | `GET` `https://jsonplaceholder.typicode.com/posts?userId=1` | Status `200 OK` e Array JSON `[...]` contendo apenas registros com `"userId": 1`. | Retornou `200 OK` com a lista filtrada de postagens do usuário 1. | **Passou** |

### Pontos Validados na Execução
* **Contrato JSON:** Verificação da presença das chaves obrigatórias e dos tipos de dados (strings entre aspas e números inteiros).
* **Partição de Equivalência & Limites:** Validação de entradas válidas (`01001000`, `id=1`), entradas inexistentes (`id=999999`) e formato fora do padrão (`123`).
