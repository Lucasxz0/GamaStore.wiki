# Guia de Estruturação dos Cenários de Teste

## Finalidade

Estabelecer um padrão para documentação dos cenários de teste do sistema de gerenciamento de consultas, facilitando a validação dos requisitos e a rastreabilidade dos resultados obtidos.

## Modelo de Registro

| Item | Descrição |
|--------|-----------|
| Identificador | Código exclusivo do cenário (ex.: CT001, CT002) |
| Método de Teste | Técnica aplicada durante a modelagem |
| Natureza | Validação Positiva ou Validação Negativa |
| Área Avaliada | Funcionalidade analisada |
| Propósito | Objetivo da verificação |
| Condições Iniciais | Requisitos necessários antes da execução |
| Informações Utilizadas | Dados fornecidos durante o teste |
| Fluxo de Execução | Sequência de ações realizadas |
| Comportamento Esperado | Resultado que deve ser apresentado |
| Situação Atual | Não Iniciado, Aprovado ou Reprovado |

---

# Exemplo de Aplicação

## CT001 – Reserva de Horário para Atendimento

| Item | Descrição |
|--------|-----------|
| Identificador | CT001 |
| Método de Teste | Particionamento de Equivalência |
| Natureza | Validação Positiva |
| Área Avaliada | Agenda de Consultas |
| Propósito | Confirmar a criação de um agendamento em horário disponível |
| Condições Iniciais | Paciente e profissional cadastrados no sistema |
| Informações Utilizadas | Data válida, horário livre e especialidade selecionada |
| Fluxo de Execução | 1. Abrir módulo de agendamento <br> 2. Selecionar paciente <br> 3. Escolher profissional <br> 4. Definir data e horário <br> 5. Confirmar operação |
| Comportamento Esperado | Agendamento registrado e exibido na agenda do profissional |
| Situação Atual | Não Iniciado |

---

# Diretrizes Gerais

| Código | Diretriz |
|---------|----------|
| DG01 | Cada cenário deve possuir um identificador exclusivo |
| DG02 | O propósito do teste deve ser objetivo e verificável |
| DG03 | Os resultados esperados devem permitir validação clara |
| DG04 | Os cenários devem estar relacionados aos requisitos do sistema |
| DG05 | A técnica de modelagem utilizada deve ser informada |
| DG06 | O status deve ser atualizado após cada execução |
| DG07 | Em caso de falha, registrar evidências da ocorrência |
| DG08 | Sempre documentar os dados utilizados durante a execução |