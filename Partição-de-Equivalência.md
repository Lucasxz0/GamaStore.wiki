# Particionamento de Equivalência

| ID | Classificação | Módulo | Cenário Testado | Partição | Comportamento Esperado |
|----|--------------|---------|-----------------|----------|------------------------|
| PE01 | Aceite | Autenticação | Credenciais válidas | Válida | Usuário acessa o sistema |
| PE02 | Falha | Autenticação | E-mail não cadastrado | Inválida | Mensagem de acesso negado |
| PE03 | Aceite | Cadastro de Paciente | CPF não registrado | Válida | Registro concluído |
| PE04 | Falha | Cadastro de Paciente | CPF já existente | Inválida | Cadastro bloqueado |
| PE05 | Aceite | Agendamento de Consulta | Data e horário disponíveis | Válida | Agendamento confirmado |
| PE06 | Falha | Agendamento de Consulta | Horário indisponível | Inválida | Sistema impede a operação |
| PE07 | Aceite | Pesquisa de Pacientes | CPF existente | Válida | Dados localizados |
| PE08 | Falha | Pesquisa de Pacientes | CPF inexistente | Inválida | Nenhum registro encontrado |
| PE09 | Aceite | Lembretes Automáticos | Consulta agendada para data futura | Válida | Notificação programada |
| PE10 | Falha | Lembretes Automáticos | Consulta sem horário definido | Inválida | Aviso de inconsistência |
| PE11 | Aceite | Histórico Clínico | Paciente ativo | Válida | Informações exibidas corretamente |
| PE12 | Falha | Histórico Clínico | Identificador inválido | Inválida | Sistema informa erro de consulta |