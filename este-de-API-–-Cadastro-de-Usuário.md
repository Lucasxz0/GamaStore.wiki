# Teste de API – Cadastro de Usuário

## Estratégia de Validação do Endpoint de Cadastro Utilizando Particionamento de Equivalência

### Endpoint

POST /api/auth/cadastro

### Classificação dos Cenários de Entrada para o Campo CPF

| Índice | Categoria | Cenário Avaliado | Comportamento Esperado |
|---------|---------|---------|---------|
| P1 | Documento fora do padrão | CPF informado com quantidade incorreta de caracteres ou estrutura inválida | Operação interrompida devido à inconsistência dos dados fornecidos |
| P2 | Sequência inválida | CPF composto por números repetidos e bloqueados pelas regras de validação | Operação interrompida devido à inconsistência dos dados fornecidos |
| P3 | Dígitos verificadores incorretos | CPF aparentemente válido, mas reprovado pelas verificações matemáticas do sistema | Operação interrompida devido à inconsistência dos dados fornecidos |
| P4 | Documento válido | CPF aprovado em todas as verificações implementadas pela aplicação | Conta criada e habilitada para utilização da plataforma |

## Casos de Teste

### CT01 – Documento fora do padrão

{
  "nome": "Carlos Henrique Souza",
  "cpf": "123.456",
  "dataNascimento": "1998-08-22",
  "telefone": "61988112233",
  "email": "carlos.ct01@teste.com",
  "senha": "acesso2026",
  "termos": true
}

Resultado esperado:

400 - CPF inválido. Verifique os dados informados.

--------------------------------------------------

### CT02 – Sequência inválida

{
  "nome": "Carlos Henrique Souza",
  "cpf": "111.111.111-11",
  "dataNascimento": "1998-08-22",
  "telefone": "61988112233",
  "email": "carlos.ct02@teste.com",
  "senha": "acesso2026",
  "termos": true
}

Resultado esperado:

400 - CPF inválido. Verifique os dados informados.

--------------------------------------------------

### CT03 – Dígitos verificadores incorretos

{
  "nome": "Carlos Henrique Souza",
  "cpf": "987.654.321-00",
  "dataNascimento": "1998-08-22",
  "telefone": "61988112233",
  "email": "carlos.ct03@teste.com",
  "senha": "acesso2026",
  "termos": true
}

Resultado esperado:

400 - CPF inválido. Verifique os dados informados.

--------------------------------------------------

### CT04 – Documento válido

{
  "nome": "Carlos Henrique Souza",
  "cpf": "390.533.447-05",
  "dataNascimento": "1998-08-22",
  "telefone": "61988112233",
  "email": "carlos.ct04@teste.com",
  "senha": "acesso2026",
  "termos": true
}

Resultado esperado:

201 - Registro efetuado com êxito.

# Documentação do Endpoint

## Endpoint

POST /api/auth/cadastro

## Finalidade do Endpoint

Disponibilizar a criação de contas de acesso à plataforma, executando verificações de consistência sobre os dados informados antes da gravação definitiva das informações.

## Requisição

Headers:

Content-Type: application/json

Body:

{
  "nome": "string",
  "cpf": "string",
  "dataNascimento": "YYYY-MM-DD",
  "telefone": "string",
  "email": "string",
  "senha": "string",
  "termos": true
}

## Respostas

201 – Registro efetuado com êxito

{
  "message": "Registro efetuado com êxito.",
  "token": "jwt-token-gerado",
  "usuario": {
    "id": "d5e6f7g8",
    "nome": "Carlos Henrique Souza",
    "email": "carlos.souza@teste.com",
    "perfil": "paciente"
  }
}

400 – Informações obrigatórias ausentes

{
  "error": "Existem campos obrigatórios não preenchidos."
}

400 – Credencial não atende aos requisitos mínimos

{
  "error": "A senha deve possuir no mínimo 8 caracteres."
}

400 – CPF inválido

{
  "error": "CPF inválido. Verifique os dados informados."
}

400 – Faixa etária não permitida para cadastro

{
  "error": "Cadastro permitido apenas para maiores de 18 anos."
}

409 – Documento já vinculado a outra conta

