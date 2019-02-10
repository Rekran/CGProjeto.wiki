# **putPixel**
 
Essa função tem o objetivo de desenhar um pixel na tela para isso ela manipula o ponteiro FBptr  que funciona como o ColorBuffer.Para essa manipulação deve ser passado um ponto (X,Y) e uma cor,para passar a cor foi criado uma struct chamada color que possui 4 valores (R de Red,G de Green,B de Blue  e A e Alfa ou a transparência da cor):

![](https://lh4.googleusercontent.com/4S29Ixc8-zo7SpKaeP7vyjCV8AP0lSSUWeH_vG78o_y307LY3rrSZzmu8PmO2hhhnkU3nurtSBnM_cSW5b6caLQZFMUC9soDUwABz2VSIC8yGRFYfmMirttpgTHALxcM6ZYU9-KY)

Na função (putPixel) pegamos a coordenada (x,y) e transformamos em  uma posição no ponteiro, através da seguinte fórmula  x * 4 + y*IMAGE_WIDTH*4 onde é determinado a posição do valor de R no FBptr e as posições seguintes são as posições do G , B e  Alfa consecutivamente :

![](https://lh6.googleusercontent.com/vBndYbdtqyIAJrvWX5K4IcGoW5B0dOHxQMMR3vhi0pxDb-qhEXJ3NEyTteT3sjeFtpYtOFQx06Fyt9-yfdXDbOUVg3P3jWhd9FaKqNaf4uEqYr-n2fg0laAEbOonHrTB4P02jzhl)

