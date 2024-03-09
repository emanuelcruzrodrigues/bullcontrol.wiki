# APIs Lote

## GET

### Requisição

Endereço: **http://[server]:[port]/bullcontrol/api/cadastro/v1/lote/[numero]**

Exemplo: **[http://localhost:18081/bullcontrol/api/cadastro/v1/lote/100 D](http://localhost:18081/bullcontrol/api/cadastro/v1/lote/100%20D)**

Metodo: **GET**

### Respostas

#### Status: 200 OK

```json
{
    "numero": "100 D",
    "produto": {
        "codigo": "1002",
        "nome": "LUPRANAT M20 S",
        "situacao": "ATIVO",
        "controlaEstoque": "SIM",
        "controlaLote": "SIM",
        "descricaoLoteObrigatoria": "NAO"
    }
}
```

#### Status: 400 Bad Request

```json
{
    "message": "Lote nao localizado com o numero: 100 Z"
}
```