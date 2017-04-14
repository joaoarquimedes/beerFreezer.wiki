## Instalando o sistema

Para instalar o beerFreezer, você precisa do programa GIT, para isso basta instalar com o seguinte comando
<pre>
sudo apt-get install git -y
</pre>

Depois basta baixar o beerFreezer
<pre>
cd ~
git clone https://github.com/joaoarquimedes/beerFreezer.git
</pre>

**OBS 1.:** Caso você deseja realizar a instalação em um diretório diferente do exemplo acima (/home/pi), o único arquivo que contém a referência do PATH absoluto é o arquivo <code>beerFreezer/install/init.d/beerFreezer.sh</code>

**OBS 2.:** O arquivo que contém a "execução" do programa é o <code>beerFreezer/beerFreezer.py</code>. Mas não execute ainda, finalize o procedimento de instalação do projeto nos passos a seguir da Wiki.

Após baixado, renomeie o arquivo <code>beerFreezer/config.ini.dist</code> para <code>beerFreezer/config.ini</code>. Exemplo:
<pre>
cd ~
cd beerFreezer/
cp config.ini.dist config.ini
</pre>

Neste arquivo <code>config.ini</code> contém os parâmetros de configurações do sistema para monitoramento da temperatura e tempo para poder religar o freezer.