# APIs Produto

## GET

### Produto

Endereço: **http://[server]:[port]/bullcontrol/api/cadastro/v1/produto/[codigo]**

Exemplo: **http://localhost:18081/bullcontrol/api/cadastro/v1/produto/20127**

Metodo: **GET**

### Respostas

#### Status: 200 OK

```json
{
    "codigo": "20127",
    "nome": "PAINEL AT A 1138 LDR100 BR50 N BR50 N",
    "situacao": "ATIVO",
    "controlaEstoque": "SIM",
    "controlaLote": "SIM",
    "descricaoLoteObrigatoria": "NAO"
}
```

#### Status: 400 Bad Request

```json
{
    "message": "Produto nao localizada com o codigo: 20127A"
}
```