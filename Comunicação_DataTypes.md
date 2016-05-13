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

Nenhum dado especial é requerido.

* `name`: String

    O nome de apresentação do servidor.

* `version`: String

    Versão do servidor.

Exemplo:
```json
{
  "name": "Desenvolvimento de jogos - IFRN",
  "version": "1.0.0"
}
```

--
[Anterior](Comunicação) | [Próximo](Comunicação_Mensagens_Descoberta)
