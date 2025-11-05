# "Rango Fácil"

Este projeto se refere à interface principal do "Rango Fácil" (nome temporário).

## MVP (*Minimum Viable Product* - Mínimo Produto Viável)

### Tipos de usuário da plataforma

#### Cliente

O usuário principal da plataforma. Todo mundo que acessa a plataforma é automaticamente um cliente.

Funcionalidades:
- [Cadastro](Cadastro) / Login
- Listar produtos
- Buscar produto
- Comprar produto
- Fazer Pedido
- Acessar carteira virtual
- Solicitar acesso como vendedor

#### "Rangueiro" (*extends Cliente*)
- Login
- Dashboard
  - Saúde financeira
- Ver solicitações de vendedor
- Aprovar / rejeitar solicitação
- Listar / Adicionar / remover "rangueiros"

#### Vendedor (*extends Cliente*)
- Dashboard
- Listar / Adicionar / Remover / Atualizar produtos
- Histórico de produtos / vendas (pedidos)
- Disponível / não disponível
  - Quantidade disponível / está disponível ou não


### Integração com APIs
- API de carteira virtual (ver saldo)
- API de geolocalização