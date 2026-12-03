# HabitFlow

App web para acompanhar hábitos de saúde no dia a dia: consumo de água, exercícios e anotações, com histórico e contagem de dias seguidos cumprindo as metas.

![HTML](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## Funcionalidades

- **Hidratação**: registro do consumo de água com meta diária de 2 litros e aviso quando a meta é atingida
- **Registros**: cadastro do dia com água consumida, se fez exercício e anotações
- **Histórico**: lista dos registros e **ofensiva** (dias seguidos cumprindo as metas)
- Dados salvos numa API REST simulada com `json-server` e no `localStorage`

## Tecnologias

HTML, CSS, JavaScript (fetch API, localStorage) e json-server.

## Como rodar

```bash
git clone https://github.com/kauan-amorimdev/HabitFlow.git
cd HabitFlow
npm install
npm run json-server   # API em http://localhost:3000
```

Depois abra o `index.html` no navegador (ou use a extensão Live Server do VS Code).

## O que aprendi

Foi meu primeiro projeto consumindo uma API com `fetch`: cadastro, listagem e cálculo de sequência de dias a partir dos registros. Esse projeto me levou a estudar back-end para construir a API de verdade.

## Autor

**Kauan Amorim Cordeiro**, estudante de ADS no IFPB, campus Cajazeiras.
