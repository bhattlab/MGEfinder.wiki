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

## Installing *MGEfinder* using Docker
This method should work well for those who know how to use docker. Don't bother with it unless you already know how to use docker images, or if you are willing to learn how to use them.

### 1) Pull the Docker image

Assuming you have docker installed, you can pull the image with:

         docker pull mgdurrant/mgefinder

### 2) Run the docker image
You can enter into the docker image environment in interactive mode with the following command:

         docker run -it mgdurrant/mgefinder

You are now in the docker environment. You can run mgefinder immediately with the command

         mgefinder --help

To run mgefinder on a your files, you'll need to copy them to the docker image or mount them.

[NEXT: Step-by-step tutorial](https://github.com/bhattlab/MGEfinder/wiki/Tutorial)



