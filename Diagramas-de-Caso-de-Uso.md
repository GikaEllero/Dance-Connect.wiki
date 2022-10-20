## CUS01


## CUS02

Identificação | CUS02
-- | --
Nome | Analise de Agendamento
Sumario | Processo onde o professor analisa o agendamento da aula
Pré-condição | Ter algum agendamento solicitado por um aluno
Pós-condição | Pagamento da aula pelo aluno
Atores | Sistema, Aluno, Professor

### CUS02 - Fluxo Normal
Sistema | Professor
-- | --
---- | 1.O professor solicita a lista de aulas pendentes analise
2.O sistema apresenta todas as aulas pendentes | ----
---- | 3.O professor concorda com o horário solicitado
4.O sistema notifica o aluno de que a aula foi confirmada | ----
---- | 5.O sistema redireciona o aluno para a tela de pagamento da aula

### CUS02 - Fluxo Alternativo
Aluno | Sistema | Professor
-- | -- | --
---- | ---- | 3.1. O professor não concorda com o horário solicitado
---- | ---- | 3.2.O professor sugere um novo horário para o aluno
---- | 3.3.O sistema notifica o aluno que o professor sugeriu um novo horário | ----
3.4.O aluno concorda com o horário solicitado para o professor | ---- | ---- 
---- | 3.5.O sistema redireciona o aluno para a tela de pagamento da aula | ----

### CUS02 - Fluxo de Exceção
Aluno | Sistema
-- | --
3.4.1.O aluno não concorda com o horário solicitado para o professor | ----
3.4.2.O aluno sugere um outro horário | ----
---- | 3.4.3.Retorna ao início do fluxo normal


Giovana Ellero

***
## CUS03

## CUS04

## CUS05

Anna Beatriz