## POST /discipline 
Adiciona uma nova disciplina à grade.
Requer o nome da dsciplina, que deve ser único e o ID do semestre ao qual será adicionada

### Request
```
{
	"name":"Português",
	"semester_id":1,
    "description": "Língua Portuguesa"
}
```

### Response
```
{
  "message": "Disciplina criada com sucesso!",
  "discipline": {
    "id": 8,
    "name": "Português",
    "description": "Língua Portuguesa",
    "created_at": "2021-07-18T20:49:14.952Z",
    "updated_at": "2021-07-18T20:49:14.952Z",
    "semester_id": 1
  }
}
```

## GET /discipline/graph
Redireciona à api do graphviz, que constrói um gráfico a partir da grade curricular

## GET /discipline/index
Retorna todas as disciplinas cadastradas no sistema

### Response
```
{
  "disciplines": [
    {
      "id": 1,
      "name": "Matemática",
      "description": null,
      "created_at": "2021-07-18T19:33:34.886Z",
      "updated_at": "2021-07-18T19:33:34.886Z",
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
}
```

## PUT /discipline/:discipline_id
Altera informaões de uma disciplina já cadastrada

### Request
```
{
	"name":"geometria",
	"description":"formas são importantes"
}
```
### Response
```
{
  "message": "Dependência atualizada com sucesso!",
  "changes": {
    "name": "geometria",
    "description": "formas são importantes"
  }
}
```
