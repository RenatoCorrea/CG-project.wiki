_Obs.: Mais informações podem ser adicionadas a esta página ao longo do desenvolvimento do projeto_

## Descrição Geral da Cena Final
O objetivo deste projeto é representar uma cena interativa referenciando o universo Star Wars.

A cena final será um planeta. No solo deste planeta, haverá um soldade Stormtrooper correndo e um droid BB-8 de movimento controlado pelo usuário. No céu do planeta, voará uma nave de modelo ARC-170. Por fim, no espaço, orbitando ao redor do planeta, haverá outro planeta e um sol.

## Câmeras
A cena poderá ser vista por uma câmera distante, que mostrará os planetas e o sol, uma câmera em primeira pessoa na nave ARC-170 e uma câmera em primeira pessoa no droid BB-8.

## Iluminação
A principal fonte de iluminação da cena será o sol, além de uma luz ambiente geral (utilizada apenas para que não fique tudo escuro do lado onde o sol não estará iluminando).

## Especificações do projeto
Para obedecer ao que foi requisitado no projeto, teremos as seguintes características na cena:
* *Objetos carregados de arquivos*: os modelos Stormtrooper, BB-8, ARC-170 e o planeta orbitante serão arquivos `.obj`.
* *Forma simples*: o sol será uma esfera simples.
* *Movimentos distintos*: o sol, o planeta e o Stormtrooper farão movimentos circulares ao redor do planeta, a nave voará através de curvas e o BB-8 será controlado pelo usuário.
* *Curva de Bézier*: o percurso da nave será diversa curvas de Bézier em sequência.
* *Texturas*: os `.obj` possuirão a textura já existente para o modelo. O planeta possuirá textura própria.
* *Shaders*: O planeta orbitante e o sol possuirão shaders próprios.
* *Câmeras*: Câmera em primeira pessoa para os modelos ARC-170 e BB-8, além de uma câmera distante para a cena.
* *Interação*: As câmera poderão ser alternadas através da tecla `space bar` e o movimento do BB-8 será controlado através das teclas `W`, `A`, `S` e `D`
* *Objeto articulado*: O Stormtrooper realizará um movimento de corrida

## Adicionais
Todo o mencionado acima será a cena mais básica, para atender aos requisitos do projeto. De acordo com a facilidade e tempo disponível, os alunos possuem a intenção de adicionar mais características para a cena. Algumas das já pensadas são: uma tropa de soldados Stormtrooper, ao invés de apenas um; Outro objetos fixos ao redor do planeta;