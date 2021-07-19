## POST /discipline/dependency

Adiciona uma relação de dependência entre uma disciplina existente e outra disciplina.
Requer o id da disciplina e o id da dependência e previne a criação de relações cíclicas ou redundantes de dependência.

### Request
```
{
	"discipline_id":5,
	"dependency_id":2
}
```

### Response
```
{
  "message": "Dependência registrada com sucesso!",
  "dependency": {
    "id": 5,
    "discipline_id": 5,
    "dependency_id": 2,
    "created_at": "2021-07-18T19:42:00.134Z",
    "updated_at": "2021-07-18T19:42:00.134Z"
  }
}
```

## GET /discipline/dependency/:discipline_id
Retorna todas as dependências de uma disciplina

### Response
```
[
  {
    "id": 3,
    "discipline_id": 4,
    "dependency_id": 3,
    "created_at": "2021-07-14T21:20:19.800Z",
    "updated_at": "2021-07-14T21:20:19.800Z"
  },
  {
    "id": 4,
    "discipline_id": 4,
    "dependency_id": 3,
    "created_at": "2021-07-14T21:20:21.793Z",
    "updated_at": "2021-07-14T21:20:21.793Z"
  },
  {
    "id": 5,
    "discipline_id": 4,
    "dependency_id": 3,
    "created_at": "2021-07-14T21:20:22.738Z",
    "updated_at": "2021-07-14T21:20:22.738Z"
  }
]
```

## DELETE /discipline/dependency/:dependency_id
Destrói uma dependência a parir do seu id, que deve ser fornecido no path

### Response
```
{
  "message": "Dependência removida com sucesso!"
}
```