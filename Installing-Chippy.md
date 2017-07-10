Very short installation guide.



ChipPy is designed to run on Linux/Unix and MacOS systems.



You'll need Python 2.7, numpy, matplotlib, pycogent at minimum. You'll also want Samtools if you want to read ChIP-Seq counts directly from sorted, indexed BAM files (the alternative is to read from BED files). The installation instructions for each of these is available on their sites, which are linked in the names above. If for some reason the links don't get you there, Google will - the first search result for each of the terms above leads to their home pages. To use the graphical interface (GUI) you will need to have PyQt4 installed on your system.



ChipPy itself is easiest to get through the Mercurial repository on this site. The Mercurial (hg) source control manager (SCM) can be found here. 

Once Mercurial is installed, installing ChipPy to 'chippy_dir' is as simple as:

> hg clone https://hg.assembla.com/chippy_functional_genomics chippy_dir 



The advantage of using Mercurial is that once ChipPy has been cloned you can get updates with:

chippy_dir> hg pull