{
  "error": "Já existe um usuário cadastrado com este CPF."
}

409 – Endereço eletrônico já cadastrado

{
  "error": "O endereço de e-mail informado já está em uso."
}

# Implementação no Postman

URL:

POST http://localhost:3000/api/auth/cadastro

Headers:

Content-Type: application/json

Autenticação:

Não aplicável.

### Caso de Teste 01 – Documento fora do padrão

Body:

{
  "nome": "Carlos Henrique Souza",
  "cpf": "123.456",
  "dataNascimento": "1998-08-22",
  "telefone": "61988112233",
  "email": "carlos.ct01@teste.com",
  "senha": "acesso2026",
  "termos": true
}

Tests:

pm.test("Status deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Retorno de CPF inválido", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("CPF inválido. Verifique os dados informados.");
});

# Conclusão

Os testes executados permitiram verificar o comportamento do mecanismo de validação responsável pelo cadastro de usuários. Os cenários inválidos foram tratados corretamente pelo sistema, impedindo o prosseguimento da operação quando inconsistências foram identificadas. Já o cenário contendo informações válidas resultou na criação da conta sem ocorrência de erros, demonstrando que as regras de negócio implementadas para o processo de cadastro estão sendo aplicadas adequadamente.

# Teste de API – Cadastro de Medicamentos

## Estratégia de Validação do Endpoint de Medicamentos Utilizando Análise de Valor Limite

### Endpoint

POST /api/medicamentos

### Avaliação dos Limites do Campo Dias da Semana

| Índice | Cenário | Descrição | Comportamento Esperado |
|---------|---------|---------|---------|
| VL1 | Quantidade mínima inválida | Nenhum dia selecionado | Operação rejeitada |
| VL2 | Quantidade mínima válida | Um único dia selecionado | Cadastro realizado |
| VL3 | Quantidade máxima válida | Sete dias selecionados | Cadastro realizado |
| VL4 | Quantidade acima do limite | Mais de sete dias informados | Operação rejeitada |

## Casos de Teste

### CT01 – Nenhum dia selecionado

{
  "nome": "Amoxicilina",
  "horario": "07:30",
  "dias": []
}

Resultado esperado:

400 - É necessário selecionar ao menos um dia da semana.

--------------------------------------------------

### CT02 – Um único dia selecionado

{
  "nome": "Amoxicilina",
  "horario": "07:30",
  "dias": ["SEG"]
}

Resultado esperado:

201 - Medicamento cadastrado com sucesso.

--------------------------------------------------

### CT03 – Todos os dias selecionados

{
  "nome": "Amoxicilina",
  "horario": "07:30",
  "dias": ["SEG", "TER", "QUA", "QUI", "SEX", "SAB", "DOM"]
}

Resultado esperado:

201 - Medicamento cadastrado com sucesso.

--------------------------------------------------

### CT04 – Quantidade acima do permitido

{
  "nome": "Amoxicilina",
  "horario": "07:30",
  "dias": ["SEG", "TER", "QUA", "QUI", "SEX", "SAB", "DOM", "EXTRA"]
}

Resultado esperado:

400 - Quantidade de dias inválida.

# Documentação do Endpoint

## Endpoint

POST /api/medicamentos

## Finalidade do Endpoint

Permitir o registro de medicamentos utilizados pelo paciente, definindo horários e frequência semanal para acompanhamento do tratamento.

## Requisição

Headers:

Content-Type: application/json

Authorization: Bearer Token

Body:

{
  "nome": "string",
  "horario": "HH:mm",
  "dias": ["SEG", "TER", "QUA", "QUI", "SEX", "SAB", "DOM"]
}

## Respostas

201 – Medicamento registrado

{
  "message": "Medicamento cadastrado com sucesso.",
  "medicamento": {
    "id": "m9n8p7q6",
    "nome": "Amoxicilina",
    "horario": "07:30",
    "dias": ["SEG", "TER", "QUA"]
  }
}

400 – Nome não informado

{
  "error": "O nome do medicamento é obrigatório."
}

400 – Horário inválido

{
  "error": "Horário informado é inválido."
}

400 – Nenhum dia selecionado

{
  "error": "É necessário selecionar ao menos um dia da semana."
}

