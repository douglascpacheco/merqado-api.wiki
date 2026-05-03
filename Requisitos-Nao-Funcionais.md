# Requisitos Não Funcionais

## RNF-001 — Segurança

### Descrição

O sistema deve proteger rotas privadas por autenticação JWT.

### Regras Associadas

- Rotas protegidas devem exigir token
- Token inválido deve impedir acesso
- Senhas devem ser criptografadas

## RNF-002 — Performance

### Descrição

O sistema deve possuir testes não funcionais básicos com k6.

### Regras Associadas

- A carga deve ser leve
- Os scripts devem validar login, produtos e movimentações
- O objetivo é demonstrar estrutura de teste de performance

## RNF-003 — Usabilidade

### Descrição

O sistema deve utilizar padrão REST e respostas simples.

### Regras Associadas

- Respostas de sucesso devem conter message e data
- Respostas de erro devem conter error
- Endpoints devem estar documentados no Swagger

## RNF-004 — Confiabilidade

### Descrição

O sistema deve validar regras de negócio antes de registrar informações.

### Regras Associadas

- Dados inválidos devem retornar erro
- Recursos inexistentes devem retornar 404
- A movimentação de estoque deve atualizar o produto corretamente

## RNF-005 — Manutenibilidade

### Descrição

O sistema deve seguir organização simples de camadas.

### Regras Associadas

- Controllers devem orquestrar requisições
- Services devem concentrar regras de negócio
- Models devem representar dados em memória
- Rotas devem ser separadas por domínio
