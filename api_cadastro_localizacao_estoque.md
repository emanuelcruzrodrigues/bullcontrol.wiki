# APIs Localização de estoque

## GET

### Requisição

Endereço: **http://[server]:[port]/bullcontrol/api/cadastro/v1/localizacao-estoque/[id]**

Exemplo: **http://localhost:18081/bullcontrol/api/cadastro/v1/localizacao-estoque/1**

Metodo: **GET**

### Respostas

#### Status: 200 OK

```json
{
    "id": 1,
    "razaoSocial": "BULLTRADE INDUSTRIAL LTDA."
}
```

#### Status: 400 Bad Request

```json
{
    "message": "Localizacao estoque nao localizada com o codigo: 122"
}
```