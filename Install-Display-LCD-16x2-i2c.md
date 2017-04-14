## Habilitando Display LCD

### Habilitando o recurso i2c

No raspberry, executar o comando abaixo para entrar no modo de configuração. Nesta tela iremos habilitar o recurso de **i2c**.
<pre>
sudo raspi-config
</pre>

Navegue até a opção <code>5 Interfacing Options</code>

![](http://www.crop11.com.br/wiki/wp-content/uploads/2017/04/raspberry_i2c_install_1.png)

Depois vá até a opção **P5 I2C**

![](http://www.crop11.com.br/wiki/wp-content/uploads/2017/04/raspberry_i2c_install_2.png)

Seleciona e opção **Sim**

![](http://www.crop11.com.br/wiki/wp-content/uploads/2017/04/raspberry_i2c_install_3.png)

Finalize a instalação e reinicie o raspberry com o comando <code>sudo reboot</code>

### Instalar dependências

Instalar as dependências I2C-Tools e o smbus.
<pre>
sudo apt-get install i2c-tools python-smbus -y
</pre>

Para visualizar o endereço i2c do display, execute o comando
<pre>
i2cdetect -y 1
</pre>

Exemplo da saída do comando acima

![](http://www.crop11.com.br/wiki/wp-content/uploads/2017/04/raspberry_i2c_1.png)

O exemplo da imagem acima demonstra o endereço do display no número 27. Este número será utilizado para configurar o arquivo <code>functions/RPi_I2C_driver.py</code>, na linha <code>ADDRESS = 0x27</code>.