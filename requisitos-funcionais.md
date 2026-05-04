# RF1 Visualizar Médicos

Classificação: Funcional

Descrição:
O sistema deve permitir que o paciente visualize a lista de médicos disponíveis para agendamento.

Referências:
RdN1, HdU1

* Dado que o paciente acessa a página de médicos

* Quando o sistema carregar os dados

* Então o sistema deve mostrar todos os médicos disponíveis

# RF2 Selecionar Data e Horário

Classificação: Funcional

Descrição:
O sistema deve permitir que o paciente selecione a data e o horário da consulta antes de realizar o agendamento.

Referências:
RdN2, HdU2

* Dado que o paciente escolheu um médico
* Quando selecionar a data e o horário
* Então o sistema deve registrar a escolha

# RF3 Realizar Agendamento

Classificação: Funcional

Descrição:
O sistema deve permitir que o paciente realize o agendamento de uma consulta.

Referências:
RdN4, HdU3

* Dado que o paciente selecionou um médico e informou seus dados

* Quando confirmar o agendamento

* Então o sistema deve registrar a consulta

# RF4 Cadastrar Médico

Classificação: Funcional

Descrição:
O sistema deve permitir que o administrador cadastre novos médicos no sistema.

Referências:
RdN3, HdU4

* Dado que o administrador está no painel de cadastro
* Quando inserir os dados do médico
* Então o sistema deve salvar o novo médico no sistema

# RF5 Visualizar Agendamentos

Classificação: Funcional

Descrição:
O sistema deve permitir que o administrador visualize os agendamentos realizados pelos pacientes.

Referências:
RdN5, HdU5

* Dado que o administrador acessa o painel de agendamentos
* Quando o sistema carregar os dados
* Então o sistema deve mostrar todos os agendamentos registrados