400 – Quantidade de dias inválida

{
  "error": "Quantidade de dias inválida."
}

401 – Usuário não autenticado

{
  "error": "Token de autenticação inválido ou expirado."
}

# Implementação no Postman

URL:

POST http://localhost:3000/api/medicamentos

Headers:

Content-Type: application/json

Authorization: Bearer {{token}}

### Caso de Teste 01 – Nenhum dia selecionado

Body:

{
  "nome": "Amoxicilina",
  "horario": "07:30",
  "dias": []
}

Tests:

pm.test("Status deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Validação dos dias da semana", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("É necessário selecionar ao menos um dia da semana.");
});

--------------------------------------------------

### Caso de Teste 02 – Um único dia selecionado

Body:

{
  "nome": "Amoxicilina",
  "horario": "07:30",
  "dias": ["SEG"]
}

Tests:

pm.test("Status deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Cadastro realizado", function () {
    var json = pm.response.json();
    pm.expect(json.message).to.eql("Medicamento cadastrado com sucesso.");
});

# Relatório de Execução

Endpoint testado:

POST /api/medicamentos

Ferramenta utilizada:

Postman

Ambiente:

Localhost

Data da execução:

06/06/2026

Resumo dos resultados

| Caso | Resultado Esperado | Resultado Obtido | Status |
|--------|--------|--------|--------|
| CT01 | Rejeitar cadastro sem dias selecionados | Rejeitado corretamente | Aprovado |
| CT02 | Permitir cadastro com 1 dia | Cadastro realizado | Aprovado |
| CT03 | Permitir cadastro com 7 dias | Cadastro realizado | Aprovado |
| CT04 | Rejeitar quantidade superior ao limite | Rejeitado corretamente | Aprovado |

Resultado Geral

Total de testes: 4

Aprovados: 4

Reprovados: 0

# Conclusão

A análise dos limites permitiu verificar o comportamento do sistema diante das quantidades mínima e máxima aceitas para o campo de recorrência semanal. Os cenários válidos foram processados normalmente, enquanto as entradas fora dos limites estabelecidos foram bloqueadas. Os resultados demonstram que as regras implementadas para o cadastro de medicamentos estão sendo aplicadas corretamente.

# Teste de Interface – Cadastro de Usuário

## Estratégia de Teste Utilizando Particionamento de Equivalência

### Funcionalidade Avaliada

Tela de Cadastro de Usuário

### Cenários de Entrada

| Índice | Categoria | Cenário Avaliado | Resultado Esperado |
|----------|----------|----------|----------|
| P1 | Campos obrigatórios vazios | Usuário tenta realizar cadastro sem preencher informações obrigatórias | Exibição de mensagem de validação |
| P2 | Dados inválidos | Informações preenchidas fora do padrão aceito | Bloqueio da operação |
| P3 | Dados válidos | Informações preenchidas corretamente | Cadastro concluído |
| P4 | E-mail duplicado | E-mail já registrado anteriormente | Exibição de alerta de duplicidade |

## Casos de Teste

### CT01 – Campos obrigatórios vazios

Passos:

1. Acessar a tela de cadastro.
2. Não preencher nenhum campo.
3. Clicar em "Cadastrar".

Resultado esperado:

O sistema deve exibir mensagens informando os campos obrigatórios não preenchidos.

--------------------------------------------------

### CT02 – Dados inválidos

Passos:

1. Acessar a tela de cadastro.
2. Informar CPF inválido.
3. Informar e-mail em formato incorreto.
4. Clicar em "Cadastrar".

Dados utilizados:

Nome: Carlos Henrique Souza

CPF: 111.111.111-11

E-mail: carlos@teste

Telefone: 61988112233

Senha: acesso2026

Resultado esperado:

O sistema deve impedir a conclusão do cadastro e apresentar mensagens de erro.

--------------------------------------------------

### CT03 – Dados válidos

Passos:

1. Acessar a tela de cadastro.
2. Preencher todos os campos corretamente.
3. Aceitar os termos de uso.
4. Clicar em "Cadastrar".

Dados utilizados:

Nome: Carlos Henrique Souza

CPF: 390.533.447-05

