||CSU02 - Criação de Campanha|
|-------------|-------------|
|Atores|Mestre|
|Sumário|Criar uma partida para o início do jogo|
|Pré-Condições|A Roll Your Table exige perfil do Mestre completamente preenchido.|
|Pós-Condições|A Roll Your Table publica a campanha após validação de dados.|
|Ponto de Inclusão|Não há Ponto de Inclusão.|
|Ponto de Exclusão|Não há Ponto de Exclusão.|

## Fluxo Principal:

* 1.0 - Cliente acessa o sistema.
* 2.0 - Roll Your Table exibe a página de perfil.
* 2.1 - Cliente clica no botão de selecionar entre jogador e Mestre.
* 3.0 - Roll Your Table exibe a página de seleção entre Mestre e Jogador.
* 3.1 - Cliente seleciona a opção Mestre.
* 4.0 - Roll Your Table exibe a página da campanha.
* 5.0 - O Mestre preenche os dados requisitados na página da campanha.
* 6.0 - Roll Your Table Recebe os dados preenchidos e publica a campanha.

## Fluxo Alternativo:

* 6.3 - Cliente deseja alterar dados de sua partida.
* 5.4 - Retorna ao passo 5 do Fluxo Principal.

## Fluxo de Exceção:

* 6.1 - Cliente deseja alterar dados de sua partida.
* 6.2 - Roll Your Table recusa alteração de dados da partida.


