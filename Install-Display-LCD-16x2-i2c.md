## Habilitando Display LCD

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