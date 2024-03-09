# APIs Requisição de estoque

## Salvar

### Requisição

Endereço: **http://[server]:[port]/bullcontrol/api/estoque/v1/requisicao**

Exemplo: **http://localhost:18081/bullcontrol/api/estoque/v1/requisicao**

Metodo: **POST**

```json
{
    "idEmpresa": 1
    ,"cdProduto": "1287"
    ,"nrPed": "T 2023/020"
    ,"idProgramacao": 28359
    ,"lote": {
        "numero": "7561S",
        "observacoes": "teste 2112"
    }

    /** ENTRADA */
    ,"tipo": "E"
    ,"cdOperacaoEstoqueEntrada": "EG"
    ,"cdLocalizacaoEstoqueEntrada": "2"
    ,"quantidadeA": 1.0
    ,"quantidadeB": 2.0
    /**/

    /** SAIDA 
    ,"tipo": "S"
    ,"cdOperacaoEstoqueEntrada": "SP"
    ,"cdLocalizacaoEstoqueEntrada": "2"
    ,"quantidadeA": 1.0
    ,"quantidadeB": 2.0
    /**/

    /** REGULARIZACAO SAIDA */
    ,"cdOperacaoEstoqueRegularizacaoSaida": "SAQ"
    ,"cdLocalizacaoEstoqueRegularizacaoSaida": "2"
    ,"quantidadeRegularizacaoA": 1.5
    ,"quantidadeRegularizacaoB": 2.5
    /**/

    /** REGULARIZACAO ENTRADA 
    ,"cdOperacaoEstoqueRegularizacaoEntrada": "EG"
    ,"cdLocalizacaoEstoqueRegularizacaoEntrada": "2"
    ,"quantidadeRegularizacaoA": 1.5
    ,"quantidadeRegularizacaoB": 2.5
    /**/

}
```

As regras de obrigatoriedade e comportamentos são as mesmas do programa [B14 - Transformação de Materiais](B14).

### Respostas

#### Status: 200 OK

```json
{
    "id": 91927,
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
    "message": "O campo \"Empresa\" deve estar preenchido com um valor válido\nO campo \"Produto\" deve estar preenchido com um valor válido\nO campo \"Tipo\" deve estar preenchido com um valor válido\nO campo \"Quantidade A\" deve estar preenchido com um valor válido\nO campo \"Quantidade B\" deve estar preenchido com um valor válido"
}
```

## Excluir

### Requisição

Endereço: **http://[server]:[port]/bullcontrol/api/estoque/v1/requisicao/[id]**

Exemplo: **http://localhost:18081/bullcontrol/api/estoque/v1/requisicao/91927**

Metodo: **DELETE**

### Respostas

#### Status: 200 OK

```json
{
    "id": 91927,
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
    "message": "Requisicao de estoque nao localizada com o id: 919270"
}
```

#### Status: 500 Internal Server Error

Ocorre quando o servidor do Bullcontrol considera a requisição inválida.

```json
{
    "message": "Registro com situação Cancelado não pode ser alterado"
}
```