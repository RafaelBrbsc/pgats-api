# PGATS API

API Rest em Node.js e Express para login, registro, consulta de usuários e transferências, com regras de negócio para aprendizado de testes e automação de API.

## Funcionalidades
- Registro de usuário (não permite duplicados)
- Login (obrigatório informar usuário e senha)
- Consulta de usuários
- Transferência de valores entre usuários
  - Só permite transferências acima de R$ 5.000,00 para favorecidos
  - Para não favorecidos, só permite transferências menores que R$ 5.000,00
- Banco de dados em memória (variáveis)
- Documentação Swagger disponível em `/api-docs`

## Instalação

1. Clone o repositório ou copie os arquivos para sua máquina.
2. Instale as dependências:

```bash
npm install express swagger-ui-express
```

## Como rodar

```bash
node server.js
```

A API estará disponível em `http://localhost:3000`.

## Endpoints principais

- `POST /register` — Registro de usuário
- `POST /login` — Login
- `GET /users` — Listar usuários
- `POST /transfer` — Transferir valores
- `GET /transfers` — Listar transferências
- `GET /api-docs` — Documentação Swagger

## Exemplo de registro
```json
{
  "username": "joao",
  "password": "1234",
  "isFavored": true
}
```

## Exemplo de transferência
```json
{
  "from": "joao",
  "to": "maria",
  "amount": 3000
}
```

## Observações
- O saldo inicial de cada usuário é R$ 10.000,00.
- Não há autenticação JWT/token, apenas regras básicas para facilitar testes automatizados.
- Para rodar testes automatizados, importe o `app.js` no seu teste e utilize Supertest.

---

API criada para fins didáticos de automação e testes de API.
