## CUS01

Identificação | CUS01
-- | --
Nome | Agendamento da Aula
Sumario | Processo onde o aluno agenda uma aula
Pré-condição | Não ter outra aula agendada naquele horário
Pós-condição | Professor analisa o agendamento
Atores | Aluno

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
---- | 10. Sistema confirma o pré-agendamento 


## CUS02

Identificação | CUS02
-- | --
Nome | Analise de Agendamento
Sumario | Processo onde o professor analisa o agendamento da aula
Pré-condição | Ter algum agendamento solicitado por um aluno
Pós-condição | Pagamento da aula pelo aluno
Atores | Professor

### CUS02 - Fluxo Normal
Professor | Sistema
-- | --
1.O professor solicita a lista de aulas pendentes aprovação. | ---- 
---- | 2.O sistema apresenta todas as aulas pendentes
3.O professor seleciona a aula que quer analisar e concorda com o horário solicitado | ----
---- | 4.O sistema notifica o professor de que a aula foi confirmada
---- | 5.O sistema atualiza e disponibiliza as aulas aprovadas pelo professor

### CUS02 - Fluxo Alternativo
Professor | Sistema
-- | --
3.1. O professor não concorda com o horário solicitado | ----
3.2.O professor sugere um novo horário para a aula | ----
---- | 3.3.O sistema notifica o professor que a nova sugestão de horário foi enviada

Giovana Ellero

***
## CUS03
Identificação | CUS03
-- | --
Nome | Pagamento da aula
Sumario | Aluno realiza o pagamento das aulas agendadas
Pré-condição | As aulas estarem pré-agendadas e aprovadas pelo professor
Pós-condição | O pagamento precisa ser aprovado.
Atores | Aluno

### CUS03 - Fluxo Normal
Aluno | Sistema
-- | --
----| 1.A aula é disponibilizada para pagamento, na tela de agendamentos
2.O Aluno escolhe a aula que está disponível para pagamento, e que deseja pagar.| ----
3.O aluno seleciona a forma de pagamento e finaliza o mesmo.| ----
---- | 4.O sistema registra o pagamento e confirma o recebimento para o Aluno.


### CUS03 - Fluxo de Exceção
Aluno | Sistema
-- | --
2.1.O aluno não realiza o pagamento no tempo determinado. | ----
---- | 2.2 O Sistema avisa a falta do pagamento e cancela a aula pré agendada.
---- | 2.3.Retorna ao início do fluxo normal do CSU01

## CUS04

Identificação | CUS04
-- | --
Nome |  Visualização das Aulas
Sumario | Visualizar todas as aulas
Pré-condição | As aulas estarem agendadas.
Pós-condição | As aulas terem sido realizadas.
Atores | Ator

### CUS04 - Fluxo Normal
Ator | Sistema
----| ----
----| 1.O sistema atualiza as aulas agendadas, e disponibiliza na tela de início a aula mais próxima
2.O Ator verifica quais as próximas aulas que tem que comparecer| ----
----|4.Assim que a aula foi realizada, o sistema muda essa aula para a tela histórico e disponibiliza a aula agendada mais próxima na tela inicial.

## CUS05
Identificação | CUS05
-- | --
Nome | Confirmação da aula realizada.
Sumario | Confirmação se a aula foi realizada e aproveitada pelo aluno e professor.
Pré-condição | A aula ter sido realizada.
Pós-condição | ----
Atores | Ator

### CUS05 - Fluxo Normal
Ator | Sistema
----| ----
----| 1.O Sistema disponibiliza o código de verificação para o professor e aluno 5 minutos antes da aula.
2.O Ator digita corretamente o código que o sistema disponibilizou para o professor| ----
----| 4.O Sistema valida os códigos, se corretos, libera o pagamento do professor e disponibiliza a tela de avaliação do professor para o Aluno.


### CUS05 - Fluxo de Exceção
Ator | Sistema
----| ----
4.1.O Ator digita código de validação incorreto| ----
----| 4.3.O Sistema sinaliza a digitação incorreta
----| 4.3.Retorna ao ponto 2 e 3 do fluxo normal do CSU05




Anna Beatriz