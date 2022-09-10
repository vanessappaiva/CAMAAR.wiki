# Issue [#42](https://github.com/EngSwCIC/CAMAAR/issues/42)
Eu como administrador
<br>Quero visualizar as avaliações de todas a turmas de uma maneira rápida e simples
<br>A fim de avaliar o desempenho das turmas do CIC no semestre atual

## Features implementadas
### Backend
Desenvolvedor: Maycon Fabio (200059742)

Rota para receber os relatórios `GET /cclasses/reports`. Relatórios com as questões do tipo likert scale e suas respostas.
Ainda há a necessidade de melhoria nas queries, muito provavelmente há formas de melhorá-las. Os **testes em rspec** também foram feitos.

Requisição:
`GET /cclasses/reports?semester=2021.2`

Formato da resposta:
```ts
{
  id: number,
  name: string,
  description: string,
  semester: string,
  survey_questions: {
    id: number,
    survey_id: number,
    question_type_id: number,
    question: string,
    likert_scale_questions: {
      id: number,
      question: string,
      scale_points: number,
      survey_question_id: number,
      answers: number[]
    }[]
  }
}[]
```

### Frontend
Desenvolvedor: Maycon Fabio (200059742)

Página para visualização de avaliações das turmas `/reports`.

Visualização de um gráfico de barras com a média de respostas para cada questão. A página ainda está em um estado bem inicial, ela faz a requisição para o backend na rota `GET /cclasses/reports?semester=2021.2` e exibe suas informações formatadas. 

Para isso ele usa o componente `BarChart` que recebe um `datasets`. A prop `datasets` tem o formato:
```ts
{
  label: string, // "título"
  data: { // dados que serão exibidos
    label: string,
    data: string,
  }[]
}
```

Ainda precisa de melhorias, precisamos indicar a pergunta que cada barra corresponde, assim como a turma. Os testes BDD feitos na sprint 1 para o front ainda não estão implementados, estão escritos, mas não funcionam ainda.

