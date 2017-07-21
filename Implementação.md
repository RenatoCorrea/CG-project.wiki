## Introdução
O código é implementado em 4 funções principais: 
* **init()**: responsável por criar a cena, câmeras, luzes, objetos geométricos e curvas de Bézier.
* **loadObjs()**: responsável por recuperar um arquivo `.xml` que contém informações sobre os modelos e adicionar na cena.
* **loadJsons()**: responsável por ler o modelo do Stormtrooper no formato `.json`, que contém informações sobre a animação do modelo.
* **animate()**: responsável por todas as transformações e movimentos que ocorrem na cena.

Abaixo será explicado melhor certas partes interessantes do código:

## Shader para o Sol
O shader usado no sol usa duas imagens para dar o aspecto geral do resultado final alcançado. Uma delas serve como base para sua textura definindo o aspecto geral do sol, como sua cor, enquanto a outra é utilizada pelos cálculos no vertex e fragment shader, utilizando técnicas de blend e adição de ruido para definir o shader final.

## Curvas de Bézier
A trajetória da nave foi definida usando-se união de curvas de Bézier.
Inicialmente são definidos dois pontos de interesse, P[0], que contém 2/3 do raio do planeta, e P[1], que contém o raio do planeta somado a uma constante. 

Com estes pontos, é possível criar 16 pontos de controles, simétricos e circundando o planeta. Cada ponto terá um valor (x,y,z) utilizando os pontos de interesse supracitados. 

Por fim, com os pontos de controle, são criados 8 fechos convexos ao redor do planeta, com os pontos iniciais e finais se interligando. A criação das curvas é feita através do construtor `CubicBezierCurve3()`.

Com isso, a nave voará ao redor do planeta, fazendo movimentos repetidos em formato de uma função cúbica devido à ordem que os pontos foram posicionados. 

## Câmeras
Todas as câmeras foram criadas utilizando o construtor `PerspectiveCamera`, cada uma possui uma característica específica:
* **cameraDefault**: foi associado uma série de controles, provindas do código externo `TrackballControls.js`.
* **cameraRotate**: dentro da função `animate()` é criado uma matriz de rotação, que é aplicada à câmera.
* **cameraArc**: tanto sua posição quanto sua orientação são atualizadas de acordo com a posição e orientação da nave Arc170.
* **cameraBB8**: é associada a um `container` localizado na origem da cena, de forma que a rotação da câmera circunde o planeta.

## Leitura dos Modelos
A leitura dos modelos ocorre em duas etapas distintas de acordo com a extensão do modelo. 

Inicialmente, na função `loadObjs()`, é utilizada uma função ajax para carregar e ler o arquivo `./Config/Models.xml`, que contém o nome de cada objeto, a posição, a rotação e a escala. Usando as funções `MTLLoader()` e `OBJLoader()` é carregado, respectivamente, a tetxura e o objeto. Depois, é aplicado as transformações necessárias e a sombra.

Na segunda etapa, na função `loadJsons()`, é usado a função `JSONLoader()` para ler o modelo do Stormtrooper.

Todos os modelos são então adicionados em um `array` mapeado, utilizando o nome do modelo como índice, para permitir o acesso individual na renderização.

## Animação do Stormtrooper
Para a animação do Stormtrooper, o modelo `.obj` (que pode ser baixado através do link na seção _Referências Externas_) foi importado para o programa _Blender_. 

Dentro do programa, construiu-se um esqueleto que foi associado à malha de forma automática, utilizando depois a ferramenta de _weight paint_ para ajustar a influência que cada osso exerceria no modelo.

Depois, utilizando a técnica de `key frame`, foram criadas duas poses para o modelo e os _frames_ intermediários foram gerados através de interpolação.

Finalmente, utilizando o exporter de _three.js_ para _Blender_ (presente nas _Referências Externas_), o arquivo foi salvo como `.json`, contendo os vértices para cada um dos 40 frames da animação.

Para executar a animação dentro do _WebGL_, a cada iteração da renderização, os vértices do Stormtrooper são atualizados com os vértices seguintes na animação e a propriedade `verticesNeedUpdate` é definida como `true`, para que o renderer reconstrua os vértices. 

## Trajetória da nave Arc170
A trajetória da nave segue o caminho definido pelas curvas de Bézier. Todas as curvas se encontram dentro do vetor `curves`, já na ordem correta, uma variável `curve_index` define qual a curva atual e outra `curve_counter` define o ponto da curva.

A cada iteração da renderização, é salvo o valor `t` que corresponde a um ponto na curva e a posição da nave é atualizada dada esse ponto `t`. 

Para que a nave fique sempre com a parte inferior voltada para o planeta, dependendo da curva em que se encontra, sua propriedade `up` é atualizada.

Por fim, é alterado a propriedade `lookAt` da nave para que a frente dela esteja sempre virada para o ponto seguinte à curva.

## Movimentação BB-8 e Stormtrooper
Para cada um dos modelos foi criado um `Object3D` (respectivamente, `containerBB8` e `containerStormtrooper`), localizado no centro da cena.

Os modelos foram então associados a estes objetos, de forma que qualquer alteração nos pais (_containers_) também alteraria os filhos (modelos). Assim, basta rotacionar os _containers_ para que os modelos girem ao redor do planeta, sem sair do chão e mantendo a orientação correta.

## Detecção de Colisão
Através do construtor `Box3()`, foi construída uma _hit box_ para os modelos do Stormtrooper e do BB-8.

Usando a função `intersectsBox()` é possível verificar se houve a colisão, e, caso tenha ocorrido, os _containers_ dos objetos são reposicionados para o lado, de forma que cada modelo ande um pouco para o lado e siga seu caminho.