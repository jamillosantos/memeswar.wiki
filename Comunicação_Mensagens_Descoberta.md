[Comunicação](Comunicação) / Descoberta

# Comunicação

## Descoberta

A descoberta é um processo para facilitar a conexão de jogadores no jogo. Ele consiste
em um cliente enviar um pacote em broadcast (local). Uma vez haja algum servidor iniciado
nesta rede, ele responderá ao cliente. Nesta resposta, o cliente ficará ciente da existência
do servidor.

### 1 Servidor

O servidor deverá estar iniciado e esperando conexões na porta padrão do jogo.

### 2 Cliente

1. O cliente envia um [JSON 4](Comunicação_DataTypes#json4) de descoberta via broadcast.

### 3 Servidor

1. O servidor responde um [JSON 5](Comunicação_DataTypes#json5) de descoberta via broadcast.

--
[Anterior](Comunicação_DataTypes) | [Próximo](Comunicação_Mensagens_Handshake)
