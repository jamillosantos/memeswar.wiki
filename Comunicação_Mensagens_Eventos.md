[Comunicação](Comunicação) / Eventos

# Eventos

Os eventos são acontecimentos ocorridos durante a partida. Ex: Morte do jogador, Kill sequence, ...

## 1 Cliente

1. O cliente gera um pacote do tipo [[JSON 6](Comunicação_DataTypes#json6)] (existem vários por causa dos diversos eventos disponíveis, ver [[JSON 6](Comunicação_DataTypes#json6)] para mais detalhes)

## 2 Servidor

1. O servidor recebe uma mensagem [[Json 6](Comunicação_DataTypes#json6)];
2. Distribui a informação que existe um novo jogador conectado para todos os outros jogadores. A mensagem distribuída é a mesma que o servidor recebeu [[Json 6](Comunicação_DataTypes#json6)];

## 3 Cliente

1. O cliente receberá a mensagem [[Json 6](Comunicação_DataTypes#json6)] e apresentará o evento na interface.

--
[Anterior](Comunicação_Mensagens_Descoberta) | Próximo
