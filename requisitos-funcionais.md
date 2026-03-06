# RF1 Visualizar Camisas

Classificação: Funcional

Descrição:
O sistema deve permitir que o cliente visualize a lista de camisas disponíveis para venda.

Referências:
RdN1, HdU1

* Dado que o cliente acessa a página de produtos

* Quando o sistema carregar os produtos

* Então o sistema deve mostrar todas as camisas disponíveis

# RF2 Selecionar Tamanho da Camisa

Classificação: Funcional

Descrição:
O sistema deve permitir que o cliente selecione o tamanho da camisa antes de realizar a compra.

Referências:
RdN2, HdU2

* Dado que o cliente escolheu uma camisa
* Quando selecionar o tamanho
* Então o sistema deve registrar o tamanho escolhido

# RF3 Realizar Pedido

Classificação: Funcional

Descrição:
O sistema deve permitir que o cliente realize um pedido de compra.

Referências:
RdN4, HdU3

* Dado que o cliente selecionou uma camisa e informou seus dados

* Quando confirmar a compra

* Então o sistema deve registrar o pedido

# RF4 Cadastrar Camisa

Classificação: Funcional

Descrição:
O sistema deve permitir que o administrador cadastre novas camisas no sistema.

Referências:
RdN3, HdU4

* Dado que o administrador está no painel de cadastro
* Quando inserir os dados da camisa
* Então o sistema deve salvar a nova camisa no catálogo

# RF5 Visualizar Pedidos

Classificação: Funcional

Descrição:
O sistema deve permitir que o administrador visualize os pedidos realizados pelos clientes.

Referências:
RdN5, HdU5

* Dado que o administrador acessa o painel de pedidos
* Quando o sistema carregar os dados
* Então o sistema deve mostrar todos os pedidos registrados