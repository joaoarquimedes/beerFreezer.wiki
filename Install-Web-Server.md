## Instalando Servidor Web

Para habilitar o servidor Web para acesso aos gráficos, basta instalar o Apache com PHP
<pre>
sudo apt-get install apache2 php5 -y
</pre>

Configurar o vHost do arquivo <code>sudo nano/etc/apache2/sites-enabled/000-default.conf</code> para o diretório Web do beerFreezer. Exemplo:
<pre>
<VirtualHost *:80>
    ServerAdmin webmaster@localhost
    DocumentRoot /home/pi/beerFreezer/web

    <Directory /home/pi/beerFreezer/web>
        AllowOverride None
        Allow from all
        Options -MultiViews
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
</pre>

Habilitar o Apache na inicialização do SO
<pre>
sudo /etc/init.d/apache2 restart
sudo systemctl enable apache2
</pre>