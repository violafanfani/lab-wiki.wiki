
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


## Science projects



For each project we usually have:
1. __Data__: raw, processed data, results
2. __Spare bits of code__: exploratory analyses, notebooks, final figures adapted for a journal...
3. __Documentation__: reports, logbooks, changelogs...
4. __Method code__: e.g. a new animal for the zoo
5. __Analysis code__: all the steps from preprocessing to final visualisation that make up the analysis workflows of the project.


As a general rule the data is kept in long term storage solutions (S3), while all the code an text is version controlled on github. 


## Data organization

Set up the folders and environments.

## Spare bits of code and documentation


## Manage a project

A 'project' usually involves data and code for all the analyses that are supposed to be published in a paper. 



## Resources


