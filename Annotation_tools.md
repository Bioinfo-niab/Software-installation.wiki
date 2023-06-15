## Prokka installation 

```
$sudo apt-get install libdatetime-perl libxml-simple-perl libdigest-md5-perl git default-jre bioperl
$sudo cpan Bio::Perl
$git clone https://github.com/tseemann/prokka.git $HOME/prokka
$/Bioinfo/prokka/bin/prokka --setupdb
$sudo ln -s /Bioinfo/prokka/bin/prokka /usr/local/bin/prokka

How to run : $prokka GCF_000005845.2_ASM584v2_genomic.fna

```

## QUSAT Installation

```
 wget https://github.com/ablab/quast/releases/download/quast_5.2.0/quast-5.2.0.tar.gz
    tar -xzf quast-5.2.0.tar.gz
    cd quast-5.2.0
./setup.py install_full or ./install_full

How to Run : $quast.py GCF_000005845.2_ASM584v2_genomic.fna

```

