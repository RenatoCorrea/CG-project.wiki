## Introdução
O código é implementado em 4 funções principais: 
* **init()**: responsável por criar a cena, câmeras, luzes, objetos geométricos e curvas de Bézier.
* **loadObjs()**: responsável por recuperar um arquivo `.xml` que contém informações sobre os modelos e adicionar na cena.
* **loadJsons()**: responsável por ler o modelo do Stormtrooper no formato `.json`, que contém informações sobre a animação do modelo.
* **animate()**: responsável por todas as transformações e movimentos que ocorrem na cena.

Abaixo será explicado melhor certas partes interessantes do código:

## =========================================================
## Shader para o Sol
---------------------------------------

## =========================================================
## Curvas de Bézier
A trajetória da nave foi definida usando-se união de curvas de Bézier.
Inicialmente são definidos dois pontos de interesse, P[0], que contém 2/3 do raio do planeta, e P[1], que contém o raio do planeta somado a uma constante. 
Com estes pontos, é possível criar 16 pontos de controles, simétricos e circundando o planeta. Cada ponto terá um valor (x,y,z) utilizando os pontos de interesse supracitados. 
Por fim, com os pontos de controle, são criados 8 fechos convexos ao redor do planeta, com os pontos iniciais e finais se interligando. A criação das curvas é feita através do construtor `CubicBezierCurve3()`.
Com isso, a nave voará ao redor do planeta, fazendo movimentos repetidos em formato de uma função cúbica devido à ordem que os pontos foram posicionados. 

## =========================================================
## Câmeras
Todas as câmeras foram criadas utilizando o construtor `PerspectiveCamera`, cada uma possui uma característica específica:
* `cameraDefault`: foi associado uma série de controles, provindas do código externo `TrackballControls.js`.
* `cameraRotate`: dentro da função `animate()` é criado uma matriz de rotação, que é aplicada à câmera.
* `cameraArc`: tanto sua posição quanto sua orientação são atualizadas de acordo com a posição e orientação da nave Arc170.
* `cameraBB8`: é associada a um _container_ localizado na origem da cena, de forma que a rotação da câmera circunde o planeta.

## =========================================================
## Leitura dos Modelos
A leitura dos modelos ocorre em duas etapas distintas de acordo com a extensão do modelo. 
Inicialmente, na função `loadObjs()`, é utilizada uma função ajax para carregar e ler o arquivo `./Config/Models.xml`, que contém o nome de cada objeto, a posição, a rotação e a escala. Usando as funções `MTLLoader()` e `OBJLoader()` é carregado, respectivamente, a tetxura e o objeto. Depois, é aplicado as transformações necessárias e a sombra.
Na segunda etapa, na função `loadJsons()`, é usado a função `JSONLoader()` para ler o modelo do Stormtrooper.
Todos os modelos são então adicionados em um `array` mapeado, utilizando o nome do modelo como índice, para permitir o acesso individual na renderização.