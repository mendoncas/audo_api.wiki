# Rotas para Estudante

# Rotas para Disciplinas


# Rotas para Disciplinas Completas
## POST /completed_discipline
Registra que um aluno foi aprovado em uma disciplina.
Requer o ID de um aluno cadastrado e o da disciplina a ser completa.
Previne que um aluno complete uma disciplina sem completar suas depenências.

### Request
```
{
	"student_id":1,
	"discipline_id":1
}
```

### Response
```
{
  "message": "Disciplina completa com sucesso!",
  "completed_discipline": {
    "id": 1,
    "student_id": 1,
    "discipline_id": 1,
    "created_at": "2021-07-18T20:14:33.561Z",
    "updated_at": "2021-07-18T20:14:33.561Z"
  }
}
```
## GET /completed_discipline/:student_id
Retorna as disciplinas completas por um estudante.
Requer ID do estudante no path

### Response
```
[
  {
    "id": 1,
    "student_id": 1,
    "discipline_id": 1,
    "created_at": "2021-07-18T20:14:33.561Z",
    "updated_at": "2021-07-18T20:14:33.561Z"
  }
]
```

# Rotas para Semestre
Adiciona um novo semestre

### Response
```
{
  "message": "Semestre criado com sucesso!",
  "semester": {
    "id": 4,
    "name": "",
    "created_at": "2021-07-18T19:33:18.142Z",
    "updated_at": "2021-07-18T19:33:18.142Z"
  }
}
```