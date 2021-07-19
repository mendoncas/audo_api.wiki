O sistema foi elaborado com base nos requisitos funcionais:
* Como coordenação, posso manipular a grade de disciplina de um curso;
* Como coordenação, visualizo a grade de disciplinar de um curso de forma visual, com os semestres em níveis e com as conexões de
pré-requisitos;
* Como coordenação, assinalo que um aluno foi aprovado em uma disciplina;
* Como coordenação, dou sugestões de matrícula para os alunos de acordo com as disciplinas que ele já foi aprovado;

Inicalmente, um [modelo do banco de dados](https://dbdiagram.io/d/60f575374ed9be1c05d2cda2) foi elaborado para esclarecer as relações entre as principais entidades do sistema.
As entidades primárias da aplicação :

* Estudante

* Disciplinas

* Semestre

As relações entre essas entidades são:

* Disciplinas Completas por Estudante
* Dependências entre Disicplinas (ou pré-requisitos)
