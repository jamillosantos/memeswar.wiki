[Comunicação](Comunicação) / Handshake

# Handshake

O _Handshake_ é sempre será iniciado pelo cliente.

## 1 Cliente

O cliente deverá enviar informações para o servidor, informando sua intenção de conexão.

1. O cliente envia o [[Json 1](Comunicação_DataTypes#json1)] para o servidor.

## 2 Servidor

1. O servidor recebe uma mensagem [[Json 1](Comunicação_DataTypes#json1)];
2. Distribui a informação que existe um novo jogador conectado para todos os outros jogadores. A mensagem distribuída é a mesma que o servidor recebeu [[Json 1](Comunicação_DataTypes#json1)];
3. Envia ao jogador uma mensagem [[Json 2](Comunicação_DataTypes#json2)] com informações da nova `endpoint` para comunicação;

## 3 Cliente

O cliente receberá a mensagem [[Json 2](Comunicação_DataTypes#json2)] e passará a enviar os seguintes pacotes à nova porta.

--
[Anterior](Comunicação_Mensagens_Descoberta) | [Próximo](Comunicação_Mensagens_CriacaoEstadoGameObject)
