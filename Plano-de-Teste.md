# Plano de Teste

## Objetivo

Validar as principais funcionalidades da API MerQAdo, garantindo que os fluxos de autenticação, produtos e movimentações atendam às regras definidas.

## Escopo

Estão no escopo dos testes:

- Cadastro de usuário
- Login
- Cadastro de produto
- Consulta de produtos
- Atualização de produto
- Entrada de estoque
- Saída de estoque
- Consulta de movimentações

Fora do escopo:

- Banco de dados externo
- Interface gráfica
- Deploy
- Testes de segurança avançados

## Estratégia de Testes

Os testes serão realizados por meio de requisições HTTP para a API.

Serão utilizados testes automatizados funcionais para validar regras de negócio e testes não funcionais básicos para demonstrar execução de performance.

## Tipos de Testes

### Testes Funcionais

Testes de integração com foco nos endpoints da API.

Ferramentas:

- Mocha
- SuperTest
- Chai
- Mochawesome

### Testes Não Funcionais

Testes simples de performance com carga leve.

Ferramenta:

- k6

## Ambiente de Testes

- Sistema operacional local
- Node.js
- API executando em http://localhost:3000
- Dados armazenados em memória
- Swagger disponível em /swagger

## Ferramentas Utilizadas

- Visual Studio Code
- Node.js
- npm
- Mocha
- SuperTest
- Chai
- Mochawesome
- k6
- GitHub Actions
- Postman

## Critérios de Entrada

- Código da API implementado
- Dependências instaladas
- API executando sem erro
- Fixtures disponíveis
- Helper de autenticação disponível
- Swagger atualizado

## Critérios de Saída

- Testes funcionais executados
- Relatório Mochawesome gerado
- Scripts de performance disponíveis
- Defeitos identificados registrados como issues
- Pipeline executado no GitHub Actions

## Riscos

- Dados em memória são perdidos ao reiniciar a aplicação
- Testes podem depender da ordem de execução por compartilharem dados em memória
- Testes de performance são básicos e não representam carga real de produção
- API não possui banco de dados persistente
