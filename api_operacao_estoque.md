# APIs Operação de estoque

## GET

### Requisição

Endereço: **http://[server]:[port]/bullcontrol/api/cadastro/v1/operacao-estoque/[codigo]**

Exemplo: **http://localhost:18081/bullcontrol/api/cadastro/v1/operacao-estoque/SP**

Metodo: **GET**

### Respostas

#### Status: 200 OK

```json
{
    "codigo": "SP",
    "tipo": "SAIDA",
    "nome": "SAIDA POR PERDA"
}
```

#### Status: 400 Bad Request

```json
{
    "message": "Operacao estoque nao localizada com o codigo: SPx"
}
```