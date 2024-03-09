# APIs Empresa

## GET

### Requisição

Endereço: **http://<server>:<port>/bullcontrol/api/cadastro/v1/empresa/<id>**

Exemplo: **http://localhost:18081/bullcontrol/api/cadastro/v1/empresa/1**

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
    "message": "Empresa nao localizada com o id: 2"
}
```