Análise FMEA

Introdução

A análise FMEA (Failure Mode and Effects Analysis) foi aplicada ao Sistema de Gestão de Consultas com o objetivo de identificar possíveis falhas nas funcionalidades mais importantes, avaliar seus impactos e definir ações preventivas por meio de testes.

Escala Utilizada
Severidade (S): impacto da falha para o usuário ou para o negócio.
Ocorrência (O): probabilidade da falha ocorrer.
Detecção (D): dificuldade de detectar a falha antes que afete o usuário.
RPN: Número de Prioridade de Risco (S × O × D).

## Tabela FMEA

| ID | Função | Modo de Falha | Efeito | Causa | S | O | D | RPN | Ação Recomendada |
|----|---------|---------------|---------|---------|---|---|---|-----|------------------|
| FM01 | Realizar login | Usuário válido não consegue acessar | Acesso bloqueado | Erro na validação de credenciais | 8 | 3 | 4 | 96 | Testar autenticação válida |
| FM02 | Validar autenticação | Usuário bloqueado acessa o sistema | Falha de segurança | Regra de acesso incorreta | 10 | 2 | 6 | 120 | Testar credenciais inválidas |
| FM03 | Encerrar sessão | Sessão permanece ativa após logout | Exposição de dados | Token não invalidado | 8 | 4 | 5 | 160 | Testar logout |
| FM04 | Cadastrar paciente | Dados não são salvos | Perda de cadastro | Falha de persistência | 9 | 3 | 4 | 108 | Testar cadastro completo |
| FM05 | Validar CPF único | Cadastro duplicado permitido | Inconsistência de dados | Falta de validação | 7 | 5 | 4 | 140 | Testar CPF duplicado |
| FM06 | Agendar consulta | Horário já ocupado é reservado | Conflito de agenda | Falha na verificação | 10 | 4 | 6 | 240 | Testar conflito de horário |
| FM07 | Registrar consulta | Consulta não aparece na agenda | Atendimento perdido | Erro de gravação | 9 | 4 | 5 | 180 | Testar criação de consulta |
| FM08 | Validar data | Data passada aceita | Consulta inválida | Regra ausente | 7 | 4 | 4 | 112 | Testar datas inválidas |
| FM09 | Reagendar consulta | Horário anterior permanece ativo | Duplicidade | Atualização incompleta | 8 | 4 | 5 | 160 | Testar reagendamento |
| FM10 | Consultar histórico | Histórico não é exibido | Falta de informações clínicas | Erro de consulta | 9 | 4 | 5 | 180 | Testar prontuário |
| FM11 | Associar prontuário | Dados de outro paciente exibidos | Violação de privacidade | Associação incorreta | 10 | 3 | 7 | 210 | Testar vínculo paciente-prontuário |
| FM12 | Registrar observações | Texto salvo parcialmente | Informação incompleta | Limite incorreto de caracteres | 8 | 4 | 5 | 160 | Testar texto longo |
| FM13 | Enviar lembretes | Lembrete não enviado | Ausência do paciente | Falha de envio | 9 | 5 | 5 | 225 | Testar notificações |
| FM14 | Exibir horário | Horário incorreto enviado | Comparecimento errado | Conversão inadequada | 8 | 4 | 5 | 160 | Testar fuso horário |
| FM15 | Buscar paciente | Busca não retorna resultado | Retrabalho | Filtro incorreto | 6 | 5 | 4 | 120 | Testar pesquisa |
| FM16 | Controlar permissões | Usuário acessa área restrita | Exposição de dados | Erro de autorização | 10 | 3 | 7 | 210 | Testar perfis de acesso |
| FM17 | Restaurar backup | Backup não recupera informações | Perda de dados | Arquivo inválido | 10 | 2 | 8 | 160 | Testar restauração |
| FM18 | Atualizar tratamento | Status incorreto exibido | Acompanhamento prejudicado | Regra de atualização falha | 7 | 5 | 5 | 175 | Testar alteração de status |

## Riscos Críticos (RPN ≥ 200)

| ID | Falha | RPN |
|----|--------|-----|
| FM06 | Horário ocupado reservado | 240 |
| FM13 | Lembrete não enviado | 225 |
| FM11 | Dados de paciente incorreto exibidos | 210 |
| FM16 | Acesso indevido a áreas restritas | 210 |

## Riscos Moderados (120 ≤ RPN < 200)

| ID | Falha | RPN |
|----|--------|-----|
| FM02 | Usuário bloqueado acessa o sistema | 120 |
| FM03 | Logout não encerra sessão | 160 |
| FM05 | Cadastro duplicado | 140 |
| FM07 | Consulta não aparece na agenda | 180 |
| FM09 | Reagendamento incorreto | 160 |
| FM10 | Histórico não exibido | 180 |
| FM12 | Texto salvo parcialmente | 160 |
| FM14 | Horário incorreto enviado | 160 |
| FM15 | Busca sem resultados | 120 |
| FM17 | Falha na restauração | 160 |
| FM18 | Status incorreto | 175 |

## Riscos Baixos (RPN < 120)

| ID | Falha | RPN |
|----|--------|-----|
| FM01 | Falha no login válido | 96 |
| FM04 | Cadastro não salvo | 108 |
| FM08 | Data passada aceita | 112 |