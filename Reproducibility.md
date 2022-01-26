
A project is constituted of data and code. Here you will find tools and organization patterns that help keeping consistent and traceable structure and behavior of a project. 

## Conda

Conda provides 'package, dependency and environment management for any language'. Conda allows to install code onto your laptop (most of science software, including python , R and bioconductor packages is hosted by conda). Most importantly conda allows to create separate environments where software can be installed and run independently from the the other environments. Using conda environments prevents (or mitigates) clashes between incompatible package versions, 
generates self-contained and reproducible environments that ensure consistent analysis results, allows to quickly set up the same configuration on multiple machines in a matter of minutes. 

We recommend you install conda and keep self-contained environments for each project.

Check this [conda](./Conda.md) page for the usage.

## Cookiecutter

We can use [__cookiecutter__](https://cookiecutter.readthedocs.io/en/latest/), which is a simple tool that allows to generate folders with a fixed structure, to maintain a consistent structure to all the projects.

Check the docs on how to install it, however you can use conda
```
> conda install -c conda-forge cookiecutter
```

### Usage

A cookiecutter is a template project (often hosted on github) that specifies the subfolder structure, the standard files, the configurations of a project. When running cookiecutter, the configurator will ask some questions (project name, author, email...) that allow to personalize the project folders and files.

For instance by running the command below you will create a python package skeleton structure, inside which you will find all the folders and files necessary for the development and release of a python package:
```
> cookiecutter gh:audreyr/cookiecutter-pypackage
```

### Lab cookiecutters

We have created cookiecutters that generate project folders with the structure and configuration files necessary to keep the projects organized and reproducible. In the next section you will find the description of these cookiecutters:

- Data cookiecutter
- Project cookiecutter
- Workflow

:warning: Before using the lab cookiecutters, please install gh and login into it. This will allow cookiecutter to directly create the github repo.

1. Install gh and follow instructions on the terminal to add it 
```{shell}
brew install gh 
```

2. Autenticate in your github account
```{shell}
gh auth login
```

## Science projects

For each project, that we can think of as the set of analysis we do for a paper, we usually have:
1. __Data__: raw, processed data, results
2. __Spare bits of code__: exploratory analyses, notebooks, final figures adapted for a journal...
3. __Documentation__: reports, logbooks, changelogs...
4. __Method code__: e.g. a new animal for the zoo
5. __Analysis code__: all the steps from preprocessing to final visualization that make up the analysis workflows of the project.


As a general rule the data is kept in long term storage solutions (S3), while all the code an text is version controlled on github. 

- **[1,2,3]** **Project structure**. We propose that you organise you project (the data and general code and reports) according to a fixed and recurrent structure. This will make easier to find and reuse your work for you, your collaborators, and the people who try to reproduce it. To streamline this process we have created a cookiecutter that allows to quickly setup a new project folder that automatically syncs the code with github.

    :link: :airplane: Check out the  [[Science project workflow|Science-project-workflow]] page for the details.

- **[4]** **Method implementation**. Often, the ultimate goal of a project is to  contribute to the zoo with a novel animal. Each animal implements the core method that is being developed. Check out the contribution page on the netzoo website. 

- **[5]** **Workflow management systems** such as [nextflow](https://www.nextflow.io/) and [snakemake](https://snakemake.readthedocs.io/en/stable/) allow to build robust analysis pipelines. 

- **[5]** Each project consists of many analysis steps, from preprocessing, to core methods to postprocessing and characterization of the results. Workflow management tools (nextflow or snakemake) allow to define a processing pipeline that includes all the steps of the analysis and allows reproducibility in one click. We have created a nextflow cookiecutter, that sets up all the folders and basic configurations needed to run a workflow.

    :link: :airplane: Check out the [[Pipelines|Pipelines]] page for more details. 

    To streamline this process we have created a cookiecutter that allows to quickly setup a nextflow pipeline.

    :link: :airplane: Check out the  [[Nextflow|Nextflow-pipelines]] page for the details.

## Typical workflow








<!-- 

## Project organization (1,2,3)

We were inspired by the [cookiecutter for data science](https://drivendata.github.io/cookiecutter-data-science/)
organization. 

The core project structure should follow the structure below. You can create your own project (project-<name>) by running the project cookiecutter.

```
> cookiecutter https://github.com/violafanfani/cookiecutter-project-data.git
```

While creating the folder, cookiecutter will initialize the project as a git repo and will create a github repo at the organization you specify in the cookiecutter. 
For instance, I can create a cookiecutter named `network pseudotime`, generated by the username `violafanfani` and in the organization `violafanfani`. This will generate a git repo
named project-network-pseudotime (the slug) and will create the github repo with the same name hosted by  `violafanfani`.

### Structure

```
.
├── LICENSE
├── README.md
├── config
├── data
│   ├── external
│   ├── interim
│   ├── processed
│   └── raw
├── results
├── notebooks
├── reports
│   └── figures
└── src
    ├── preprocessing
    ├── postprocessing
    └── visualization
```

Subfolders: 
- config: all configuration files, this is useful when running nextflow/snakemake workflows
- data: all the data goes here (and then is kept inside S3).
    
   :stop_sign: :speech_balloon: It is recommended you use the MANIFEST.md file to keep track of all the files (date and source for downloads).

   :stop_sign: :speech_balloon: Apart from external downloads, keep naming consistent and easy. We recommend you use scores or underscores, do not use weird symbols, no capital letters, **NO SPACES**.  
   Example 1: 'Analysis of Breast cancer' -> 'analysis-breast-cancer'  
   Example 2: analysis_2_vf -> batch-20220110. 

   - external: reference files and external downloads (annotations, genomes...)
   - interim: intermediate stages, preprocessed data...
   - processed: analysed data, this can also be organized in subfolders like batches of analysis
   - raw: raw data, could be sequencing reads, expression data...

- results: result folder, put here only the final results of the analysis, those that could go in the paper/presentation. A nice way to organize this would be to create batch folders for each analysis run, inside which you can separate tables and figures  
  ```
  ├── results
    ├── yeast-cycle-20220110
        ├── tables
        └── figures
    ├── yeast-cycle-20220112
        ├── tables
        └── figures
    └── breast-tumor-20220115
    ```

- notebooks: jupyter notebooks for exploratory data analysis, final plots of the paper, examples... .Keep track of the conda environment inside the .yml file.

- reports: it is important to keep track of the changes, partial and final results (and maybe errors) of the project. 
You can keep a logbook-like documentation here. 

- src: should contain the project code. If you are using a workflow management software (see below) you can use this folder to keep the spare bits of code, for example the preprocessing or final figure code.



## Method code (4)

You are invited to contribute to the zoo with a novel animal. Check out the contribution page on the netzoo website. 


## Analysis code (5)

 -->
