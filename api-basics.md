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
