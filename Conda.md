## Get Started

We recommend using [miniconda](https://docs.conda.io/en/latest/miniconda.html) to manage your packages. Below is a standard setup of miniconda and common usage commands.

1. Download miniconda: from [here](https://docs.conda.io/en/latest/miniconda.html) choose and download the correct version for your system. Alternatively you can use wget to download the installer 
    ```
    wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh 
    ```
   
2. Install miniconda (Depending on the system you will have downloaded a different `.sh`  file).
   
    Linux:
    ```
    bash Miniconda3-latest-Linux-x86_64.sh
    ```
    or Mac:
    ```
    bash Miniconda3-latest-MacOSX-x86_64.sh
    ```

At this point wou will be working in the base environment. You can install packages in the base environment, but we recommend you refrain from using the base environment for data analysis.

3. Create a new environment:
   - Create a de-novo environment:  `conda create -n <environment-name> <package1> <package2> <packageN>`. 
    For instance, to create an environment named `zoo` with python 3.8 and pandas in the environment you can run
        ```
        conda create -n zoo python=3.8 pandas
        ```

    - Create an environment from a yaml configuration file. In most cases you do not want to start an environment from scratch and install all packages manually, but you already have a list of necessary packages. For instance you want to replicate an analysis done a year ago and you saved the configuration of your environment. 
        
        All you need is a yaml  configuration file (e.g. `example-environment.yml`) that specifies a list of packages (here we are creating a simple environment to run jupyter notebooks with some base data science packages like numpy, pandas and matplotlib). 
        ``` 
        name: example-environment
        channels:
        - conda-forge
        - defaults
        - bioconda
        dependencies:
        - python=3.8.12
        - ipykernel=6.6.0
        - ipython=7.30.1
        - matplotlib=3.3.4
        - nb_conda_kernels=2.3.1
        - notebook=6.4.6
        - numpy=1.19.2
        - pandas=1.3.5
        - seaborn=0.11.2
        ```

        The you can create the environment as follows: 
        ```
        conda env create -f example-environment.yml
        ```
        
4. Activate and deactivate environments: every time you want to use an environment you have to activate it and deactivate it once you are done.
    ```
    conda activate <environment-name>
    ...
    analysis
    ...
    conda deactivate
    ```

5. Add packages to an environment (when environment is active):
   ```
   conda install -c <channel1> <package1>
   ```

   The channels are the repositories that release the package (conda-forge, anaconda, bioconda are the main one). You will find all packages at [anaconda.org](https://anaconda.org/conda-forge/numpy).

6. Save an environment: You have an environment with a number of packages installed and you want to replicate it on another machine or you need to release it for reproducibility. You can export the environment to a yml file running (from the activate environment):
    ```
    conda env export > environment.yml
    ```



#### :warning: MAC M1
 For MAC M1 computers: only conda-forge has compiled the packages for silicon chips, we recommend you install miniconda under emulation or use docker containers.


## Set up Conda and Mamba on a AWS instance

Start a new instance of a 64-bit Linux machine (Linux x86_64) with at least 8 gb of memory.

Once connected to the instance, install Conda via Miniconda with the following code:

```
wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh -O ~/miniconda.sh
bash miniconda.sh
```

Log out of the instance and log back in to restart Conda. Then, install Mamba using Conda with:

```
conda install mamba -n base -c conda-forge
```
### Use Conda to reproducibly install and run ```netzoor``` on an AWS instance

Create an environment file using a text editor of your choice (you may need to install this on the AMI). Call this file 
```netzoo_env.yml``` and include in it:

```
name: netzoo_env
channels:
  - netzoo
  - conda-forge
  - defaults
  - bioconda
dependencies:
  - pip=21.3.1=pyhd8ed1ab_0
  - python=3.10.0=h62f1059_3_cpython
  - r-base=4.1.1=hde4fec0_2
  - r-essentials=4.1=r41hd8ed1ab_2002
  - readline=8.1=h27cfd23_0
  - r-netzoor
```

Use Mamba to create a Conda environment from the ```.yml``` file:

```
mamba env create -f netzoo_env.yml
```

Finally, activate the Conda environment:

```
conda activate netzoo_env
```

Now you should be able to successfully use ```netzoor``` on your AMI.

## Example environments


## Frequently Asked Questions

### Conda is slow and error logs are difficult to understand

We recommend using [MAMBA](https://mamba.readthedocs.io/en/latest/) as a faster alternative on top of conda. The usage is almost equivalent to conda
```
> conda install -c conda-forge mamba

> conda activate environment-name
> mamba install bqplot  
> mamba install "matplotlib>=3.5.0" cartopy  # now you installed matplotlib with version>=3.5.0 and default version of cartopy

> conda deactivate
```
