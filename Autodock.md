Welcome to the Software-installation wiki!
sudo apt-get update
sudo apt-get upgrade

### For Desktop
wget http://mgltools.scripps.edu/downloads/tars/releases/REL1.5.6/mgltools_i86Linux2_1.5.6.tar.gz

### For Server
http://mgltools.scripps.edu/downloads/downloads/tars/releases/REL1.5.6/mgltools_x86_64Linux2_1.5.6.tar.gz

wget http://vina.scripps.edu/download/autodock_vina_1_1_2_linux_x86.tgz

wget http://effbot.org/downloads/Imaging-1.1.7.tar.gz

sudo apt-get install libjpeg62:i386

sudo wget http://autodock.scripps.edu/downloads/autodock-registration/tars/dist426/autodocksuite-4.2.6-

i86Linux2.tar

cd Downloads

tar xvf autodocksuite-4.2.6-i86Linux2.tar

cd i86Linux2

sudo mv autodock4 /usr/local/bin

sudo mv autogrid4 /usr/local/bin

tar xvzf mgltools_i86Linux2_1.5.6.tar.gz

cd mgltools_i86Linux2_1.5.6

./install.sh

tar xvzf autodock_vina_1_1_2_linux_x86.tgz or sudo apt-get install autodock-vina


### Creating aliases: add following line in .bashrc file

export PATH=/Bioinfo/mgltools_x86_64Linux2_1.5.6/bin:$PATH

alias pmv='/Bioinfo/mgltools_x86_64Linux2_1.5.6/bin/pmv'

alias adt='/Bioinfo/mgltools_x86_64Linux2_1.5.6/bin/adt'

alias vision='/Bioinfo/mgltools_x86_64Linux2_1.5.6/bin/vision'

alias pythonsh='/Bioinfo/mgltools_x86_64Linux2_1.5.6/bin/pythonsh'
