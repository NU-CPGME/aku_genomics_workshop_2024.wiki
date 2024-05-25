**May 2024**

*Egon A. Ozer, MD PhD (<e-ozer@northwestern.edu>)*  
*Ramon Lorenzo Redondo, PhD (<ramon.lorenzo@northwestern.edu>)* 

---

## Introduction

There are many ways to install software applications on computer systems. In general, possible installation options include downloading an application as a pre-built executables, if available, that is specific for your operating system or by getting the source code from a code repository like [GitHub](https://github.com) and compiling it on your system. 

One of the easier options for installing software is to use a package manager. A package manager is a bit like the App Store on your phone where apps can be downloaded and installed from a single source. Package managers will often also determine whether the software you want to install depends on any other software to run and will download and install those dependencies, too.

Lubuntu and other Debian-based Linux distributions (like Ubuntu or Mint, for example) have a built-in package manager called the Advance Package Tool (APT) to search, manage, and query information about software packages. The package manager is called with the `apt` command. 

Although the software that can be installed with `apt` is extensive, it is not comprehensive so we will have to take several approaches to install all of the software we need. This will also include the use of Conda / Mamba, another package manager we will cover in the next section.

## Software to Install

### Step 1.A - Tablet  <a href="https://ics.hutton.ac.uk/tablet/"><img src="images/tablet.png" width="60"/></a>

[Tablet](https://ics.hutton.ac.uk/tablet/) is a program that can be used to visualize and analyze read-based alignments against a reference sequence. 

* You will first need to install the Canberra GTK modules in terminal using apt:

    ```Shell
    sudo apt install libcanberra-gtk-module
    ```

* Download the Linux 64-bit version of Tablet from [https://ics.hutton.ac.uk/tablet/download-tablet/](https://ics.hutton.ac.uk/tablet/download-tablet/)
 

### Step 1.B - FigTree  <a href="http://tree.bio.ed.ac.uk/software/figtree/"><img src="images/FigTree.png" width="60"/></a>

[FigTree](http://tree.bio.ed.ac.uk/software/figtree/) is a program to view phylogenetic trees. Files that can be viewed in FigTree generally end with the suffix `.tre` or `.nwk`.  

* In terminal:
     
     ```Shell
     sudo apt install figtree
     ```


### Step 1.C - SeaView  &nbsp;<a href="http://doua.prabi.fr/software/seaview"><img src="images/seaview.png" width="50"/></a>

[SeaView](http://doua.prabi.fr/software/seaview) is a program that can view and generate multiple sequence alignments of DNA and protein sequence as well as multiple other functions.

* In terminal:

    ```Shell
    sudo apt install seaview
    ```

### Step 1.D - R <a href="https://www.r-project.org/"><img src="images/Rlogo.svg" width="50"/></a> &nbsp; and RStudio <a href="https://posit.co/download/rstudio-desktop/"><img src="images/rstudio-icon.png" width="50"/></a> 

[R](https://www.r-project.org/) is a statistical and graphics programming and analysis software with several other applications to aid in the analysis of genomics data. </br>
[RStudio](https://posit.co/download/rstudio-desktop/) is an application for programming and running R code and visualizing output. 

[Follow this link](https://computingforgeeks.com/how-to-install-r-and-rstudio-on-ubuntu-debian-mint/) for a nice guide on the installation process that is outlined below.

In this process we are using the program `wget` to download a file from a web address. In this case, it is the debian repository for the correct version of RStudio.

* In terminal:

    ```Shell
    wget -qO- https://cloud.r-project.org/bin/linux/ubuntu/marutter_pubkey.asc | \
        sudo gpg --dearmor -o /usr/share/keyrings/r-project.gpg
        
    echo "deb [signed-by=/usr/share/keyrings/r-project.gpg] \
        https://cloud.r-project.org/bin/linux/ubuntu jammy-cran40/" | \
        sudo tee -a /etc/apt/sources.list.d/r-project.list
        
    sudo apt update 
    
    sudo apt -y install r-base r-base-dev libcurl4-openssl-dev \
        libfontconfig1-dev libharfbuzz-dev libfribidi-dev \
        libfreetype6-dev libtiff5-dev libxml2-dev cmake 
        
    wget https://download1.rstudio.org/electron/jammy/amd64/rstudio-2023.12.1-402-amd64.deb
      
    sudo apt -y install -f ./rstudio-2023.12.1-402-amd64.deb  
    
    rm rstudio-2023.12.1-402-amd64.deb  
    ```
    
><a name="rpackages"></a>These next commands install the R packages that are required for the [R Basics](4B-R-Basics) exercises later in the workshop. This installation is fairly long, so you don't have to run this command now, but please do so sometime before that session.

* In terminal:   

    ```Shell
    sudo Rscript -e 'install.packages(c("tidyverse", "ggsci", "ape", \
    "RColorBrewer", "lubridate","ggpubr", "rlang", "BiocManager")); \
    library(BiocManager); \
    BiocManager::install(c("ggtree", "ggtreeExtra", "treeio"))'
    ```


### Step 1.E - Docker <a href="https://www.docker.com/"><img src="images/docker.png" width="50"/></a> and EPI2ME <a href="https://labs.epi2me.io/about/"><img src="images/epi2me.png" width="50"/></a>

Docker is a system for packaging software and all required supporting applications and libraries independent of the other software and setup of the host computer. Everything is packaged in "containers" that are self-contained. This allows for maximum reproducibility of results, avoidance of software conflicts, and enhanced security.

For more information on Docker and containers, [here](https://docs.docker.com/get-started/overview/) is a nice introduction.

For our purposes, we need to install Docker in order to be able to use the [EPI2ME](https://labs.epi2me.io/about/) software pipelines for Nanopore sequence data analysis.

* To install Docker:

    ```Shell
    sudo apt update
    sudo apt install -y docker.io
    sudo usermod -aG docker ${USER}
    sudo systemctl restart docker
    ```
    
* **After running the commands above, you will need to reboot the VM.** After the VM reboots, test if Docker is working by reopening Terminal and typing:

    ```Shell
    docker run hello-world
    ```

* Now that you have Docker working you can install EPI2ME. Detailed instructions for other operating systems are [here](https://labs.epi2me.io/installation/) in case you want to install on another system.
* Download the most recent version of the Epi2Me repository file that can be found on their [Downloads](https://labs.epi2me.io/downloads) page and install it using `apt`:

     ```Shell
     wget https://ont-exd-int-s3-euwst1-epi2me-labs.s3.amazonaws.com/installers/epi2me_5.1.10_amd64.deb
     sudo apt install ./epi2me_5.1.10_amd64.deb
     ```

* Open the Epi2Me application from the Lubuntu menu --> Accessories --> EPI2ME

    <img src="images/lubuntu-epi2me.png" width="400"/>     

* Click "Continue" on the following screens to automatically install Java if necessary and to test the Docker installation. 

---

# [Back to table of contents](Home)

---

<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.