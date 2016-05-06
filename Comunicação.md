# Introdução
A comunicação entre o servidor e os clientes será em `UDP`. Sabemos que em uma solução completa, seria necessária a mistura de ambos `TCP` e `UDP`.

O protocolo `UDP` seria utilizado para enviar as estado de objetos (personagens e tiros). Já que estes objetos eles seriam constantemente atualizados, a perda de alguns pacotes não afetaria significativamente o andamento do jogo.

O protocolo `TCP` seria utilizado em informações mais vitais como a nascimento/morte de um jogador, informação de um tiro disparado, etc.

Embora este protocolo não seja plenamente o adequando em algumas situações do jogo, ele foi escolhido para facilitar a implementação e os erros decorrentes da não entrega de alguns pacotes **não serão levados em consideração**.

# Protocolo

## Handshake
O _Handshake_ é sempre será iniciado pelo cliente.

### 1 Cliente

O cliente envia as seguintes informações ao servidor.

--

### 2 Servidor
1. O servidor recebe uma mensagem [[Json 1](Comunicação_DataTypes#json1)];
2. Distribui a informação que existe um novo jogador conectado para todos os outros jogadores. A mensagem distribuída é a mesma que o servidor recebeu [[Json 1](Comunicação_DataTypes#json1)];
3. Envia ao jogador uma mensagem [[Json 2](Comunicação_DataTypes#json2)] com informações da nova `endpoint` para comunicação;

### 3 Cliente
O cliente receberá a mensagem [[Json 2](Comunicação_DataTypes#json2)] e passará a enviar os seguintes pacotes à nova porta.

## Criação/Rastreio de GameObject

Existem dois tipos básicos de GameObject na divisão em nossa mecânica e eles são:

* **Rastreaveis**

    Os GameObjects rastreáveis são aqueles que precisam ter seu estado (parcial ou completamente) compartilhados entre todos os jogadores clientes. Ex: Jogadores.

* **Cosméticos**

    São os GameObjects que não precisam ter seu estado rastreado no sistema. Normalmente são GameObjects que representam apenas efeitos visuais no sistema. Ex: Explosões, sistemas de partículas .

O servidor não faz distinção entre GameObjects, quem faz isso é o cliente. O cliente sabe quais são os tipos de objetos que devem ser rastreados e distribuídos.

Em ambos os casos, o GameObject passa pelo processo de criação. Para isto o cliente deverá gerar uma mensagem, que será direcionada ao servidor e enviada a todos os demais jogadores clientes.

### 1 Cliente

Um evento ocorre durante a partida e o jogador cliente necessita a criação de um `GameObject`. O cliente gera o objeto em sua tela então dispara a mensagem de criação para o servidor [[Json3](Comunicação_DataTypes#json3)].

### 2 Servidor
O servidor recebe a mensagem [[Json3](Comunicação_DataTypes#json3)] e a distribui entre a mensagem para os demais jogadores juntamente com o estado inicial informado.

### 3 Demais clientes

O cliente recebe a mensagem e verifica se o `ID` já está criado.

* Caso sim, o `GameObject` será atualizado de acordo com o estado informado;
* Caso não, o `GameObject` será criado.