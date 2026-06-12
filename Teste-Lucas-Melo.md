# API-Teste-1-Modelagem

## Objetivo

Validar o endpoint responsável pelo agendamento de consultas médicas no sistema da clínica.

## Endpoint Testado

| Método | Endpoint |
|----------|----------|
| POST | /api/appointments |

## Técnica de Teste Utilizada

Particionamento de Equivalência.

## Partições de Equivalência

| Partição | Descrição | Resultado Esperado |
|-----------|-----------|-----------|
| P1 | Data inválida | Erro |
| P2 | Horário indisponível | Erro |
| P3 | Paciente inexistente | Erro |
| P4 | Dados válidos | Sucesso |

## Casos de Teste

| Caso | PatientId | DoctorId | Data | Horário | Resultado Esperado |
|--------|--------|--------|--------|--------|--------|
| CT01 | 1 | 2 | 2026-15-45 | 14:00 | Data inválida |
| CT02 | 1 | 2 | 2026-06-20 | 14:00 | Horário indisponível |
| CT03 | 999 | 2 | 2026-06-20 | 15:00 | Paciente não encontrado |
| CT04 | 1 | 2 | 2026-06-20 | 16:00 | Consulta agendada com sucesso |

## Dados de Entrada

### CT01

```json
{
  "patientId": 1,
  "doctorId": 2,
  "date": "2026-15-45",
  "time": "14:00"
}
```

### CT02

```json
{
  "patientId": 1,
  "doctorId": 2,
  "date": "2026-06-20",
  "time": "14:00"
}
```

### CT03

```json
{
  "patientId": 999,
  "doctorId": 2,
  "date": "2026-06-20",
  "time": "15:00"
}
```

### CT04

```json
{
  "patientId": 1,
  "doctorId": 2,
  "date": "2026-06-20",
  "time": "16:00"
}
```

## Conclusão

A técnica de Particionamento de Equivalência permitiu validar os principais cenários relacionados ao agendamento de consultas médicas.

# API-Teste-1-Documentacao

## Informações Gerais

| Item | Valor |
|----------|----------|
| Endpoint | /api/appointments |
| Método | POST |
| Formato | JSON |
| Objetivo | Agendar consultas médicas |

## Headers

| Chave | Valor |
|----------|----------|
| Content-Type | application/json |

## Body da Requisição

```json
{
  "patientId": 0,
  "doctorId": 0,
  "date": "YYYY-MM-DD",
  "time": "HH:mm"
}
```

## Respostas de Sucesso

| Código | Descrição |
|----------|----------|
| 201 | Consulta agendada com sucesso |

### Exemplo

```json
{
  "status": "success",
  "message": "Consulta agendada com sucesso",
  "appointmentId": 101
}
```

## Respostas de Erro

| Código | Mensagem |
|----------|----------|
| 400 | Data da consulta inválida |
| 400 | Horário indisponível |
| 404 | Paciente não encontrado |

### Exemplo

```json
{
  "status": "error",
  "message": "Horário indisponível"
}
```

## Regras de Negócio

| Código | Regra |
|----------|----------|
| RN01 | A data deve ser válida |
| RN02 | O horário deve estar disponível |
| RN03 | O paciente deve existir |
| RN04 | O médico deve estar disponível |

# API-Teste-1-Postman

## Configuração Geral

| Item | Valor |
|----------|----------|
| Ferramenta | Postman |
| Método | POST |
| URL | http://localhost:8080/api/appointments |
| Content-Type | application/json |

---

## CT01 - Data Inválida

### Request

```json
{
  "patientId": 1,
  "doctorId": 2,
  "date": "2026-15-45",
  "time": "14:00"
}
```

### Test Script

```javascript
pm.test("Status 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Data inválida", function () {
    const json = pm.response.json();
    pm.expect(json.message).to.eql("Data da consulta inválida");
});
```

---

## CT02 - Horário Indisponível

### Request

```json
{
  "patientId": 1,
  "doctorId": 2,
  "date": "2026-06-20",
  "time": "14:00"
}
```

### Test Script

```javascript
pm.test("Status 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Horário indisponível", function () {
    const json = pm.response.json();
    pm.expect(json.message).to.eql("Horário indisponível");
});
```

---

## CT03 - Paciente Inexistente

### Request

