# Casos de Teste

## CT-001 — Cadastrar usuário com sucesso

### Descrição

Validar o cadastro de usuário com dados válidos.

### Pré-condição

API em execução.

### Passos

1. Enviar requisição POST para /usuarios
2. Informar nome, e-mail e senha válidos
3. Validar o retorno da API

### Resultado Esperado

O sistema deve retornar status 201, mensagem de sucesso e dados do usuário sem a senha.

## CT-002 — Realizar login com sucesso

### Descrição

Validar login com usuário cadastrado.

### Pré-condição

Usuário cadastrado.

### Passos

1. Enviar requisição POST para /auth/login
2. Informar e-mail e senha válidos
3. Validar o retorno da API

### Resultado Esperado

O sistema deve retornar status 200 e token JWT.

## CT-003 — Bloquear login inválido

### Descrição

Validar bloqueio de login com credenciais inválidas.

### Pré-condição

API em execução.

### Passos

1. Enviar requisição POST para /auth/login
2. Informar senha inválida
3. Validar o retorno da API

### Resultado Esperado

O sistema deve retornar status 401 e mensagem de erro.

## CT-004 — Bloquear acesso sem token

### Descrição

Validar bloqueio de rota protegida sem autenticação.

### Pré-condição

API em execução.

### Passos

1. Enviar requisição GET para /produtos sem token
2. Validar o retorno da API

### Resultado Esperado

O sistema deve retornar status 401 e mensagem de token não fornecido.

## CT-005 — Cadastrar produto com sucesso

### Descrição

Validar cadastro de produto com dados válidos.

### Pré-condição

Usuário autenticado.

### Passos

1. Enviar requisição POST para /produtos
2. Informar nome, preço, quantidade, estoque mínimo e status válidos
3. Validar o retorno da API

### Resultado Esperado

O sistema deve retornar status 201 e dados do produto cadastrado.

## CT-006 — Bloquear produto com preço inválido

### Descrição

Validar bloqueio de produto com preço menor ou igual a zero.

### Pré-condição

Usuário autenticado.

### Passos

1. Enviar requisição POST para /produtos
2. Informar preço igual a zero
3. Validar o retorno da API

### Resultado Esperado

O sistema deve retornar status 400 e mensagem de erro.

## CT-007 — Bloquear produto duplicado ativo

### Descrição

Validar bloqueio de cadastro duplicado de produto ativo.

### Pré-condição

Usuário autenticado e produto ativo cadastrado.

### Passos

1. Enviar requisição POST para /produtos
2. Informar nome de produto ativo já cadastrado
3. Validar o retorno da API

### Resultado Esperado

O sistema deve retornar status 400 e mensagem de produto já cadastrado.

## CT-008 — Listar produtos ativos

### Descrição

Validar listagem de produtos ativos.

### Pré-condição

Usuário autenticado.

### Passos

1. Enviar requisição GET para /produtos
2. Validar o retorno da API

### Resultado Esperado

O sistema deve retornar status 200 e lista de produtos ativos.

## CT-009 — Consultar produto por ID

### Descrição

Validar consulta de produto existente por ID.

### Pré-condição

Usuário autenticado e produto cadastrado.

### Passos

1. Enviar requisição GET para /produtos/{id}
2. Informar ID existente
3. Validar o retorno da API

### Resultado Esperado

O sistema deve retornar status 200 e dados do produto.

## CT-010 — Atualizar produto com sucesso

### Descrição

Validar atualização de produto existente.

### Pré-condição

Usuário autenticado e produto cadastrado.

### Passos

1. Enviar requisição PUT para /produtos/{id}
2. Informar dados válidos para atualização
3. Validar o retorno da API

### Resultado Esperado

O sistema deve retornar status 200 e dados atualizados do produto.

## CT-011 — Registrar entrada de estoque

### Descrição

Validar registro de entrada de estoque.

### Pré-condição

Usuário autenticado e produto ativo cadastrado.

### Passos

1. Enviar requisição POST para /movimentacoes
2. Informar produto, tipo ENTRADA e quantidade válida
3. Validar o retorno da API

### Resultado Esperado

O sistema deve retornar status 201 e registrar a entrada no histórico.

## CT-012 — Registrar saída de estoque

### Descrição

Validar registro de saída de estoque.

### Pré-condição

Usuário autenticado e produto ativo com estoque disponível.

### Passos

1. Enviar requisição POST para /movimentacoes
2. Informar produto, tipo SAIDA e quantidade válida
3. Validar o retorno da API

### Resultado Esperado

O sistema deve retornar status 201 e registrar a saída no histórico.

## CT-013 — Bloquear saída maior que estoque

### Descrição

Validar bloqueio de saída maior que o estoque disponível.

### Pré-condição

Usuário autenticado e produto ativo cadastrado.

### Passos

1. Enviar requisição POST para /movimentacoes
2. Informar tipo SAIDA com quantidade maior que o estoque
3. Validar o retorno da API

### Resultado Esperado

O sistema deve retornar status 400 e mensagem de erro.

## CT-014 — Bloquear movimentação de produto inativo

### Descrição

Validar bloqueio de movimentação para produto inativo.

### Pré-condição

Usuário autenticado e produto inativo cadastrado.

### Passos

1. Enviar requisição POST para /movimentacoes
2. Informar produto inativo
3. Validar o retorno da API

### Resultado Esperado

O sistema deve retornar status 400 e mensagem de produto inativo.

## CT-015 — Listar histórico de movimentações

### Descrição

Validar consulta do histórico de movimentações.

### Pré-condição

Usuário autenticado.

### Passos

1. Enviar requisição GET para /movimentacoes
2. Validar o retorno da API

### Resultado Esperado

O sistema deve retornar status 200 e lista de movimentações.
