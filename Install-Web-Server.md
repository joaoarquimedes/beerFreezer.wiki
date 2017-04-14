## Instalando Servidor Web

Para habilitar o servidor Web para acesso aos gráficos, basta instalar o Apache com PHP
<pre>
sudo apt-get install apache2 php5 -y
</pre>

Configurar o vHost do arquivo <code></code> para o diretório Web do beerFreezer
<pre>
</pre>

Habilitar o Apache na inicialização do SO
<pre>
sudo /etc/init.d/apache2 restart
sudo systemctl enable apache2
</pre>