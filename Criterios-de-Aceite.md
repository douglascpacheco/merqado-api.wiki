# Critérios de Aceite

## Autenticação

- O sistema deve permitir o cadastro de usuário com dados válidos
- O sistema deve impedir cadastro de usuário com e-mail duplicado
- O sistema deve armazenar a senha de forma criptografada
- O sistema não deve retornar a senha na resposta de cadastro
- O sistema deve permitir login com credenciais válidas
- O sistema deve impedir login com credenciais inválidas
- O sistema deve bloquear acesso a rotas protegidas sem token
- O sistema deve bloquear acesso a rotas protegidas com token inválido

## Produtos

- O sistema deve permitir cadastro de produto com dados válidos
- O sistema deve impedir cadastro de produto sem nome
- O sistema deve impedir cadastro de produto com preço inválido
- O sistema deve impedir cadastro de produto com quantidade negativa
- O sistema deve impedir cadastro de produto com estoque mínimo negativo
- O sistema deve impedir cadastro de produto com status inválido
- O sistema deve impedir cadastro de produto ativo duplicado
- O sistema deve permitir listar produtos ativos
- O sistema deve permitir consultar produto por ID
- O sistema deve retornar erro ao consultar produto inexistente
- O sistema deve permitir atualizar produto existente
- O sistema deve retornar erro ao atualizar produto inexistente

## Movimentações

- O sistema deve permitir entrada de estoque para produto ativo
- O sistema deve permitir saída de estoque para produto ativo
- O sistema deve impedir movimentação sem produto
- O sistema deve impedir movimentação com tipo inválido
- O sistema deve impedir movimentação com quantidade inválida
- O sistema deve impedir movimentação de produto inexistente
- O sistema deve impedir movimentação de produto inativo
- O sistema deve impedir saída maior que o estoque disponível
- O sistema deve registrar histórico de movimentações
- O sistema deve permitir listar histórico de movimentações
