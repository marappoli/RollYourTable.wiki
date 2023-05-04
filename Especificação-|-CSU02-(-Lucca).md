||CSU02 - Criação de Campanha|
|-------------|-------------|
|Atores|Mestre|
|Sumário|Criar uma partida para o início do jogo|
|Pré-Condições|A Roll Your Table exige perfil do Mestre completamente preenchido.|
|Pós-Condições|A Roll Your Table publica a campanha após validação de dados.|
|Ponto de Inclusão|Não há Ponto de Inclusão.|
|Ponto de Exclusão|Não há Ponto de Exclusão.|

## Fluxo Principal:

* 1 - Cliente acessa o sistema.
* 2 - Roll Your Table exibe a página de perfil.
* 3 - Cliente clica no botão de selecionar entre jogador e Mestre.
* 4 - Roll Your Table exibe a página de seleção entre Mestre e Jogador.
* 5 - Cliente seleciona a opção Mestre.
* 6 - Roll Your Table exibe a página da campanha.
* 7 - O Mestre preenche os dados requisitados na página da campanha.
* 8 - Roll Your Table Recebe os dados preenchidos e publica a campanha.

## Fluxo Alternativo:

* 7.1 - Cliente deseja alterar dados de sua partida.
* 7.2 - Retorna ao passo 7 do Fluxo Principal.

## Fluxo de Exceção:

* 7.1 - Cliente preencheu dados de sua partida incorretamente.
* 7.2 - Retorna a etapa 7.


