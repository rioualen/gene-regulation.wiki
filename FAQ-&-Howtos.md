## How to...

### Find answers to probably-already-asked questions?

Check out these Q & A sites:

* [SeqAnswers](http://seqanswers.com/)
* [Biostars](https://www.biostars.org/)
* [Biostars Galaxy](https://biostar.usegalaxy.org/)

For questions related to computing problems:

* [Stack Overflow](http://stackoverflow.com/)
* [Ask Ubuntu](http://askubuntu.com/)
* [Super User](http://superuser.com/)

### Get the best out of quality control?

* [QC Fail Sequencing](https://sequencing.qcfail.com/)

* [FastQC results interpretation](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/)

### Download and install the SPP peak-caller?

I've struggled with this one so I'll leave a few notes here: 

* Download page can be found [here](http://compbio.med.harvard.edu/Supplements/ChIP-seq/), better chose version `1.11`.
* SPP requires the Bioconductor library [Rsamtools](https://bioconductor.org/packages/release/bioc/html/Rsamtools.html) to be installed beforehand.
* Unix packages `gcc` and `libboost` (or equivalents) must be installed. 
* You can find a few more notes [here](http://seqanswers.com/forums/archive/index.php/t-22653.html).
* Good luck!

Here's the procedure I use on Ubuntu 14.04, in this very order:

In unix shell:
```
# unix libraries
apt-get update
apt-get -y install r-base
apt-get -y install libboost-dev zlibc zlib1g-dev
```

In R shell:
```
# Rsamtools
source("http://bioconductor.org/biocLite.R")
biocLite("Rsamtools")
```

In unix shell:
```
# spp
wget http://compbio.med.harvard.edu/Supplements/ChIP-seq/spp_1.11.tar.gz
sudo R CMD INSTALL spp_1.11.tar.gz
```

## Find the exact size of genomes of model organisms?

* [Link](http://users.rcn.com/jkimball.ma.ultranet/BiologyPages/G/GenomeSizes.html)