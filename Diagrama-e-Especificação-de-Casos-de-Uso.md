## Diagrama
<img alt="Tela Inicial" align="center" src ="https://github.com/marappoli/RollYourTable/blob/main/images/Casos%20de%20Uso.drawio.svg" width="500" height="550"></img>

## Dicionário de Dados
<h4>Atores do sistema:</h4>

* Mestre: Cliente que busca encontrar jogadores para sua campanha de RPG.
* Jogador: Cliente que busca encotrar um mestre e outros jogadores para jogar RPG.
* Locador: Cliente que busca alugar uma sala para jogos.
* Banco: Sistema que gerencia o pagamento das salas.


<h4>Casos de Uso:</h4>

* CSU01 - Indicar preferencias de Jogador: Funcionalidade em que o mestre indica suas preferências de perfil dos jogadores. 
* CSU02 - Indicar preferências de Mestre e Partida: Funcionalidade em que o jogador indica suas preferências de perfil de mestre e de campanha. 
* CSU03 - Publica Campanha: Funcionalidade em que o mestre fornece informações da campanha que irá mestrar. 
* CSU04 - Seleciona Mestres: Funcionalidade em que o jogador seleciona os mestres que se alinham ao seu perfil. 
* CSU05 - Seleciona Jogadores: Funcionalidade em que o mestre seleciona os jogadores que se alinham com o seu perfil. 
* CSU06 - Conversa com Mestre: Funcionalidade que permite que o jogador fale com o mestre, tendo uma maior garantia de que os perfis são compatíveis. 
* CSU07 - Conversa com jogador: Funcionalidade que permite que o mestre fale com o jogador, tendo uma maior garantia de que os perfis são compatíveis.
* CSU08 - Aluga sala: Funcionalidade em que o cliente realiza o aluguel de sala para jogos.

<h4>Lista de Processos que cada ator participa: </h4>

|  |Processo 01|
|-------------|-------------|
|Ator|Mestre|
|Casos de Uso| Preferências de Jogador|
|Descrição| Mestre indica sua preferência de perfil para os jogadores|

|  |Processo 02|
|-------------|-------------|
|Ator|Jogador|
|Casos de Uso| Preferência de Mestre e Partida|
|Descrição| Jogador indica sua preferência de perfil do Mestre e da partida|

|  |Processo 03|
|-------------|-------------|
|Ator|Mestre|
|Casos de Uso| Publica Campanha|
|Descrição| Mestre apresenta mais detalhes de sua campanha|

|  |Processo 04|
|-------------|-------------|
|Ator|Jogador|
|Casos de Uso| Seleciona Mestres|
|Descrição| Jogador seleciona os Mestres que se adequam ao perfil desejado|

|  |Processo 05|
|-------------|-------------|
|Ator|Mestre|
|Casos de Uso| Seleciona Jogadores|
|Descrição| Mestre seleciona os Jogadores que se adequam ao perfil desejado|

|  |Processo 06|
|-------------|-------------|
|Ator|Jogador|
|Casos de Uso| Conversa com Mestres|
|Descrição| Jogador conversa com os mestres selecionados para decidir se participará ou não da campanha|

|  |Processo 07|
|-------------|-------------|
|Ator|Mestre|
|Casos de Uso| Conversa com jogadores|
|Descrição| Mestre conversa com os jogadores selecionados para ter certeza de que o perfil é compatível|

|  |Processo 08|
|-------------|-------------|
|Ator|Cliente|
|Casos de Uso| Aluga sala |
|Descrição| Cliente aluga sala para jogar |

## Especificação
<h4> CSU03 - Publicar Campanha (Marcella) </h4>

|Ator|Mestre|
|-------------|-------------|
|Descrição|O mestre publica uma campanha no sistema com suas preferências de jogo e jogadores|
|Fluxo principal| O mestre acessa a página de publicação de campanhas, localizado na edição de perfil, preenche as informações sobre a campanha, incluindo o tipo de jogo, o número de jogadores, as preferências de gênero, faixa etária e outras informações relevantes. O sistema armazena as informações da campanha no banco de dados. O sistema filtra os jogadores disponíveis com base nas preferências do mestre e exibe uma lista de jogadores para a campanha.|


<h4> CSU08 - Aluguel de Salas (Amanda) </h4>

|Ator|Mestre/Jogador|
|-------------|-------------|
|Descrição|O cliente realiza o aluguel de sala comercial na data desejada|
|Fluxo principal| O cliente acessa a página de aluguel de salas no aplicativo, preenche sua opção de data e horário e confirma sua escolha. O sistema capta as informações e confirma se a data está disponível, caso esteja, o jogador prossegue para o pagamento, informando sua preferência. O sistema verifica se o pagamento foi efetuado e exibe uma confirmação para o cliente.|