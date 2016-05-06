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

##### `JSON 1`: <a name="json1"></a>Handshake

* `nickname`: String

    Nome do jogador.

* `skins`: String[]

    Lista de acessórios do jogador.

Exemplo:
```json
{
  "nickname":"Cabeça",
  "skins":["jedi","moicano"]
}
```
--

### 2 Servidor
1. O servidor recebe o [Json 1](#json1);
2. Distribui a informação que existe um novo jogador conectado para todos os outros jogadores. A informação distribuída é a mesma que o servidor recebeu: [Json 1](#json1);
3. Envia ao jogador o [Json 2](#json2) com informações da nova `endpoint` para comunicação;

--
##### `JSON 2`: <a name="json2"></a>Handshake Response

* `port`: Int

    Nova porta de conexão do usuário.

Exemplo:
```json
{
  "port": 12345
}
```
--

### 3 Cliente
O cliente receberá a o [Json 2](#json2) e passará a enviar os seguintes pacotes à nova porta.