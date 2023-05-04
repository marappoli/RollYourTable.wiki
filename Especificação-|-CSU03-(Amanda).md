||CSU02 - Aluguel de salas|
|-------------|-------------|
|Atores| Locador |
|Sumário|Alugar salas para jogar RPG.|
|Pré-Condições|A Roll Your Table apresenta as datas e horários disponíveis para alugar salas.|
|Pós-Condições|A Roll Your Table armazena os dados  |
|Ponto de Inclusão|Não há Ponto de Inclusão|
|Ponto de Exclusão|Não há Ponto de Exclusão|

## Fluxo Principal:

* 1 - Locador acessa o sistema.
* 2 - Roll Your Table exibe a página de aluguel de salas.
* 3 - Locador preenche os dados referentes a data e horário de interesse.
* 4 - Roll Your Table armazena os dados no sistema e confirma a disponibilidade da sala.
* 5 - Roll Your Table exibe opções de pagamento.
* 6 - Locador realiza o pagamento conforme sua preferência.
* 7 - Roll Your Table confima o pagamento.

## Fluxo Alternativo:

### Fluxo 1:
* 3.1 - Roll Your Table informa que não há disponibilidade na data ou horário escolhidos.
* 3.2 - Locador informa nova data e horário.
* 3.3 - Retorna ao passo 4 do Fluxo Principal.

### Fluxo 2:
* 6.1 - Os dados do pagamento foram inseridos incorretamente.
* 6.2 - Roll Your Table informa o(s) dado(s) que foram inseridos incorretamente ao locador.
* 6.3 - Retorna ao passo 7 do Fluxo Principal.


## Fluxo de Exceção:

* 3.1 - Cliente não preenche completamente os dados requisitados.
* 3.2 - Roll Your Table informa que faltam dados a serem preenchidos.
* 3.3 - Retorna ao passo 4 do Fluxo Principal.


