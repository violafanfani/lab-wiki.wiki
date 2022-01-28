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


```
.
├── bin
│   ├── fit.py
│   └── plot.r
├── conf
│   ├── base.config
│   ├── ci.config
│   ├── sge.config
│   ├── test.config
│   └── workstation.config
├── containers
│   ├── Dockerfile
│   ├── env.base.python.yml
│   ├── env.base.r.yml
│   └── env.dev.yml
├── main.nf
├── modules
│   └── rsteps.nf
├── nextflow.config
├── readme.md
└── testdata
    └── mydata.txt
```

#### Define the workflow steps: `main.nf` and `modules`

Here is the main workflow file, here you should usually specify the workflow steps, and the input and output parameters. However, you can specify processes and workflows in any `.nf` file and then link them between each other. Within the modules folder you can create other `.nf` files where you write specific processes and workflows. 

In the base workflow we already provide an example of how to import processes from `rsteps.nf`


#### Custom scripts management

Custom code needed by the pipeline should be added to the `bin` directory; the
code in this directory is automatically added to `$PATH` when running the
pipeline, which makes custom scripts easily portable and accessible. 

We provide two different test workflows, one with python and one with R. You will 
find the respective example py and R files in the `bin` directory.

For python we recommend the use of click, which is a package for easily define argument parsing.


#### Software management

Third-party software is managed by `conda` and specified in a `env*.yml`
file; keep the `yml` file updated and specify the version of each software you
are using. 

In principle, you can run the worflow from a conda environment and it should run 
with no issued. 

However, to ensure reproducibility and running experiments on local machines and HPC
clusters with no hiccups (hopefully), it is strongly recommended to build a Docker image. The bundled
`Dockerfile` can be used to build an image with the software specified in your
`env.base*.yml` file. 

You can build the docker locally:
```{bash}
docker build . -f containers/Dockerfile -t <myworkflow-nf>:latest
```
This will build a docker container locally, with the name of the workflow, 
that can be used to run the pipeline with `-profile docker` as an option. 
If you read the Dockerfile you will see that we specify a CONDA_FILE argument, 
that is the name of the conda environment that you want to use to build the docker. 
We provide one base environment for the python testing (`env.base.python.yml`) 
and one for R (`env.base.r.yml`). You can build one or the other by specifying it in the command options:

```{bash}
docker build . -f containers/Dockerfile -t <myworkflow-nf>:latest --build-arg CONDA_FILE=containers/env.base.python.yml --no-cache 
```

Check the `nextflow.config` and `profile:docker` for the name of the expected image, 
otherwise you can run the workflow with a local image by running:

```{bash}
nextflow run main.nf -profile test -with-docker  <myworkflow-nf>:latest
```


#### Testing

It is important to build workflows that can be automatically tested; thus, you
will have to add small test data into the `testdata` directory, and modify the
`conf/test.config` configuration file to specify any parameter needed for your
workflow to run. 

See the auto-generated pipeline for an example.
To show examples for both **Python** and **R** you will see that the 
test pipeline uses a parameter (params.pipeline) that can be set to either 
python (by default) or R, in which case the test will run the code of plot.r. 

:warning: to run the R pipeline, build the env.base.r.yml environment. 



