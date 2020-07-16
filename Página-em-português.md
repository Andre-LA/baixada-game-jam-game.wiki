Observações:
* _Vetor_ pode se referir à estrutura de dados [`vector` do Nelua](https://github.com/edubart/nelua-lang/blob/0a5a9d383b8535b78fcad81fec2a02fbfb6b4d38/lib/vector.nelua#L158) quanto [`Vector2` do Raylib](https://github.com/raysan5/raylib/blob/bdd253a66ad4944b07d29a8533b795fd214c33fd/src/raylib.h#L173). Observe o contexto para entender a qual vetor se refere, sendo `vector` uma estrutura similar as listas de outras linguagens e `Vector2` uma dupla de números representando um ponto no espaço.

# Estruturas de dados
## Globals
Variável global que guarda em seu registro diversas "sub variáveis":
* player_input
   * Vetor de direção, representando pra onde o jogador quer ir. 
   * booliana de ação, representando a entrada do jogador.

Esses valores são atualizados diretamente no game loop.

## Enumerações
### EntityTag
Informa qual entidade está presente, isso é, se é um mapa de ladrilhos, um colisor de parede, o trem, o personagem do jogador, etc.
O valores dos inteiros de cada membro são equivalentes a `enum_fieldᶦ = 2ᶦ`

## Componentes
## Player
Indica que a entidade é o jogador

## Battery
Indica que a entidade é uma pilha

## Box
Indica que a entidade é uma caixa

## NPC
Indica que a entidade é um personagem não controlável.

### Position
Contém:
* Vetor da posição da entidade.

### Velocity
Contém:
* Vetor normalizado de direção
* Número da velocidade escalar.

### Waypoints
Contém:
* Vetor de pontos de espaço
* Índice do ponto atual

### Collider
Contém:
* Retângulo do colisor local, relativo à posição da entidade
* Retângulo do colisor global, relativo ao seu espaço em jogo
* ID da própria entidade (índice geracional)
* Etiqueta `EntityTag` que informa qual objeto ele pertence.

### Collisions
Contém:
* Vetor de colisões sendo cada entrada contendo uma dupla `Collider` e `Rectangle`, que descreve o retângulo de interseção;

## Sistemas

### CollidersSync
Leitura: `Position`, `Velocity`  
Escrita: `Collider`  
Procedimento:

Atualiza o retângulo global do `Collider`iterado de acordo com a posição do `Position`. 

Nada é feito com o componente `Velocity`, sua função como componente de escrita serve de filtro, assim, esse sistema  só será executado em entidades com movimento.

### CollisionDetection
Leitura: `Collider`  
Escrita: `Collisions`  
Procedimento:

Num laço `i` será iterado os `Collider`s e `Collisions`s de uma entidade.

Inicialmente será limpando as entradas do vetor de `Collisions`.

Após isso, existirá um laço `j` que iterará sobre todos os `Collider`s do jogo exceto o `Collider` iterado no laço `i`, essa verificação será feita graças a comparação de ID da entidade que está contida dentro do registro `Collider`.

Sendo ambos os `Collider`s pertencentes à entidades diferentes, é primeiramente detectada se há interseção entre os retângulos globais de ambos os `Collider`s através da função `Raylib.CheckCollisionRecs`, passando ambos os retângulos como argumentos e recebendo como retorno uma booliana indicado se há ou nã* Velocidade de o interseção.

Se houver interseção, então será adicionado ao vetor de interseções do `Collisions` uma nova entrada contendo o `Collider` do laço `j` e o retângulo de interseção que pode ser obtido através do retorno da sub-rotina `Raylib.GetCollisionRec` passando como argumentos ambos os retângulos globais.

***

### WaypointController
Leitura: `Waypoints`, `Position` 
Escrita: `Velocity`  
Procedimento:

Atualiza a direção de `Velocity` para que ele se movimente até o ponto indicado pelo índice da posição atual de `Waypoint`. 

O valor de direção é obtido através da normalização do vetor da diferença entre a posição do `Position` e a posição do ponto atual do `Waypoint`.

Quando esse vetor de diferença é menor que `x` (esse x será especificado pelo código e não aqui), é incrementado o índice da posição atual de `Waypoint`, mas respeitando o limite do vetor de posições, dando um ciclo de volta para 0 se ultrapassar o limite.

## PlayerController
Leitura: `Player`, `Collisions`, `Position`  
Escrita: `Velocity`  
Procedimento:

Manipula o vetor de direção do `Velocity` de acordo com os valores guardados em `Globals.player_input`. 

Entretanto, caso haja colisões em `Collisions`, e um ou mais `Collider`s dessas interseções contenham na sua etiqueta a informação que pertencem à um colisor que deve impedir o movimento do jogador, é analisado pra cada eixo (horizontal e vertical), via diferença entre a posição do `Position` e o centro do retângulo de interseção, se a direção do movimento do `Globals.player_input` aumentaria a interseção, caso sim, então esse eixo será zerado no vetor de direção do `Velocity`.

## BoxController
Leitura: `Box`, `Collisions`  
Escrita: `Velocity`  
Procedimento:


## BatteryController
Leitura: `Battery`, `Collisions`  
Escrita: `Velocity`  
Procedimento:

*** 