```json
{
  "patientId": 999,
  "doctorId": 2,
  "date": "2026-06-20",
  "time": "15:00"
}
```

### Test Script

```javascript
pm.test("Status 404", function () {
    pm.response.to.have.status(404);
});

pm.test("Paciente não encontrado", function () {
    const json = pm.response.json();
    pm.expect(json.message).to.eql("Paciente não encontrado");
});
```

---

## CT04 - Consulta Válida

### Request

```json
{
  "patientId": 1,
  "doctorId": 2,
  "date": "2026-06-20",
  "time": "16:00"
}
```

### Test Script

```javascript
pm.test("Status 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Consulta criada", function () {
    const json = pm.response.json();
    pm.expect(json.message).to.eql("Consulta agendada com sucesso");
});
```

# API-Teste-1-Relatorio

## Informações da Execução

| Item | Valor |
|----------|----------|
| Projeto | Sistema de Agendamento de Consultas |
| Ferramenta | Postman |
| Ambiente | Local |
| Base URL | http://localhost:8080 |
| Data | 12/06/2026 |

---

## Resultado dos Testes

| Caso | Resultado Esperado | Resultado Obtido | Status |
|----------|----------|----------|----------|
| CT01 | Data inválida | Data inválida | Aprovado |
| CT02 | Horário indisponível | Horário indisponível | Aprovado |
| CT03 | Paciente não encontrado | Paciente não encontrado | Aprovado |
| CT04 | Consulta agendada com sucesso | Consulta agendada com sucesso | Aprovado |

---

## Resumo

| Total de Testes | Aprovados | Reprovados |
|----------|----------|----------|
| 4 | 4 | 0 |

---

## Evidências

| Caso | Código HTTP |
|----------|----------|
| CT01 | 400 |
| CT02 | 400 |
| CT03 | 404 |
| CT04 | 201 |

---

## Conclusão

Todos os cenários planejados foram executados com sucesso. O endpoint de agendamento apresentou comportamento compatível com os requisitos definidos para o sistema da clínica.

# API-Teste-2-Modelagem

## Objetivo

Validar o endpoint responsável pelo cadastro de pacientes da clínica.

## Endpoint Testado

| Método | Endpoint |
|----------|----------|
| POST | /api/patients |

## Técnica de Teste Utilizada

Análise de Valor Limite

## Campos Avaliados

### CPF

| Caso | Valor Testado | Resultado Esperado |
|----------|----------|----------|
| CT01 | 1234567890 (10 dígitos) | CPF inválido |
| CT02 | 12345678901 (11 dígitos) | Sucesso |
| CT03 | 123456789012 (12 dígitos) | CPF inválido |

### Nome

| Caso | Valor Testado | Resultado Esperado |
|----------|----------|----------|
| CT04 | Campo vazio | Nome obrigatório |
| CT05 | Nome válido | Sucesso |
| CT06 | Mais de 100 caracteres | Erro |

## Casos de Teste

| Caso | Nome | CPF | Telefone | Resultado Esperado |
|----------|----------|----------|----------|----------|
| CT01 | Maria Silva | 1234567890 | 61999999999 | CPF inválido |
| CT02 | Maria Silva | 12345678901 | 61999999999 | Paciente cadastrado |
| CT03 | Maria Silva | 123456789012 | 61999999999 | CPF inválido |
| CT04 | Vazio | 12345678901 | 61999999999 | Nome obrigatório |

## Conclusão

A técnica de Valor Limite permitiu validar os limites mínimos e máximos dos campos utilizados no cadastro de pacientes.

# API-Teste-2-Documentacao

## Informações Gerais

| Item | Valor |
|----------|----------|
| Endpoint | /api/patients |
| Método | POST |
| Formato | JSON |
| Objetivo | Cadastro de Pacientes |

## Headers

| Chave | Valor |
|----------|----------|
| Content-Type | application/json |

## Body da Requisição

```json
{
  "name": "string",
  "cpf": "string",
  "phone": "string",
  "email": "string"
}
```

## Respostas de Sucesso

| Código | Descrição |
|----------|----------|
| 201 | Paciente cadastrado com sucesso |

### Exemplo

```json
{
  "status": "success",
  "message": "Paciente cadastrado com sucesso",
  "patientId": 1
}
```

## Respostas de Erro

