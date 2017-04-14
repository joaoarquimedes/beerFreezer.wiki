## Hardware Mínimo Necessário

Este projeto exige dos seguintes componentes:

Raspberry PI 1, 2 ou 3
![](http://www.crop11.com.br/wiki/wp-content/uploads/2017/04/raspberry_IMG_7122.jpg)

Módulo Relé de 1 Canal
![](http://www.crop11.com.br/wiki/wp-content/uploads/2017/04/raspberry_IMG_7111.jpg)

Sensor de temperatura DS18B20
![](http://www.crop11.com.br/wiki/wp-content/uploads/2017/04/raspberry_IMG_7108.jpg)

Resistor de 4.7K (podendo variar até 10K)
![](http://www.crop11.com.br/wiki/wp-content/uploads/2017/04/raspberry_IMG_7118.jpg)

Display LCD 16x2
![](http://www.crop11.com.br/wiki/wp-content/uploads/2017/04/raspberry_IMG_7094.jpg)

i2c para LCD 16x2
![](http://www.crop11.com.br/wiki/wp-content/uploads/2017/04/raspberry_IMG_7098.jpg)


## Ligando os componentes

### Tabela de GPIO do Raspberry
![](http://www.crop11.com.br/wiki/wp-content/uploads/2017/04/raspberry_header_pinout.jpg)

### Relé

Ligação
<pre>
RELÉ (PINO)                (PINO) RASPBERRY
  IN  ........................... 11
  GND ........................... 14
  VCC ........................... 4
</pre>

Identificação dos pinos do relé
![](http://www.crop11.com.br/wiki/wp-content/uploads/2017/04/raspberry_IMG_7115.jpg)

Ligando ao raspberry
![](http://www.crop11.com.br/wiki/wp-content/uploads/2017/04/raspberry_IMG_7140.jpg)

### Sensor de temperatura DS18B20

Ligação
<pre>
SENSOR (FIO)                (PINO) RASPBERRY
 VERMELHO  ........................ 1
  AMARELO  ........................ 7
   PRETO   ........................ 9

OBS.: Entre o fio amarelo e vermelho DO SENSOR possui um resistor de 4.7K
</pre>

Ligando o sensor ao raspberry
![](http://www.crop11.com.br/wiki/wp-content/uploads/2017/04/raspberry_IMG_7129.jpg)
![](http://www.crop11.com.br/wiki/wp-content/uploads/2017/04/raspberry_IMG_7130.jpg)

### Display + i2c

Primeiro há necessidade de soldar o i2c atrás do display LCD 16x2, **NESTA POSIÇÃO**
![](http://www.crop11.com.br/wiki/wp-content/uploads/2017/04/raspberry_IMG_7104.jpg)
![](http://www.crop11.com.br/wiki/wp-content/uploads/2017/04/raspberry_IMG_7098.jpg)

Ligação do i2c
<pre>
I2C (PINO)                (PINO) RASPBERRY
  GND ........................... 6
  VCC ........................... 2
  SDA ........................... 3
  SCL ........................... 5
</pre>

i2c pinagem
![](http://www.crop11.com.br/wiki/wp-content/uploads/2017/04/raspberry_IMG_7138.jpg)


### Tudo ligado

![](http://www.crop11.com.br/wiki/wp-content/uploads/2017/04/raspberry_IMG_7143.jpg)

### Exemplo Display LCD

![](http://www.crop11.com.br/wiki/wp-content/uploads/2017/04/raspberry_IMG_7174.jpg)
![](http://www.crop11.com.br/wiki/wp-content/uploads/2017/04/raspberry_IMG_7164.jpg)