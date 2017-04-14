## Procedimento de instalação do sensor de temperatura

Editar o arquivo (<code>sudo nano /boot/config.txt</code>) e adicionar a linha abaixo.
<pre>
dtoverlay=w1-gpio
</pre>

Reiniciar o raspberry com o comando abaixo
<pre>
sudo reboot
</pre>

Para maiores detalhes do procedimento de instalação e configuração <a href="https://learn.adafruit.com/adafruits-raspberry-pi-lesson-11-ds18b20-temperature-sensing/parts" target="_blank">acesse este link</a>