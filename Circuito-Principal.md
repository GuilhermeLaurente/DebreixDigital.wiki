### Protótipo inicial

O primeiro protótipo desenvolvido para o projeto usa como vetor de interação dois potenciômetros, também conhecidos como resistor variável, ou seja, trata-se de um botão rotativo que altera sua resistência interna de 0 a 10000 ohms aproximadamente. Essa alteração gera sinais analógicos que variam de 0 a 1023 unidades e são interpretados pelo Arduino UNO que envia estas informações para o computador via comunicação serial. 

Apesar da leitura analógica ter uma resposta instantânea,

```
Componentes:   
- Arduino UNO   
- Protoboard   
- 2x Potenciômetro rotativo de 10k ohm 
- Jumpers
```   

<img src="https://raw.githubusercontent.com/GuilhermeLaurente/DebreixDigital/master/prototipo_inicial.jpg" alt="drawing" width="800"/>


( ver [[Código Arduino UNO - Leitura Analógica|Código Arduino UNO - Leitura Analógica]] )

### Raspberry Pi

```
Componentes:   
- Raspberry Pi 3 model B+  
- 2x Encoder rotativo
- led branco alto brilho 
- Jumpers
```  

<img src="https://raw.githubusercontent.com/GuilhermeLaurente/DebreixDigital/master/circuito_rasp.png" alt="drawing" width="800"/>

<img src="https://raw.githubusercontent.com/GuilhermeLaurente/DebreixDigital/master/circuito_rasp_foto.jpg" alt="drawing" width="800"/>

### Circuito Final

```
Componentes:   
- Arduino UNO   
- Mini Protoboard   
- 2x Encoder rotativo
- Jumpers
```  
