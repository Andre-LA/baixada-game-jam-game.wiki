Observações:
* _Vetor_ pode se referir à estrutura de dados [`vector` do Nelua](https://github.com/edubart/nelua-lang/blob/0a5a9d383b8535b78fcad81fec2a02fbfb6b4d38/lib/vector.nelua#L158) quanto [`Vector2` do Raylib](https://github.com/raysan5/raylib/blob/bdd253a66ad4944b07d29a8533b795fd214c33fd/src/raylib.h#L173). Observe o contexto para entender a qual vetor se refere, sendo `vector` uma estrutura similar as listas de outras linguagens e `Vector2` uma dupla de números representando um ponto no espaço.

# Estruturas de dados
## Globals
Variável global que guarda em seu registro diversas "sub variáveis":
* player_input
   * Vetor de direção, representando pra onde o jogador quer ir. 
   * booliana de ação, representando a entrada do jogador.
* camera
   * booliana para modo de interpolação.
   * valor da % da interpolação.
   * ponto inicial da interpolação.
   * ponto final da interpolação.
* estado elevador
   * booliana "pode sair", indica se o personagem pode sair do elevador.

Esses valores são atualizados diretamente no game loop.

## Enumerações
### EntityTag
Informa qual entidade está presente, isso é, se é um mapa de ladrilhos, um colisor de parede, o trem, o personagem do jogador, etc.
O valor do enésimo membro da enumeração é equivalente a `2ⁿ`

### CollisionState
Informa o estado de colisão com outro objeto, pode ser Enter ou Stay.

## Componentes
## Player
Indica que a entidade é o jogador
Contém:

## Battery
Indica que a entidade é uma pilha.
Contém:
* Vetor de direção.
* Booliana que descreve se está encaixado ou não.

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
* Vetor de colisões sendo cada entrada contendo uma tripla:
   * `Collider`, colisor externo intersectado;
   * `Rectangle` que descreve o retângulo de interseção;
   * `CollisionState` que descreve se é Enter, Exit ou Stay.

## Sistemas

### CollidersSync
Leitura: `Position`, `Velocity`  
Escrita: `Collider`  
Procedimento:

Atualiza o retângulo global do `Collider`iterado de acordo com a posição do `Position`. 

Nada é feito com o componente `Velocity`, sua função como componente de leitura serve de filtro, assim, esse sistema  só será executado em entidades com movimento.

### CollisionDetection
Leitura: `Collider`  
Escrita: `Collisions`  
Procedimento:

Num laço `i` será iterado os `Collider`s e `Collisions`s de uma entidade.

Dentro existirá um laço `j` que iterará sobre todos os `Collider`s do jogo, exceto o `Collider` iterado no laço `i`, essa verificação será feita graças a comparação de ID da entidade que está contida dentro do registro `Collider`.

Sendo ambos os `Collider`s pertencentes à entidades diferentes, é primeiramente detectada se há interseção entre os retângulos globais de ambos os `Collider`s através da função `Raylib.CheckCollisionRecs`, passando ambos os retângulos como argumentos e recebendo como retorno uma booliana indicado se há ou não interseção.

Se houver interseção, é verificado se aquela interseção é a mesma que alguma das já identificadas em ciclos de jogo anteriores.

Se é uma interseção já identificada, então o seu estado é modificado para Stay.

Caso contrário, então será adicionado ao vetor de interseções do `Collisions` uma nova entrada contendo o `Collider` do laço `j` e o retângulo de interseção, que pode ser obtido através do retorno da sub-rotina `Raylib.GetCollisionRec` passando como argumentos ambos os retângulos globais e o estado Enter no estado de colisões.

Após isso é feito uma varredura de interseções do ciclo anterior que não foram identificadas, onde então são removidas do vetor.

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

Entretanto, caso haja colisões em `Collisions`, e um ou mais `Collider`s dessas interseções contenham uma das etiquetas que podem impedir a movimentação do jogador, essa manipulação não é efetuada dependendo da etiqueta:

1. Etiquetas de parede: é analisado pra cada eixo (horizontal e vertical), via diferença entre a posição do `Position` e o centro do retângulo de interseção, se a direção do movimento do `Globals.player_input` aumentaria a interseção, caso sim, então esse eixo do vetor de direção do `Velocity` será zerado.
2. Etiqueta de elevador: o movimento é completamente anulado a não ser que haja permissão de sair através do `Globals.pode_sair`. Antes disso porém, essa variável global é negada toda vez que entra em contado com o elevador. 


## BoxController
Leitura: `Box`, `Collisions`  
Escrita: `Velocity`  
Procedimento:

É similar ao `PlayerController`, ele manipula o vetor de direção do `Velocity` de acordo com o `Globals.player_input`, entretanto, ele só o faz se tiver colisão com o jogador, mas não o faz se houver colisão com a parede de acordo com a direção do movimento, também similar ao `PlayerController`.

A análise de colisão também será feita de forma similar ao `PlayerController`.

## BatteryController
Leitura: `Battery`, `Collisions`  
Escrita: `Velocity`  
Procedimento:

Manipula o vetor de direção do `Velocity` de acordo com o estado do `Battery`

*** 