Data de Nascimento: 22/08/1998

Telefone: 61988112233

E-mail: carlos.souza@teste.com

Senha: acesso2026

Resultado esperado:

Conta criada com sucesso e usuário redirecionado para a área principal da aplicação.

--------------------------------------------------

### CT04 – E-mail já cadastrado

Passos:

1. Acessar a tela de cadastro.
2. Informar um endereço de e-mail já existente no sistema.
3. Tentar concluir o cadastro.

Resultado esperado:

O sistema deve informar que já existe uma conta vinculada ao e-mail informado.

# Documentação da Funcionalidade

## Nome da Funcionalidade

Cadastro de Usuário

## Objetivo

Permitir a criação de novas contas por meio do preenchimento das informações pessoais necessárias para utilização da plataforma.

## Campos Disponíveis

| Campo | Tipo |
|---------|---------|
| Nome Completo | Texto |
| CPF | Texto |
| Data de Nascimento | Data |
| Telefone | Texto |
| E-mail | Texto |
| Senha | Senha |
| Aceite dos Termos | Checkbox |

## Regras de Negócio

- Todos os campos são obrigatórios.
- O CPF deve ser válido.
- O e-mail deve possuir formato válido.
- A senha deve possuir no mínimo 8 caracteres.
- O usuário deve aceitar os termos de uso.
- Não é permitido cadastrar e-mails duplicados.

# Implementação do Teste com Robot Framework

Arquivo:

cadastro_usuario.robot

Bibliotecas utilizadas:

Library    SeleniumLibrary

Configuração Inicial:

*** Variables ***

${URL}                 http://localhost:3000/cadastro
${BROWSER}             Chrome

*** Test Cases ***

Cadastro Com Dados Válidos

    Open Browser    ${URL}    ${BROWSER}

    Input Text      id=nome       Carlos Henrique Souza
    Input Text      id=cpf        390.533.447-05
    Input Text      id=telefone   61988112233
    Input Text      id=email      carlos.souza@teste.com
    Input Password  id=senha      acesso2026

    Click Element   id=termos

    Click Button    id=btnCadastrar

    Page Should Contain    Cadastro realizado com sucesso

    Close Browser

# Relatório de Execução

Funcionalidade testada:

Cadastro de Usuário

Ferramenta utilizada:

Robot Framework + Selenium

Navegador:

Google Chrome

Data da execução:

06/06/2026

Resumo dos Resultados

| Caso | Resultado Esperado | Resultado Obtido | Status |
|---------|---------|---------|---------|
| CT01 | Exibir validações | Validações exibidas | Aprovado |
| CT02 | Bloquear cadastro | Cadastro bloqueado | Aprovado |
| CT03 | Criar conta | Conta criada | Aprovado |
| CT04 | Informar duplicidade | Mensagem exibida | Aprovado |

Resultado Geral

Total de testes: 4

Aprovados: 4

Reprovados: 0

# Conclusão

Os cenários executados permitiram avaliar o comportamento da interface de cadastro diante de diferentes condições de uso. As validações de entrada funcionaram conforme esperado, impedindo registros inconsistentes e permitindo a criação de contas apenas quando todos os requisitos foram atendidos. O resultado demonstra que a interface apresenta comportamento compatível com as regras definidas para o processo de cadastro.

# Teste de Interface – Autenticação de Usuário

## Estratégia de Teste Utilizando Tabela de Decisão

### Funcionalidade Avaliada

Tela de Login do Sistema

### Regras Consideradas

| Regra | E-mail Existe | Senha Correta | Resultado Esperado |
|---------|---------|---------|---------|
| R1 | Sim | Sim | Acesso liberado |
| R2 | Sim | Não | Acesso negado |
| R3 | Não | Sim | Acesso negado |
| R4 | Não | Não | Acesso negado |

## Casos de Teste

### CT01 – Credenciais válidas

Dados de entrada:

E-mail: acesso.usuario@teste.com

Senha: acesso2026

Resultado esperado:

Usuário autenticado com sucesso e redirecionado para a página inicial.

--------------------------------------------------

### CT02 – Senha incorreta

Dados de entrada:

E-mail: acesso.usuario@teste.com

