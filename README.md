# Atividade 1 — Consulta de CEP no cadastro da equipe

## Testes da API (Thunder Client)

### 1. CEP Válido (`01001000`) — Status 200 OK
![CEP Válido](./atividade1senai/prints/Captura%20de%20tela%202026-11-28%20225949.png)

### 2. CEP Inexistente (`99999999`) — Status 200 OK (`{"erro": true}`)
![CEP Inexistente](./atividade1senai/prints/Captura%20de%20tela%202026-11-28%20230323.png)

### 3. CEP Incompleto (`01001`) — Status 400 Bad Request
![CEP Incompleto](./atividade1senai/prints/Captura%20de%20tela%202026-11-28%20230526.png)

## Atividade 2 — Lista de uma API aberta (BrasilAPI)

- **API utilizada:** BrasilAPI — Feriados Nacionais (`https://brasilapi.com.br/api/feriados/v1/2026`)
- **Campos exibidos:** `date`, `name` e `type`

### Teste da API no Thunder Client — Status 200 OK
![Teste BrasilAPI Feriados](./atividade1senai/prints/Captura%20de%20tela%202026-11-29%20194112.png)
