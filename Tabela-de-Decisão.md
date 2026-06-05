# Tabela de Decisão

## Regra 01 – Acesso ao Sistema

| Usuário Cadastrado | Senha Correta | Resultado |
|-------------------|---------------|------------|
| Sim | Sim | Acesso liberado |
| Sim | Não | Acesso recusado |
| Não | Sim | Acesso recusado |
| Não | Não | Acesso recusado |

### Cenários Derivados

| ID | Classificação | Módulo | Cenário | Resultado Esperado |
|----|--------------|---------|----------|-------------------|
| TD01 | Sucesso | Autenticação | Usuário existente + senha correta | Redirecionar para painel principal |
| TD02 | Falha | Autenticação | Usuário existente + senha incorreta | Exibir mensagem de erro |
| TD03 | Falha | Autenticação | Usuário inexistente + senha correta | Negar acesso |
| TD04 | Falha | Autenticação | Usuário inexistente + senha incorreta | Negar acesso |

---

## Regra 02 – Reserva de Consulta

| Horário Disponível | Data Válida | Resultado |
|-------------------|-------------|------------|
| Sim | Sim | Reserva confirmada |
| Não | Sim | Reserva recusada |
| Sim | Não | Reserva recusada |
| Não | Não | Reserva recusada |

### Cenários Derivados

| ID | Classificação | Módulo | Cenário | Resultado Esperado |
|----|--------------|---------|----------|-------------------|
| TD05 | Sucesso | Agenda Médica | Horário disponível + data válida | Consulta registrada |
| TD06 | Falha | Agenda Médica | Horário indisponível + data válida | Impedir agendamento |
| TD07 | Falha | Agenda Médica | Horário disponível + data inválida | Exibir alerta |
| TD08 | Falha | Agenda Médica | Horário indisponível + data inválida | Bloquear operação |

---

## Regra 03 – Envio de Alertas

| Consulta Confirmada | Contato Válido | Resultado |
|--------------------|----------------|------------|
| Sim | Sim | Alerta enviado |
| Não | Sim | Não enviar |
| Sim | Não | Solicitar correção |
| Não | Não | Não enviar |

### Cenários Derivados

| ID | Classificação | Módulo | Cenário | Resultado Esperado |
|----|--------------|---------|----------|-------------------|
| TD09 | Sucesso | Alertas e Lembretes | Consulta confirmada + contato válido | Enviar lembrete |
| TD10 | Falha | Alertas e Lembretes | Consulta inexistente | Não realizar envio |
| TD11 | Falha | Alertas e Lembretes | Contato inválido | Solicitar atualização dos dados |
| TD12 | Falha | Alertas e Lembretes | Consulta inexistente + contato inválido | Cancelar envio |

---

## Resumo da Modelagem

| Técnica Aplicada | Quantidade de Casos |
|------------------|---------------------|
| Particionamento de Equivalência | 10 |
| Análise de Valor Limite | 8 |
| Tabela de Decisão | 12 |
| Total Geral | 30 |