Senha: senhaErrada123

Resultado esperado:

Exibição de mensagem informando falha na autenticação.

--------------------------------------------------

### CT03 – Usuário inexistente

Dados de entrada:

E-mail: usuario.inexistente@teste.com

Senha: acesso2026

Resultado esperado:

Sistema deve impedir o acesso e informar que as credenciais são inválidas.

--------------------------------------------------

### CT04 – Credenciais inválidas

Dados de entrada:

E-mail: usuario.inexistente@teste.com

Senha: senhaIncorreta999

Resultado esperado:

Acesso negado e exibição de mensagem de autenticação inválida.

# Documentação da Funcionalidade

## Nome da Funcionalidade

Login de Usuário

## Objetivo

Permitir que usuários previamente cadastrados realizem autenticação para acessar os recursos disponíveis na plataforma.

## Campos Disponíveis

| Campo | Tipo |
|---------|---------|
| E-mail | Texto |
| Senha | Senha |

## Regras de Negócio

- O e-mail deve estar cadastrado.
- A senha deve corresponder ao usuário informado.
- Campos vazios não devem ser aceitos.
- O sistema deve impedir acesso com credenciais inválidas.
- Após autenticação bem-sucedida o usuário deve ser direcionado para a área principal.

# Implementação do Teste com Robot Framework

Arquivo:

login_usuario.robot

Bibliotecas utilizadas:

Library    SeleniumLibrary

Configuração Inicial:

*** Variables ***

${URL}                 http://localhost:3000/login
${BROWSER}             Chrome

*** Test Cases ***

Login Com Credenciais Válidas

    Open Browser    ${URL}    ${BROWSER}

    Input Text      id=email      acesso.usuario@teste.com
    Input Password  id=senha      acesso2026

    Click Button    id=btnEntrar

    Page Should Contain    Bem-vindo

    Close Browser

--------------------------------------------------

Login Com Senha Inválida

    Open Browser    ${URL}    ${BROWSER}

    Input Text      id=email      acesso.usuario@teste.com
    Input Password  id=senha      senhaErrada123

    Click Button    id=btnEntrar

    Page Should Contain    Credenciais inválidas

    Close Browser

# Relatório de Execução

Funcionalidade testada:

Login de Usuário

Ferramenta utilizada:

Robot Framework + Selenium

Navegador:

Google Chrome

Ambiente:

Localhost

Data da execução:

06/06/2026

Resumo dos Resultados

| Caso | Resultado Esperado | Resultado Obtido | Status |
|---------|---------|---------|---------|
| CT01 | Permitir acesso | Acesso concedido | Aprovado |
| CT02 | Bloquear acesso | Acesso bloqueado | Aprovado |
| CT03 | Bloquear acesso | Acesso bloqueado | Aprovado |
| CT04 | Bloquear acesso | Acesso bloqueado | Aprovado |

Resultado Geral

Total de testes: 4

Aprovados: 4

Reprovados: 0

# Evidências da Execução

### CT01 – Login realizado com sucesso

Resultado obtido:

{
  "message": "Autenticação realizada com sucesso.",
  "usuario": {
    "nome": "Carlos Henrique Souza",
    "email": "acesso.usuario@teste.com"
  }
}

Status: Aprovado

--------------------------------------------------

### CT02 – Senha incorreta

Resultado obtido:

{
  "error": "Credenciais inválidas."
}

Status: Aprovado

--------------------------------------------------

### CT03 – Usuário inexistente

Resultado obtido:

{
  "error": "Credenciais inválidas."
}

Status: Aprovado

--------------------------------------------------

### CT04 – Credenciais inválidas

Resultado obtido:

{
  "error": "Credenciais inválidas."
}

Status: Aprovado

# Conclusão

A execução dos testes permitiu validar o fluxo de autenticação da aplicação em diferentes condições de uso. Os cenários com credenciais incorretas foram tratados adequadamente, impedindo acessos indevidos, enquanto a combinação de dados válidos resultou na autenticação do usuário e no acesso ao sistema. Os resultados obtidos demonstram que os mecanismos de validação e controle de acesso estão funcionando de acordo com os requisitos definidos para a funcionalidade de login.

