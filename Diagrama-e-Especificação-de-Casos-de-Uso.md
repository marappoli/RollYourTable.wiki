## Diagrama
<img alt="Tela Inicial" align="center" src ="https://github.com/marappoli/RollYourTable/blob/main/images/Casos%20de%20Uso.drawio.svg" width="500" height="550"></img>

## Dicionário de Dados
<h4>Atores do sistema:</h4>
1. Mestre: Cliente que busca encontrar jogadores para sua campanha de RPG.
2. Jogador: Cliente que busca encotrar um mestre e outros jogadores para jogar RPG.
3. Locador: Cliente que busca alugar uma sala para jogos.
4. Banco: Sistema que gerencia o pagamento das salas.

<h4>Casos de Uso:</h4>
1. CSU001 - Realiza cadastro: Funcionalidade em que o cliente e a lavanderia irão solicitar a adesão ao sistema.
2. CSU002 - Solicita Agendamento: Funcionalidade em que o cliente irá agendar o serviço desejado de acordo com as datas disponíveis informadas pela lavanderia escolhida.
3. CSU003 - Realiza Serviço: Funcionalidade em que a lavanderia executará o serviço escolhido pelo cliente.
4. CSU004 - Realiza Pagamento: Funcionalidade na qual o cliente irá fazer o pagamento do serviço escolhido.
5. CSU005 - Gerencia o Pagamento: Funcionalidade que faz com que o meio de pagamento seja responsabilidade da A&SClean.
6. CSU006 - Avalia Prestador: Funcionalidade onde o cliente irá avaliar o serviço prestado pela Lavanderia.
6. CSU006 - Avalia Prestador: Funcionalidade onde o cliente irá avaliar o serviço prestado pela Lavanderia.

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