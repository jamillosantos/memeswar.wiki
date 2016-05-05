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

* **Nickname**: Nome do jogador;
* **Skins**: Lista de acessórios do jogador;

`JSON 1`: <a name="json1"></a>Handshake
```json
{
  "nickname":"Cabeça",
  "skins":["jedi","moicano"]
}
```

### 2 Servidor
O servidor recebe e distribui a informação que existe um novo jogador conectado para todos os outros jogadores. A informação distribuída é a mesma que o servidor recebeu: [Handshake](#json1).
