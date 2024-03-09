# APIs Programação

## GET

### Requisição

Endereço: **http://[server]:[port]/bullcontrol/api/cadastro/v1/programacao/[id]**

Exemplo: **http://localhost:18081/bullcontrol/api/cadastro/v1/programacao/28359**

Metodo: **GET**

### Respostas

#### Status: 200 OK

```json
{
    "id": 28359,
    "nome": "ACOUSTIC CONTROL 231004",
    "dtAbertura": "2023-10-04",
    "situacao": "ATIVO"
}
```

#### Status: 400 Bad Request

```json
{
    "message": "Programacao nao localizada com o id: 283590"
}
```