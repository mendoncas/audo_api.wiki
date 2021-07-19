
## GET /student
Retorna todos os estudantes no sistema

### Response:
```
{
  "students": [
    {
      "id": 1,
      "name": "Ricardo",
      "created_at": "2021-07-18T20:14:03.240Z",
      "updated_at": "2021-07-18T20:14:03.240Z"
    }
  ]
}
```
## GET /student/recommendation/:student_id
Retorna uma recomendação de disciplinas a serem cursadas, com base nas disciplinas já completas de um estudante. As disciplinas são ordenadas por semestre. Requer o ID do estudante no path

### Response
```
[
  {
    "id": 8,
    "name": "Português",
    "description": null,
    "created_at": "2021-07-18T20:49:14.952Z",
    "updated_at": "2021-07-18T20:49:14.952Z",
    "semester_id": 1
  },
  {
    "id": 2,
    "name": "Física",
    "description": null,
    "created_at": "2021-07-18T19:33:53.628Z",
    "updated_at": "2021-07-18T19:33:53.628Z",
    "semester_id": 2
  },
  {
    "id": 3,
    "name": "Álgebra",
    "description": null,
    "created_at": "2021-07-18T19:34:07.127Z",
    "updated_at": "2021-07-18T19:34:07.127Z",
    "semester_id": 2
  }
]
```
## POST /student
Cadastra um novo estudante no sistema

### Request
```
{
	"name":"Ricardo"
}
```
### Response
```
{
  "message": "Estudante criado com sucesso!",
  "student": {
    "id": 1,
    "name": "Ricardo",
    "created_at": "2021-07-18T20:14:03.240Z",
    "updated_at": "2021-07-18T20:14:03.240Z"
  }
}
```

