# MerQAdo

MerQAdo é uma API backend simples para controle de estoque de um mini mercado.

O produto tem como objetivo apoiar o cadastro de usuários, autenticação, gestão de produtos e registro de movimentações de entrada e saída de estoque.

## Objetivo do Projeto

Criar uma API REST para demonstrar práticas de qualidade de software, testes automatizados e documentação de testes, seguindo o padrão aplicado no projeto base FielScore.

## Escopo da V1

- Cadastro de usuários
- Login com autenticação JWT
- Cadastro de produtos
- Consulta de produtos
- Atualização de produtos
- Registro de entrada de estoque
- Registro de saída de estoque
- Consulta de histórico de movimentações

## Tecnologias Utilizadas

- Node.js
- Express
- JWT
- bcrypt
- Dados em memória
- Mocha
- SuperTest
- Chai
- Mochawesome
- k6
- Swagger
- GitHub Actions

## Arquitetura Resumida

A aplicação segue o fluxo:

route → middleware → controller → service → model/db

Os dados são armazenados em memória por meio de arrays, sem uso de banco de dados externo.

## Documentação

- [Requisitos Funcionais](Requisitos-Funcionais)
- [Requisitos Não Funcionais](Requisitos-Nao-Funcionais)
- [Épicos e User Stories](Epicos-e-User-Stories)
- [Critérios de Aceite](Criterios-de-Aceite)
- [Casos de Teste](Casos-de-Teste)
- [Plano de Teste](Plano-de-Teste)

## Swagger

A documentação Swagger está disponível ao executar a aplicação:

http://localhost:3000/swagger
