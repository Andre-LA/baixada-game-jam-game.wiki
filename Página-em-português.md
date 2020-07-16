# Estruturas de dados
## Enumerações
### EntityTag
Informa qual entidade está presente, isso é, se é um mapa de ladrilhos, um colisor de parede, o trem, o personagem do jogador, etc.
O valores dos inteiros de cada membro são equivalentes a `enum_fieldᶦ = 2ᶦ`

## Componentes
### Collider
Contém um retângulo, que é o colisor em si; o id da própria entidade (índice geracional); e uma etiqueta que informa qual "personagem" ele pertence, que será através da enumeração `EntityTag`.

### Collisions
Contém um vetor colisões contém a dupla `Collider` e `Rectangle`, que descreve o retângulo de interseção;

## Sistemas
### CollisionDetection
Leitura: `Collider`
Escrita: `Collisions`
Procedimento:
Num laço `i` será iterado os `Collider`s e `Collisions`s de uma entidade.

Inicialmente será limpando as entradas do vetor de `Collisions`.

Após isso, existirá um laço `j` que iterará sobre todos os `Collider`s do jogo exceto o `Collider` iterado no laço `i`, essa verificação será feita graças a comparação de id da entidade que está contida dentro do registro `Collider`.

Sendo ambos os `Collider`s pertencentes à entidades diferentes, é primeiramente detectada se há interseção entre os retângulos de ambos os `Collider`s através da função `Raylib.CheckCollisionRecs`, passando ambos os retângulos como argumentos e recebendo como retorno uma booliana indicado se há ou não interseção.

Se houver interseção, então será adicionado ao vetor de interseções do `Collisions` uma nova entrada contendo o `Collider` do laço `j` e o retângulo de interseção que pode ser obtido através do retorno da sub-rotina `Raylib.GetCollisionRec` passando como argumentos ambos os retângulos.