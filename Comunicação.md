# Introdução
A comunicação entre o servidor e os clientes será em `UDP`. Sabemos que em uma solução completa, seria necessária a mistura de ambos `TCP` e `UDP`.

O protocolo `UDP` seria utilizado para enviar as estado de objetos (personagens e tiros). Já que estes objetos eles seriam constantemente atualizados, a perda de alguns pacotes não afetaria significativamente o andamento do jogo.

O protocolo `TCP` seria utilizado em informações mais vitais como a nascimento/morte de um jogador, informação de um tiro disparado, etc.

Embora este protocolo não seja plenamente o adequando em algumas situações do jogo, ele foi escolhido para facilitar a implementação e os erros decorrentes da não entrega de alguns pacotes **não serão levados em consideração**.

--
Anterior | [Próximo](Comunicação_Datatypes)