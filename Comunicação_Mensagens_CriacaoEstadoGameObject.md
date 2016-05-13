[Comunicação](Comunicação) / Criação/Rastreio de GameObject

# Comunicação

## Criação/Rastreio de GameObject

Existem dois tipos básicos de GameObject na divisão em nossa mecânica e eles são:

* **Rastreáveis**

    Os GameObjects rastreáveis são aqueles que precisam ter seu estado (parcial ou completamente) compartilhados entre todos os jogadores clientes. Ex: Jogadores.

* **Cosméticos**

    São os GameObjects que não precisam ter seu estado rastreado no sistema. Normalmente são GameObjects que representam apenas efeitos visuais no sistema.

* **Independentes**

    São os GameObjects precisam ser criados mas seu estado não precisa ser rastreado, porém, ele terá alguma influência na partida quando alguma evento específico ocorrer. Ex: Tiros (são criados compartilhadamente com estados iniciais, mas o cliente que gerencia se ele é atingido ou não. **Passível de hack**).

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

--
[Anterior](Comunicação_Mensagens_Descoberta) | [Próximo](Comunicação_Mensagens_Eventos)
