# Épicos e User Stories

## Épico 1 — Autenticação

### US-001 — Cadastro de usuário

Como usuário da API, quero cadastrar uma conta para acessar os recursos protegidos do sistema.

### Contexto de Uso

O usuário precisa ser cadastrado antes de realizar login e acessar as rotas privadas.

### US-002 — Login

Como usuário cadastrado, quero realizar login para receber um token de autenticação.

### Contexto de Uso

O token JWT será utilizado para acessar produtos e movimentações.

## Épico 2 — Gestão de Produtos

### US-003 — Cadastro de produto

Como usuário autenticado, quero cadastrar produtos para controlar o estoque do mini mercado.

### Contexto de Uso

O produto precisa ter nome, preço, quantidade, estoque mínimo e status.

### US-004 — Consulta de produtos

Como usuário autenticado, quero consultar produtos para visualizar os itens disponíveis no estoque.

### Contexto de Uso

A consulta pode ser feita por listagem ou por ID.

### US-005 — Atualização de produto

Como usuário autenticado, quero atualizar produtos para manter os dados do estoque corretos.

### Contexto de Uso

O usuário pode alterar dados do produto, respeitando as regras de validação.

## Épico 3 — Controle de Estoque

### US-006 — Entrada de estoque

Como usuário autenticado, quero registrar entrada de estoque para aumentar a quantidade disponível de um produto.

### Contexto de Uso

A entrada deve ocorrer apenas para produto existente e ativo.

### US-007 — Saída de estoque

Como usuário autenticado, quero registrar saída de estoque para reduzir a quantidade disponível de um produto.

### Contexto de Uso

A saída deve respeitar o estoque disponível do produto.

### US-008 — Histórico de movimentações

Como usuário autenticado, quero consultar as movimentações para acompanhar o histórico de estoque.

### Contexto de Uso

O histórico permite visualizar entradas e saídas registradas.