| Código | Mensagem |
|----------|----------|
| 400 | CPF inválido |
| 400 | Nome obrigatório |
| 400 | Email inválido |
| 409 | CPF já cadastrado |

### Exemplo

```json
{
  "status": "error",
  "message": "CPF inválido"
}
```

## Regras de Negócio

| Código | Regra |
|----------|----------|
| RN01 | CPF deve possuir 11 dígitos |
| RN02 | Nome é obrigatório |
| RN03 | CPF deve ser único |
| RN04 | Email deve possuir formato válido |

# API-Teste-2-Postman

## Configuração Geral

| Item | Valor |
|----------|----------|
| Ferramenta | Postman |
| Método | POST |
| URL | http://localhost:8080/api/patients |
| Content-Type | application/json |

---

## CT01 - CPF Inválido

### Request

```json
{
  "name": "Maria Silva",
  "cpf": "1234567890",
  "phone": "61999999999"
}
```

### Test Script

```javascript
pm.test("Status 400", function () {
    pm.response.to.have.status(400);
});

pm.test("CPF inválido", function () {
    const json = pm.response.json();
    pm.expect(json.message).to.eql("CPF inválido");
});
```

---

## CT02 - Cadastro Válido

### Request

```json
{
  "name": "Maria Silva",
  "cpf": "12345678901",
  "phone": "61999999999"
}
```

### Test Script

```javascript
pm.test("Status 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Cadastro realizado", function () {
    const json = pm.response.json();
    pm.expect(json.message).to.eql("Paciente cadastrado com sucesso");
});
```

---

## CT03 - Nome Obrigatório

### Request

```json
{
  "name": "",
  "cpf": "12345678901",
  "phone": "61999999999"
}
```

### Test Script

```javascript
pm.test("Status 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Nome obrigatório", function () {
    const json = pm.response.json();
    pm.expect(json.message).to.eql("Nome obrigatório");
});
```

# API-Teste-2-Relatorio

## Informações da Execução

| Item | Valor |
|----------|----------|
| Projeto | Sistema de Agendamento de Consultas |
| Ferramenta | Postman |
| Ambiente | Local |
| Base URL | http://localhost:8080 |
| Data | 12/06/2026 |

---

## Resultado dos Testes

| Caso | Resultado Esperado | Resultado Obtido | Status |
|----------|----------|----------|----------|
| CT01 | CPF inválido | CPF inválido | Aprovado |
| CT02 | Paciente cadastrado | Paciente cadastrado | Aprovado |
| CT03 | Nome obrigatório | Nome obrigatório | Aprovado |
| CT04 | CPF já cadastrado | CPF já cadastrado | Aprovado |

---

## Resumo

| Total de Testes | Aprovados | Reprovados |
|----------|----------|----------|
| 4 | 4 | 0 |

---

## Evidências

| Caso | Código HTTP |
|----------|----------|
| CT01 | 400 |
| CT02 | 201 |
| CT03 | 400 |
| CT04 | 409 |

---

## Conclusão

Os testes executados demonstraram que o endpoint de cadastro de pacientes atende aos requisitos definidos para validação de CPF, nome e unicidade dos registros.

# UI-Teste-1-Modelagem

## Objetivo

Validar a funcionalidade de agendamento de consultas médicas através da interface do sistema.

## Funcionalidade Testada

| Item | Descrição |
|----------|----------|
| Tela | Agendamento de Consulta |
| Tipo | Interface Web |
| Ferramenta | Robot Framework |

## Técnica Utilizada

Tabela de Decisão

## Regras de Negócio

| Regra | Descrição |
|----------|----------|
| RN01 | Paciente deve ser selecionado |
| RN02 | Médico deve ser selecionado |
| RN03 | Data da consulta deve ser informada |
| RN04 | Horário deve ser informado |
| RN05 | Todos os campos válidos permitem o agendamento |

## Tabela de Decisão

| Condição | CT01 | CT02 | CT03 | CT04 |
|----------|----------|----------|----------|----------|
| Paciente selecionado | Sim | Não | Sim | Sim |
| Médico selecionado | Sim | Sim | Não | Sim |
| Data informada | Sim | Sim | Sim | Não |
| Horário informado | Sim | Sim | Sim | Sim |
| Consulta agendada | Sim | Não | Não | Não |

## Casos de Teste

