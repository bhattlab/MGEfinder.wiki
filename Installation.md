[Back to main page](https://github.com/bhattlab/MGEfinder/wiki)  

# Installing *mgefinder*
*MGEfinder* has only been tested on linux-64 systems and MacOSX. I have provided several methods of installation below.

## PREFERRED METHOD - Installing *MGEfinder* from conda environment file
This method of installation is currently the simplest, fastest, and most reliable.

### 1) Install Miniconda

Execute the following commands, and make sure to answer yes to all questions asked by the miniconda installer:
        
         wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
         bash Miniconda3-latest-Linux-x86_64.sh
         rm Miniconda3-latest-Linux-x86_64.sh
         source ~/.bashrc

### 2) Download and install *MGEfinder*
Execute the following commands to install *MGEfinder* on your machine:

         git clone https://github.com/bhattlab/MGEfinder.git
         cd MGEfinder/
         bash install.sh

### 3) Activate conda environment and install
First you'll want to activate the mgefinder conda environment. You'll need to repeat this step whenever use mgefinder.
     
         conda activate mgefinder

Now you should be able to use `mgefinder`. Test it by executing

         mgefinder --help

Try going through the [tutorial](https://github.com/bhattlab/MGEfinder/wiki/Tutorial) for to learn how to use *mgefinder*

[NEXT: Step-by-step tutorial](https://github.com/bhattlab/MGEfinder/wiki/Tutorial)



