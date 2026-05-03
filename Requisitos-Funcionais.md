# Requisitos Funcionais

## RF-001 — Cadastro de usuário

### Descrição

O sistema deve permitir o cadastro de usuários para acesso à API.

### Regras Associadas

- Nome, e-mail e senha são obrigatórios
- O e-mail deve ser único
- A senha deve ser armazenada de forma criptografada
- A senha não deve ser retornada na resposta

## RF-002 — Login

### Descrição

O sistema deve permitir login de usuários cadastrados.

### Regras Associadas

- E-mail e senha são obrigatórios
- Credenciais inválidas devem ser bloqueadas
- O login válido deve retornar token JWT

## RF-003 — Cadastro de produto

### Descrição

O sistema deve permitir o cadastro de produtos no estoque.

### Regras Associadas

- Nome é obrigatório
- Nome não pode duplicar produto ativo
- Preço deve ser maior que zero
- Quantidade deve ser maior ou igual a zero
- Estoque mínimo deve ser maior ou igual a zero
- Status deve ser ATIVO ou INATIVO

## RF-004 — Consulta de produtos

### Descrição

O sistema deve permitir a consulta de produtos cadastrados.

### Regras Associadas

- A listagem deve retornar produtos ativos
- A consulta por ID deve retornar o produto encontrado
- Produto inexistente deve retornar erro

## RF-005 — Atualização de produto

### Descrição

O sistema deve permitir a atualização de dados de produtos existentes.

### Regras Associadas

- Produto deve existir
- As regras de cadastro devem ser mantidas na atualização
- Nome atualizado não pode duplicar produto ativo

## RF-006 — Entrada de estoque

### Descrição

O sistema deve permitir registrar entrada de estoque para produto ativo.

### Regras Associadas

- Produto deve existir
- Produto deve estar ATIVO
- Quantidade deve ser maior que zero
- O estoque do produto deve ser atualizado
- A movimentação deve ser registrada no histórico

## RF-007 — Saída de estoque

### Descrição

O sistema deve permitir registrar saída de estoque para produto ativo.

### Regras Associadas

- Produto deve existir
- Produto deve estar ATIVO
- Quantidade deve ser maior que zero
- A saída não pode exceder o estoque disponível
- O estoque do produto deve ser atualizado
- A movimentação deve ser registrada no histórico

## RF-008 — Consulta de movimentações

### Descrição

O sistema deve permitir consultar o histórico de movimentações de estoque.

### Regras Associadas

- A rota deve ser protegida por autenticação
- O retorno deve conter as movimentações registradas
