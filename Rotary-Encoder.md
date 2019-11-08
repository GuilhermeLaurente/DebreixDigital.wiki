O encoder rotativo é um componente que tem como função converter a atuação do usuário em impulsos elétricos de onda quadrada, ou seja, os sinais digitais são gerados a partir do movimento de rotação aplicado ao componente para então serem interpretados pelo Arduino.

Para isso há um par de emissores infra-vermelho deslocados entre si e separados por um disco estriado de seus respectivos receptores.

![](https://raw.githubusercontent.com/GuilhermeLaurente/DebreixDigital/master/encoder_1.jpg)

Dessa forma quando o disco é girado pelo usuário a recepção do sinal se alterna entre os espaços vazados de forma que existam 4 momentos distintos: os dois receptores recebem sinal, ou apenas um recebe sinal, ou apenas o outro, ou ainda nenhum dos dois recebe sinal.

![](https://tecnoloxia.org/wp-content/uploads/220px-Incremental_directional_encoder.gif)

![](https://tecnoloxia.org/wp-content/uploads/QuadratureAnimation.gif)

![](http://www.technoblogy.com/pictures/kvm/rotaryencoderwaveforms1.gif)

![](http://www.technoblogy.com/pictures/kvm/rotaryencoderwaveforms2.gif)

