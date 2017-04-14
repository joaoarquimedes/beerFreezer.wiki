## Procedimento de instalação do sensor de temperatura

Editar o arquivo (<code>sudo nano /boot/config.txt</code>) e adicionar a linha abaixo.
<pre>
dtoverlay=w1-gpio
</pre>

Reiniciar o raspberry (<code>sudo reboot</code>)
