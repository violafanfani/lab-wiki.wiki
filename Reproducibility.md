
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

    :link: :airplane: Check out the  [[Pipelines|Pipelines]] page for the details.

