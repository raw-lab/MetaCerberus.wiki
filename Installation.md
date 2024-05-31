## Installation
### Installing MetaCerberus 1.3 manually due to Mamba/Conda issue (Newest Version)
> [!IMPORTANT]
> You still need to have Mamba and Conda installed. Just can't use Mamba/Conda directly for the new version, currently. Click [here](https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html) for Conda download instructions.
>  
> For each command given, enter the first line of the command, then press ENTER. Once the operation completes, the terminal prompt will reappear (blinking vertical line where you type). Proceed to the next line of the given command, press ENTER. Continue as such, line by line, until the entire given command has been entered.  

In the command line, type: 
```bash
git clone https://github.com/raw-lab/MetaCerberus.git 
cd MetaCerberus
bash install_metacerberus.sh
conda activate MetaCerberus-1.3.0
metacerberus.py --download
```

### Installing MetaCerberus 1.2.1 and below (due to current Mamba and Conda errors)

> [!NOTE] 
> We will update this as soon as Mamba/Conda corrects this error. 

#### Option 1) Mamba

> [!NOTE]
> Make sure to install Mamba in your base Conda environment unless you have OSX with ARM architecture (M1/M2 Macs). Follow the OSX-ARM instructions below if you have a Mac with ARM architecture.

* Mamba install from bioconda with all dependencies:

##### __Linux/OSX-64__
1. Install Mamba using Conda

In command line, type:
```bash
conda install mamba
```

2. Install MetaCerberus with Mamba

In command line, type:
```bash
mamba create -n metacerberus -c bioconda -c conda-forge metacerberus
conda activate metacerberus
metacerberus.py --setup
```
##### OSX-ARM (M1/M2) [if using a Mac with ARM architecture]
 
1. Set up Conda environment

In command line, type:
```bash
conda create -y -n metacerberus
conda activate metacerberus
conda config --env --set subdir osx-64
```
2. Install Mamba, Python, and Pydantic inside the environment

In command line, type:
```bash
conda install -y -c conda-forge mamba python=3.10 "pydantic<2"
```
3. Install MetaCerberus with Mamba

In command line, type:
```bash
mamba install -y -c bioconda -c conda-forge metacerberus
metacerberus.py --setup
```

> [!NOTE] 
> Mamba is the fastest installer. Anaconda or miniconda can be slow. Also, install Mamba from Conda, NOT from pip. The Mamba from pip doesn't work for install. 

#### Option 2) Anaconda - Linux/OSX-64 Only

- Anaconda install from bioconda with all dependencies:

In command line, type:
```bash
conda create -n metacerberus -c conda-forge -c bioconda metacerberus -y
conda activate metacerberus
metacerberus.py --setup
```
