Workflow management software are tools that:
- set up an entire pipeline of commands (index genome -> align reads -> differential expression -> GSEA )
- automatically manage multiple inputs, i.e. repeat the same analysis on different data
- natively interact with any workstation just by setting the right configuration (your laptop, a cluster, AWS)
- run analyses in conda environments or docker containers

Below we present how we can setup a Nextflow pipeline (or workflow) and the advantages of using it to organise your comp bio analyses.

Use the cookiecutter to create a new template for your project and test nextflow.

## Getting started

