## Controles
O projeto permite que o usuário interaja de certas maneiras com a cena

## Câmeras
Existem 4 câmeras na cena, que podem ser alternadas com as seguintes teclas:
* **`1` Câmera Default:** Câmera controlável pelo usuário
* **`2` Câmera Rotate:** Câmera que rotaciona em torno de uma posição fixa através de uma matriz de transformação
* **`3` Câmera Arc170:** Câmera em primeira pessoa na nave Arc170
* **`4` Câmera BB-8:** Câmera em terceira pessoa no BB-8

## Câmera Default
Para controlar a Câmera Default foi usado o código `TrackballControls.js`. O controle é intuitivo:
* `scroll`: Zoom (+/-)
* `LMB`: Clicar e arrastar para girar a câmera
* `RMB`: Clicar e arrastar para reposicionar a câmera

## BB-8
É possível controlar o modelo BB-8
* `W/A/S/D`: Movimento do modelo
* `Q/E`: Orientação do modelo