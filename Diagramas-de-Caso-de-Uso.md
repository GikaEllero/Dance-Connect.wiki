## CUS01

Identificação | CUS01
-- | --
Nome | Agendamento da Aula
Sumario | Processo onde o aluno agenda uma aula
Pré-condição | Não ter outra aula agendada naquele horário
Pós-condição | Professor analisa o agendamento
Atores | Sistema, Aluno

### CUS01 - Fluxo Normal
Aluno | Sistema
-- | --
1.O aluno entra no agendamento de aula | ----
---- | 2.O sistema mostra os estilos de dança disponíveis
3.O aluno seleciona um estilo | ----
---- | 4.O sistema mostra as opções para aula presencial ou web
5.O aluno seleciona a opção desejada | ----
---- | 6.O sistema mostra os professores disponíveis
7.O aluno escolhe um professor | ----
---- | 8.O sistema mostra as datas e horários disponíveis
9.O aluno seleciona uma data e horário | ----

## CUS02

Identificação | CUS02
-- | --
Nome | Analise de Agendamento
Sumario | Processo onde o professor analisa o agendamento da aula
Pré-condição | Ter algum agendamento solicitado por um aluno
Pós-condição | Pagamento da aula pelo aluno
Atores | Sistema, Professor

### CUS02 - Fluxo Normal
Sistema | Professor
-- | --
---- | 1.O professor solicita a lista de aulas pendentes analise
2.O sistema apresenta todas as aulas pendentes | ----
---- | 3.O professor concorda com o horário solicitado
4.O sistema notifica o aluno de que a aula foi confirmada | ----
5.O sistema redireciona o aluno para a tela de pagamento da aula | ----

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
3.4.2.O aluno escolhe um outro horário | ----
---- | 3.4.3.Retorna ao início do fluxo normal


Giovana Ellero

***
## CUS03
Identificação | CUS03
-- | --
Nome | Pagamento da aula
Sumario | Aluno realiza o pagamento das aulas agendadas
Pré-condição | As aulas estarem pré-agendadas e aprovadas pelo professor
Pós-condição | O pagamento precisa ser aprovado.
Atores | Sistema, Aluno

### CUS03 - Fluxo Normal
Sistema | Aluno
-- | --
1.A aula foi disponibilizada para pagamento durante tempo determinado.| ----
----| 2. O Aluno seleciona a forma que gostaria de pagar e realiza o pagamento.
3.O sistema registra o pagamento e confirma o recebimento para o Aluno. | ----

### CUS03 - Fluxo de Exceção
Aluno | Sistema
-- | --
3.4.1.O aluno não realiza o pagamento no tempo determinado. | ----
---- | 3.4.2 O Sistema avisa a falta do pagamento e cancela a aula pré agendada.
---- | 3.4.3.Retorna ao início do fluxo normal do CSU01

## CUS04

Identificação | CUS04
-- | --
Nome | Pagamento da aula
Sumario | Visualizar todas as aulas
Pré-condição | As aulas estarem agendadas.
Pós-condição | As aulas terem sido realizadas.
Atores | Sistema, Aluno, Professor

### CUS04 - Fluxo Normal
Aluno | Sistema | Professor
----| ---- | ----
----| 1.O sistema atualiza as aulas agendadas, e disponibiliza na tela de início a aula mais próxima| ----
2.O Aluno verifica quais as próximas aulas que tem que comparecer| ---- | ----
----| ---- |3.O professor verifica quais serão as próximas aulas
----|4.Assim que a aula foi realizada, o sistema muda essa aula para a tela histórico e disponibiliza a aula agendada mais próxima na tela inicial. | ----

## CUS05
Identificação | CUS05
-- | --
Nome | Confirmação da aula realizada.
Sumario | Confirmação se a aula foi realizada e aproveitada pelo aluno e professor.
Pré-condição | A aula estar agendada/paga e ter sido realizada.
Pós-condição | O Aluno e professor precisam ter preenchido o código corretamente.
Atores | Sistema, Aluno, Professor

### CUS05 - Fluxo Normal
Aluno | Sistema | Professor
----| ---- | ----
----| 1.O Sistema disponibiliza o código de verificação para o professor e aluno 5 minutos antes da aula.| ----
2.O Aluno digita corretamente o código que o sistema disponibilizou para o professor| ---- | ----
----| ---- | 3.O Professor digita corretamente o código que o sistema disponibilizou para o aluno.
----| 4.O Sistema valida os códigos, se corretos, libera o pagamento do professor e disponibiliza a tela de avaliação do professor para o Aluno. | ----
----| ---- |5.O professor recebe o pagamento.
6.O Aluno avalia a aula do professor.| ---- |----

### CUS05 - Fluxo de Exceção
Aluno | Sistema | Professor
----| ---- | ----
4.1.O Aluno digita código de validação incorreto| ---- | ----
----| ---- | 4.2.O Professor digita código de validação incorreto
----| 4.3.O Sistema sinaliza a digitação incorreta| ----
----| 4.3.Retorna ao ponto 2 e 3 do fluxo normal do CSU05| ----




Anna Beatriz