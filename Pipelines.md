Workflow management software are tools that:
- set up an entire pipeline of commands (index genome -> align reads -> differential expression -> GSEA )
- automatically manage multiple inputs, i.e. repeat the same analysis on different data
- natively interact with any workstation just by setting the right configuration (your laptop, a cluster, AWS)
- run analyses in conda environments or docker containers

Below we present how we can setup a Nextflow pipeline (or workflow) and the advantages of using it to organise your comp bio analyses.

Use the cookiecutter to create a new template for your project and test nextflow.

## Getting started


First, Nextflow has a very comprehensive [documentation](https://www.nextflow.io/docs/latest/index.html) page, which is a great page to start your journey from. Before starting, learn how to install it, familiarize with the groovy syntax, understand the basic components of a workflow (processes, parameters...)

Also, if you learn better by examples, you can check out the huge [nf-core](https://nf-co.re/) project, that gathers hundreds of workflows (many of which are bio-based), that you can directly run on your data just by specifying a configuration file.

### The basic workflow structure

The [cookiecutter](https://github.com/violafanfani/cookiecutter-workflow-nextflow) build a nextflow workflow basic folder, with all the basic files and folders you need. 

├── bin
|   ├── analysis.py 
    └── plot.py

├── modules
    └── post.nf
├── conf
|   ├── base.config
|   ├── ci.config
|   ├── sge.config
|   ├── test.config
|   └── workstation.config
├── containers
    ├── env.base.config
    ├── env.dev.config
    └── Dockerfile
├── main.nf
├── nextflow.config
└── testdata

#### `main.nf` and `modules`

Here is the main workflow file, here you should usually specify the workflow steps, and the input and output parameters. However, you can specify processes and workflows in any `.nf` file and then link them between each other. Within the modules folder you can create other `.nf` files where you write specific processes and workflows. For instance, image you have a subroutine called `figure-workflow` that given a csv plots plots a scatter and a line plot. You can specify all the steps of `figure-workflow` inside a module/figures.nf file and the add them to the main workflow by calling the subroutine in the main file.


Also, after creating your own folder (my-workflow-nf for example) you can just run 
```{shell}
nextflow -
```




