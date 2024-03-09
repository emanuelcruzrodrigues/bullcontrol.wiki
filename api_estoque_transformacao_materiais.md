# APIs Transformação de materiais

## Salvar

### Requisição

Endereço: **http://[server]:[port]/bullcontrol/api/estoque/v1/transformacao-materiais**

Exemplo: **http://localhost:18081/bullcontrol/api/estoque/v1/transformacao-materiais**

Metodo: **POST**

```json
{
    
    "idEmpresa": 1,
    "nrPed": "T 2023/020",
    "idProgramacao": 28359,
    "origens": [
        {
            "cdProduto": "3815",
            "lote": {
                "numero": "7899S",
                "observacoes": "teste 1"
            },
            "cdOperacaoEstoqueSaida": "ST",
            "cdLocalizacaoEstoqueSaida": "1",
            "quantidadeA": 1.0,
            "quantidadeB": 0.152
        }
    ],
    "destinos": [
        {
            "cdProduto": "4398",
            "lote": {
                "numero": "8T",
                "comprimento": 2000,
                "largura": 1000,
                "observacoes": "teste 3"
            },
            "cdOperacaoEstoqueEntrada": "ET",
            "cdLocalizacaoEstoqueEntrada": "1",
            "quantidadeA": 2.0,
            "quantidadeB": 0.13
        }
    ]
}
```

As regras de obrigatoriedade e comportamentos são as mesmas do programa [B14 - Transformação de Materiais](B14).


### Respostas

#### Status: 200 OK

```json
{
    "id": 54100,
    "situacao": "NORMAL",
    "empresa": {
        "id": 1,
        "razaoSocial": "BULLTRADE INDUSTRIAL LTDA."
    },
    "programacao": {
        "id": 28359,
        "nome": "ACOUSTIC CONTROL 231004",
        "dtAbertura": "2023-10-04",
        "situacao": "ATIVO"
    },
    "ped": {
        "numero": "T 2023/020",
        "titulo": "BLOCOS - PNC 895 - MATERIAIS ANASTACIO COD. 1672 COM MAIS EXPANSÃO"
    }
}
```

#### Status: 500 Internal Server Error

Ocorre quando o servidor do Bullcontrol considera a requisição inválida.

```json
{
    "message": "O campo \"Empresa\" deve estar preenchido com um valor válido\nTransformação de materiais deve possuir ao menos um(a) Origem\nTransformação de materiais deve possuir ao menos um(a) Destino"
}
```

## Excluir

### Requisição

Endereço: **http://[server]:[port]/bullcontrol/api/estoque/v1/transformacao-materiais/[id]**

Exemplo: **http://localhost:18081/bullcontrol/api/estoque/v1/transformacao-materiais/54101**

Metodo: **DELETE**

### Respostas

#### Status: 200 OK

```json
{
    "id": 54101,
    "situacao": "CANCELADO",
    "empresa": {
        "id": 1,
        "razaoSocial": "BULLTRADE INDUSTRIAL LTDA."
    },
    "programacao": {
        "id": 28359,
        "nome": "ACOUSTIC CONTROL 231004",
        "dtAbertura": "2023-10-04",
        "situacao": "ATIVO"
    },
    "ped": {
        "numero": "T 2023/020",
        "titulo": "BLOCOS - PNC 895 - MATERIAIS ANASTACIO COD. 1672 COM MAIS EXPANSÃO"
    }
}
```

#### Status: 400 Bad Request

```json
{
    "message": "Transformacao de materiais nao localizada com o id: 541012"
}
```

#### Status: 500 Internal Server Error

Ocorre quando o servidor do Bullcontrol considera a requisição inválida.

```json
{
    "message": "Transformação de materiais já está cancelado(a)"
}
```