## Habilitando beerFreezer na inicialização do SO

Para iniciar o beerFreezer automaticamente junto com Raspberry assim que ele for ligado, basta seguir os passos abaixo
<pre>
cd ~
sudo cp beerFreezer/install/init.d/beerFreezer.sh /etc/init.d/
sudo chown root. /etc/init.d/beerFreezer.sh
cd /etc/rc5.d/
sudo ln -s ../init.d/beerFreezer.sh S05beerFreezer
</pre>

Agora você pode iniciar e parar o beerFreezer da seguinte maneira
<pre>
sudo /etc/init.d/beerFreezer.sh start
sudo /etc/init.d/beerFreezer.sh stop
</pre>