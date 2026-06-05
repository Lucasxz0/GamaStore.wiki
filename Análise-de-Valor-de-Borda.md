| ID   | Tipo    | Funcionalidade      | Campo | Valor Testado | Resultado Esperado |
|-------|---------|--------------------|--------|---------------|-------------------|
| VB01 | Falha   | Login              | Senha | 5 caracteres  | Rejeitada |
| VB02 | Aceite  | Login              | Senha | 6 caracteres  | Aceita |
| VB03 | Aceite  | Cadastro de Paciente | Nome | 60 caracteres | Aceito |
| VB04 | Falha   | Cadastro de Paciente | Nome | 61 caracteres | Rejeitado |
| VB05 | Falha   | Cadastro de Paciente | CPF | 10 dígitos | Rejeitado |
| VB06 | Aceite  | Cadastro de Paciente | CPF | 11 dígitos | Aceito |
| VB07 | Falha   | Agendamento de Consulta | Horário | 08:29 | Bloqueado |
| VB08 | Aceite  | Agendamento de Consulta | Horário | 08:30 | Permitido |
| VB09 | Aceite  | Agendamento de Consulta | Horário | 17:30 | Permitido |
| VB10 | Falha   | Agendamento de Consulta | Horário | 17:31 | Bloqueado |
| VB11 | Aceite  | Observação Clínica | Texto | 400 caracteres | Salvo |
| VB12 | Falha   | Observação Clínica | Texto | 401 caracteres | Rejeitado |