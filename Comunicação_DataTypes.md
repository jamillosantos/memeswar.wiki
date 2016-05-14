# Datatypes
Nesta seção serão encontradas descritas todas as estrutura de dados das mensagens do documento de comunicação.

## Estrutura de dados auxiliares

### <a name="data-vector3"></a>Vector3

* `x`: Float _[opcional]_

    Eixo X do vetor.

* `y`: Float _[opcional]_

    Eixo Y do vetor.

* `z`: Float _[opcional]_

    Eixo Z do vetor.

Exemplo:
```json
{
  "x": 0,
  "y": 0,
  "z": 0
}
```

### <a name="data-transformation"></a>Transformation

* `position`: [Vector3](#data-vector3) _[opcional]_

    Transformação de translate.

* `rotation`: [Vector3](#data-vector3) _[opcional]_

    Transformação de rotate.

* `scale`: [Vector3](#data-vector3) _[opcional]_

    Transformação de scale.

Exemplo:
```json
{
  "position":
  {
    "x": 0,
    "y": 0,
    "z": 0
  },
  "rotation":
  {
    "x": 0,
    "y": 0,
    "z": 0
  },
  "scale":  {
    "x": 1,
    "y": 1,
    "z": 1
  }
}
```

### <a name="data-gameObjectState"></a>GameObjectState

* `transformation`: [Transformation](#data-transformation) _[opcional]_
* `velocity`: [Vector3](#data-vector3) _[opcional]_

Exemplo:
```json
{
  "transformation": { ... },
  "velocity": { ... }
}
```

--
--

## Mensagens trocadas na comunicação

### `JSON 1`: <a name="json1"></a>Handshake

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

### `JSON 2`: <a name="json2"></a>Handshake Response

* `port`: Int

    Nova porta de conexão do usuário.

Exemplo:
```json
{
  "port": 12345,
  "name": "Desenvolvimento de jogos: IFRN"
}
```

### `JSON 3`: <a name="json3"></a>Game Creation/Update

* `command`: String

    Nome identificador do comando.

* `name`: String

    Identificador de qual GameObject deve ser instanciado.

* `id`: String

    Identificador da instância no sistema.

* `gameObject`: [GameObjectState](#data-gameObjectState)

    GameState Object

Exemplo:
```json
{
  "command":"gameObjectCreation",
  "name": "GameObjectClass",
  "id": "unique id of object here",
  "gameObject": { ... }
}
```


### `JSON 4`: <a name="json4"></a>Discovery

Nenhum dado especial é requerido.

Exemplo:
```json
{}
```

### `JSON 5`: <a name="json5"></a>Discovery Response

* `name`: String

    O nome de apresentação do servidor.

* `players`: Int

    Quantidade de jogadores já dentro do servidor.

* `version`: String

    Versão do servidor.

Exemplo:
```json
{
  "name": "Desenvolvimento de jogos - IFRN",
  "version": "1.0.0"
}
```

### `JSON 6`: <a name="json6"></a>Events

* `type`: String (died|suicide|double-kill|multi-kill|mega-kill|game-end)

    Tipo de evento que será enviado.

* `payload`: Object

    Parametros dos eventos que serão enviados.

#### Payloads por tipo

* `died`:

  Disparado pelo cliente (jogador assassinado), é acionado quando um jogador é assassinado.

  ##### Payload

  * `killer`: String

       Id do assassino.

* `suicide`:

    Disparado pelo cliente, ele é acionado em caso de suicídio.

    _(Nenhum dado precisa ser adicionado.)_

* `double-kill`:

    Disparado pelo cliente, é acionado em caso de duplo assassinato.

    _(Nenhum dado precisa ser adicionado.)_

* `mega-kill`:

    Disparado pelo cliente, é acionado em caso de triplo assassinato.

    _(Nenhum dado precisa ser adicionado.)_

* `multi-kill`:

    Disparado pelo cliente, é acionado em caso de quatruplo (ou mais) assassinato.

    _(Nenhum dado precisa ser adicionado.)_

* `game-end`:

    Disparado pelo servidor, é acionado pelo servidor quando uma partida é encerrada.

    _(Nenhum dado precisa ser adicionado.)_

Exemplo:
```json
{
  "name": "Desenvolvimento de jogos - IFRN",
  "version": "1.0.0"
}
```

--
[Anterior](Comunicação) | [Próximo](Comunicação_Mensagens_Descoberta)
