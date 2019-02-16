### Trabalho desenvolvido por:

**Arthur Ricardo Ribeiro Lopes . Matricula - 20170033039.**

**Rhamon Espinola Pires. Matricula  - 2016081291 .**
 



# **putPixel**
 
Essa função tem o objetivo de desenhar um pixel na tela para isso ela manipula o ponteiro FBptr  que funciona como o ColorBuffer.Para essa manipulação deve ser passado um ponto (X,Y) e uma cor,para passar a cor foi criado uma struct chamada color que possui 4 valores (R de Red,G de Green,B de Blue  e A e alpha ou a transparência da cor):

![](https://lh4.googleusercontent.com/4S29Ixc8-zo7SpKaeP7vyjCV8AP0lSSUWeH_vG78o_y307LY3rrSZzmu8PmO2hhhnkU3nurtSBnM_cSW5b6caLQZFMUC9soDUwABz2VSIC8yGRFYfmMirttpgTHALxcM6ZYU9-KY)

Na função (putPixel) pegamos a coordenada (x,y) e transformamos em  uma posição no ponteiro, através da seguinte fórmula  `x*4+y*IMAGE_WIDTH*4`  onde é determinado a posição do valor de R no FBptr e as posições seguintes são as posições do G , B e  Alpha consecutivamente :

![](https://lh6.googleusercontent.com/vBndYbdtqyIAJrvWX5K4IcGoW5B0dOHxQMMR3vhi0pxDb-qhEXJ3NEyTteT3sjeFtpYtOFQx06Fyt9-yfdXDbOUVg3P3jWhd9FaKqNaf4uEqYr-n2fg0laAEbOonHrTB4P02jzhl)

Resultado com a chamada da função para o ponto (256,256):

![](https://lh4.googleusercontent.com/mOnyOvLzgqy-nYBQi9xKknJ7G8HMgQQfmq1Cto5z-Y4lCXzaIxZjw5MPPh6R-Df7aBTGJF4L5asE7vJ7tLaMXIGfgTV3D92AFBy4WuX_yNInrtYXAgZbQRx4CXLeGp8R4cQ30a27)

# drawLine

A draLine tem o objetivo de traçar uma linha entre dois pontos para isso  foi utilizado uma variação do algoritmo de Bresenham: o algoritmo do Ponto Médio:

![](https://lh3.googleusercontent.com/kuwf8veFlIMPOYSt0zAUnI1AU5CcKwJkOpjHxHAQYzgLK6nRPOjQENEibyx5_oEv--C9Xx7btqDbRlMQtKTABJafzIXSREXHLLe3EnJgmPTaGsai7dglgpl0VYEQeIPaSPV_M4dP)

Um problema de desse algoritmo é que ele só funciona para retas com uma inclinação entre 0° e 45° ou seja no primeiro octante do plano XY.Para utilizar esse algoritmo em outros octantes vamos analisar a imagem abaixo:

![](https://lh5.googleusercontent.com/eM23AzNRpFkDyo_PAXXmPy42SS4CEBmBRI-Lnn5YHdYpky23AzXNuSzYNQFhCH5SCqZOV8RLYqPqNCfxn-3-Y5CSzDpvX1QL01Nptp5_znzTSvBTIGntKJQPciIOjFpHRhDjpRPG)

Note na imagem que para os octantes com DeltaX < 0 podemos interpretar em outros octantes .
* Retas no octante 5 podem ser representadas no octante 1;
* Retas no octante 6 podem ser representadas no octante 2;
* Retas no octante 4 podem ser representadas no octante 8;
* Retas no octante 3 podem ser representadas no octante 7;

Com isso basta analisar o algoritmo apenas no octante 1 ,2 ,7 e 8:

Para o octante 1 temos o algoritmo padrão do ponto médio.

![](https://lh4.googleusercontent.com/ODi35epM9w6W1R4GiC4DSyI5hIEXpMpncwVfT8uDdAFv6iX_48EELyz6EPZNPDCy8salCSBG_tiOAj7Y703gezMo5ENIPEkWHBtQWrj4IGliHusTUuNlJDaV9ZL-BjcfCcUkvTC4)

Para o octante 2 o DeltaY é maior que o DeltaX, portanto, o pixel que sempre será incrementado será o do eixo Y, e o pixel do eixo X só será incrementado quando o algoritmo decidir por Ne.Para isso basta trocar as variáveis X e Y no algoritmo do octante 1.

![](https://lh4.googleusercontent.com/JuP94A6qSONOT8jHDrgsU8G60N-QzK2h4G8bVCV6lFQmuGYRqnLnEwWVJBBcbFbmCEMGva56msWsx9uy8d-JBnWCYi3fWn91VpqSPbVYebqsQK8C71JSxAwlh-uBoGcyKwyP7slp)

Para o octante 7 é utilizado o algoritmo do octante 2 porém nesse octante iremos sempre decrementar o Y uma vez que a reta nesse octante cresce negativamente.

![](https://lh6.googleusercontent.com/L4I27zBgDw-UUHMf-1i8vhnWWn9zGhVxFuBkBrkiaXZbxoZHIRtcxHHY3UAoFgj4HhxyD6Qjpm81KXI5e_1GZNb25Zh7eR7B4ON2ySdHQ3RXiGdBynwKJkvT8d6OiCQ4UYSIkGKv)

Para o octante 8 é utilizado o algoritmo padrão como no octante 1 mas dessa vez iremos decrementar o X já que a reta nesse octante assim como no octante 7 cresce negativamente.

![](https://lh4.googleusercontent.com/XQ_SX4fdtEtxRtMwlz0J6I6wsRH6dobhV3EJANvbqcAYMaYXYoZUGe0zk3_PxHehqDtSmPNvGpzqKu-2W8znqNmVP-VejduaaGfmC9fDQl2eiI3b2WXLKf95PsoFjn3P2cnWSKO5)

Resultado da função ao desenhar todos os octantes:

![](https://lh5.googleusercontent.com/L-H1icOMLO6sQuasS9TA-ChHAjZG4xJIaOZW8ZBe1RqaIveJaT8JI1d2BSO4ib6cFXSrHhGCHBx5RJ17u7SQsN6cFR7Jm3Rh9UQpZpHQfJyTO4qYUZkN09am_5Rr0xwwYuLCFzjd)

# drawTriangle
 
Essa função é simples ela recebe três pontos (x,y) e chama a função drawLine para traçar uma linha entre esses pontos assim formando um triângulo.

![](https://lh3.googleusercontent.com/WjlOL3Nkfcn8X-a_5M1scZdfbtDJh0dcka4aSl5qmzPp7y1tGMvlEubl1kYrYcqcYFu0wCE1QwtyArVKxr2nXFlFm2JfjvBJjkiUZ2t7apWabnxrF58CELoHK6NO1yQCDIkapHGf)

Um problema encontrado nessa função foi que quando ela chama a drawLine pode ser que o Xinicial seja maior que o Xfinal ou mesma coisa para o Y isso faria com que apareça apenas um ponto na tela.Para resolver esse problema dentro da função drawLine foi criado um condicional para esses casos que inverte o valor Inicial com o  final assim consertando esse problema.

![](https://lh3.googleusercontent.com/zSfNJ52Jlei1q_PupDLAs5vzAWKILG6oKNMG4si3IJHv6OKRO8nSgq_xVtC7xh22ta7dzSFkediv-1P9p6kXYmI9d7GxNsLDZm1v1uUSElLbSKhsxzvLr3L9lx7pavfTfqhxdE7T)

Resultado do drawTriangle:

![](https://lh6.googleusercontent.com/1lT8W6tIAiTPIwl-2MkOj9rs1zJ9JBDSeyAkwm4i0yAnyQrK9dcIx2c2CQzCPlllMdFM41W7k-mHhPaK27SMlUCO9eFPRAhqa3JnBtExlgk8YHju-kbJdjCGlC2g8G3Lma3b9v_9)

# Interpolação de cor

Para a interpolação de cor foi feito uma modificação na struct color, foi incluído um valor final para cada cor e também uma valor para a variação de cada cor:

![](https://lh5.googleusercontent.com/WwiaXV4Di23brZV04U6cbpZOe7mWfoVITt0a08ThoQMHyQ1cE6Wc83Jfimrl5xQVg-3lDNAQzu_QOyvNPpuyT8x7VKCwH4E4bYoJiKA)

Para calcular a variação foi criado uma função que recebe uma cor e o delta x e o delta y o cálculo consiste em subtrair a cor inicial da cor final e dividir o resultado pela maior variação(ou em X ou em Y) : 

![](https://lh6.googleusercontent.com/yfAoH5eqzPm7gznFmYVUiTDASVxR0iNUfdFa6EpRwmxRTZRwZ4fLHvM5NbHy9h623_C-WF_NaSJY79rH8EW6ftwuyO8kpCZGC4Y0OTdvJUUjMdshrH_z_9P-_lrDpYhos7Fg0m1W)

Depois da variação calculada agora depois de cada putPixel essa variação é incrementada na cor inicial até atingir a cor final no último pixel:

![](https://lh6.googleusercontent.com/_jCIMbVfiUGZThlEg8FOdfemaQmkpNhIEjzwkASTgWbKtFRs4EnkB55-5FkfoWWZiFZQAm7B4L1aIWln3vcdz1aO9BM-Myj2_xnbg6cDEP9rsiLFcr41gRWeq4skLjFffAQ62Gpz)

Resultado da interpolação de cor do vermelho para o verde:

![](https://lh6.googleusercontent.com/YQP5ibw6XjfVQM2sgGohMxasTjUSAmrsco_GiFX36PUw-a93vB0kt3ozGyCLwJWkXiyYNaD4gcQ8x16IZKeM2HY0ootRa7S7iPy9zJRsVWrjDB14uEocGCQYI-0rZHcv83U6QZTM)

## Referências:
* Notas de Aula do Prof. Christian.
* [The Bresenham Line-Drawing Algorithm, por Colin Flanagan.](http://www.cs.helsinki.fi/group/goa/mallinnus/lines/bresenh.html)
* [Bresenham’s line algorithm (Wikipedia).](https://en.wikipedia.org/wiki/Bresenham%27s_line_algorithm)