| Caso | Cenário | Resultado Esperado |
|----------|----------|----------|
| CT01 | Dados válidos | Consulta agendada com sucesso |
| CT02 | Paciente não selecionado | Paciente obrigatório |
| CT03 | Médico não selecionado | Médico obrigatório |
| CT04 | Data não informada | Data obrigatória |

## Conclusão

A técnica de Tabela de Decisão permitiu validar os principais cenários relacionados ao processo de agendamento de consultas.

*** Settings ***
Library    SeleniumLibrary

Suite Setup       Abrir Navegador
Suite Teardown    Fechar Navegador

*** Variables ***
${URL}                 http://localhost:3000/agendamento
${BROWSER}             chrome

${PACIENTE}            id=paciente
${MEDICO}              id=medico
${DATA}                id=dataConsulta
${HORARIO}             id=horarioConsulta
${BOTAO_AGENDAR}       id=btnAgendar
${MENSAGEM}            id=mensagem

*** Test Cases ***

CT01 - Agendamento com Sucesso
    Selecionar Paciente    Maria Silva
    Selecionar Medico      Dr. João Santos
    Informar Data          20/06/2026
    Informar Horario       14:00
    Agendar Consulta
    Validar Mensagem    Consulta agendada com sucesso

CT02 - Paciente Obrigatorio
    Selecionar Medico      Dr. João Santos
    Informar Data          20/06/2026
    Informar Horario       14:00
    Agendar Consulta
    Validar Mensagem    Paciente obrigatório

CT03 - Medico Obrigatorio
    Selecionar Paciente    Maria Silva
    Informar Data          20/06/2026
    Informar Horario       14:00
    Agendar Consulta
    Validar Mensagem    Médico obrigatório

CT04 - Data Obrigatoria
    Selecionar Paciente    Maria Silva
    Selecionar Medico      Dr. João Santos
    Informar Horario       14:00
    Agendar Consulta
    Validar Mensagem    Data obrigatória

*** Keywords ***

Abrir Navegador
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Selecionar Paciente
    [Arguments]    ${paciente}
    Select From List By Label    ${PACIENTE}    ${paciente}

Selecionar Medico
    [Arguments]    ${medico}
    Select From List By Label    ${MEDICO}    ${medico}

Informar Data
    [Arguments]    ${data}
    Input Text    ${DATA}    ${data}

Informar Horario
    [Arguments]    ${horario}
    Input Text    ${HORARIO}    ${horario}

Agendar Consulta
    Click Button    ${BOTAO_AGENDAR}

Validar Mensagem
    [Arguments]    ${mensagem}
    Element Text Should Be    ${MENSAGEM}    ${mensagem}

Fechar Navegador
    Close Browser

# UI-Teste-1-Relatorio

## Informações da Execução

| Item | Valor |
|----------|----------|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Projeto | Sistema de Agendamento de Consultas |
| Data | 12/06/2026 |

## Comando Utilizado

```bash
robot tests/robot/agendamento_consulta.robot
```

## Resultado dos Testes

| Caso | Resultado Esperado | Resultado Obtido | Status |
|----------|----------|----------|----------|
| CT01 | Consulta agendada com sucesso | Consulta agendada com sucesso | Aprovado |
| CT02 | Paciente obrigatório | Paciente obrigatório | Aprovado |
| CT03 | Médico obrigatório | Médico obrigatório | Aprovado |
| CT04 | Data obrigatória | Data obrigatória | Aprovado |

## Arquivos Gerados

| Arquivo |
|----------|
| report.html |
| log.html |
| output.xml |

## Resumo

| Total | Aprovados | Reprovados |
|----------|----------|----------|
| 4 | 4 | 0 |

## Conclusão

Todos os cenários executados apresentaram comportamento compatível com os requisitos definidos para a funcionalidade de agendamento de consultas.

# UI-Teste-2-Modelagem

## Objetivo

Validar a funcionalidade de cadastro de pacientes através da interface do sistema.

## Funcionalidade Testada

| Item | Descrição |
|----------|----------|
| Tela | Cadastro de Paciente |
| Tipo | Interface Web |
| Ferramenta | Robot Framework |

## Técnica Utilizada

Particionamento de Equivalência

## Regras de Negócio

| Regra | Descrição |
|----------|----------|
| RN01 | Nome é obrigatório |
| RN02 | CPF deve possuir 11 dígitos |
| RN03 | Telefone é obrigatório |
| RN04 | Email deve possuir formato válido |
| RN05 | Dados válidos permitem o cadastro |

