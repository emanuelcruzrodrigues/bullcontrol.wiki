# Empresa APIs

## GET

### Requisição

Endereço: **http://<server>:<port>/bullcontrol/api/cadastro/v1/ped/<tipo>_<ano>.<numero>**

Exemplo: **http://localhost:18081/bullcontrol/api/cadastro/v1/ped/T_2023.020**

Metodo: GET

### Respostas

#### Status: 200 OK

```json
{
    "numero": "T 2023/020",
    "titulo": "BLOCOS - PNC 895 - MATERIAIS ANASTACIO COD. 1672 COM MAIS EXPANSÃO"
}
```

#### Status: 400 Bad Request

```json
{
    "message": "P&D nao localizado com o nr: T 2023/029"
}
```