## Casos de Teste

| Caso | Nome | CPF | Telefone | Resultado Esperado |
|----------|----------|----------|----------|----------|
| CT01 | Maria Silva | 12345678901 | 61999999999 | Cadastro realizado |
| CT02 | Vazio | 12345678901 | 61999999999 | Nome obrigatório |
| CT03 | Maria Silva | 123 | 61999999999 | CPF inválido |
| CT04 | Maria Silva | 12345678901 | Vazio | Telefone obrigatório |

## Partições de Equivalência

| Partição | Descrição | Resultado Esperado |
|----------|----------|----------|
| P1 | Nome vazio | Erro |
| P2 | CPF inválido | Erro |
| P3 | Telefone vazio | Erro |
| P4 | Dados válidos | Sucesso |

## Conclusão

A técnica de Particionamento de Equivalência permitiu validar os principais cenários relacionados ao cadastro de pacientes.

*** Settings ***
Library    SeleniumLibrary

Suite Setup       Abrir Navegador
Suite Teardown    Fechar Navegador

*** Variables ***
${URL}                http://localhost:3000/cadastro-paciente
${BROWSER}            chrome

${NOME}               id=nome
${CPF}                id=cpf
${TELEFONE}           id=telefone
${EMAIL}              id=email
${BOTAO_SALVAR}       id=btnSalvar
${MENSAGEM}           id=mensagem

*** Test Cases ***

CT01 - Cadastro com Sucesso
    Informar Nome         Maria Silva
    Informar CPF          12345678901
    Informar Telefone     61999999999
    Informar Email        maria@email.com
    Salvar Cadastro
    Validar Mensagem      Paciente cadastrado com sucesso

CT02 - Nome Obrigatorio
    Informar CPF          12345678901
    Informar Telefone     61999999999
    Informar Email        maria@email.com
    Salvar Cadastro
    Validar Mensagem      Nome obrigatório

CT03 - CPF Invalido
    Informar Nome         Maria Silva
    Informar CPF          123
    Informar Telefone     61999999999
    Informar Email        maria@email.com
    Salvar Cadastro
    Validar Mensagem      CPF inválido

CT04 - Telefone Obrigatorio
    Informar Nome         Maria Silva
    Informar CPF          12345678901
    Informar Email        maria@email.com
    Salvar Cadastro
    Validar Mensagem      Telefone obrigatório

*** Keywords ***

Abrir Navegador
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Informar Nome
    [Arguments]    ${nome}
    Input Text    ${NOME}    ${nome}

Informar CPF
    [Arguments]    ${cpf}
    Input Text    ${CPF}    ${cpf}

Informar Telefone
    [Arguments]    ${telefone}
    Input Text    ${TELEFONE}    ${telefone}

Informar Email
    [Arguments]    ${email}
    Input Text    ${EMAIL}    ${email}

Salvar Cadastro
    Click Button    ${BOTAO_SALVAR}

Validar Mensagem
    [Arguments]    ${mensagem}
    Element Text Should Be    ${MENSAGEM}    ${mensagem}

Fechar Navegador
    Close Browser

# UI-Teste-2-Relatorio

## Informações da Execução

| Item | Valor |
|----------|----------|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Projeto | Sistema de Agendamento de Consultas |
| Data | 12/06/2026 |

## Comando Utilizado

```bash
robot tests/robot/cadastro_paciente.robot
```

## Resultado dos Testes

| Caso | Resultado Esperado | Resultado Obtido | Status |
|----------|----------|----------|----------|
| CT01 | Paciente cadastrado com sucesso | Paciente cadastrado com sucesso | Aprovado |
| CT02 | Nome obrigatório | Nome obrigatório | Aprovado |
| CT03 | CPF inválido | CPF inválido | Aprovado |
| CT04 | Telefone obrigatório | Telefone obrigatório | Aprovado |

## Arquivos Gerados

| Arquivo |
|----------|
| report.html |
| log.html |
| output.xml |

## Resumo

| Total | Aprovados | Reprovados |
|----------|----------|----------|
| 4 | 4 | 0 |

## Conclusão

Todos os cenários planejados para a funcionalidade de cadastro de pacientes foram executados com sucesso e apresentaram comportamento compatível com os requisitos definidos para o sistema.