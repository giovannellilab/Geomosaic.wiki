
__GEOMOSAIC__ is a flexible metagenomic pipeline combining biological and geochemical data to outline biosphere-geosphere interactions.

# Table of Contents
1. [Introduction](#introduction)
    - [GeoMosaic Graph Structure](#geomosaic-graph-structure)
    - [Integrated modules](#integrated-modules)
    - [Modules that still have to be integrated ](#modules-that-still-have-to-be-integrated )
3. [Installation](#installation)
4. [Commands](#commands)
    - [`geomosaic setup`](#geomosaic-setup)
        - [`Example usage`](#example-usage-geomosaic-setup)
    - [`geomosaic workflow`](#geomosaic-workflow)
        - [`Example usage`](#example-usage-geomosaic-workflow)
    - [`geomosaic unit`](#geomosaic-unit)
        - [`Example usage`](#example-usage-geomosaic-unit)
5. [Run the GeoMosaic created pipeline](#run-the-geomosaic-created-pipeline)


# Introduction


Metagenomics workflows can exploit three different streams of analysis: read-based, assembly-based, binning-based. Read-based and/or assembly-based analysis are often neglected in favour of assembly-driven inferences on the basis of their different reliability. However, the filtering steps involved to move from reads to bins progressively reduce the potential amount of information, and thus the meaningful data available. Geomosaic enables annotation to be performed on the three streams of analysis, without any concern about integrating the various programmes and packages required. This approach maximizes the output of information gathered from raw data. 
Even so, Gemosaic flexibility allows the user to complitely customize the analysis by choosing any stream of analysis, and to further tailor it with modules and packages. Thus, Geomosaic workflow is sewed on the user purposes.

## GeoMosaic Graph Structure

The base graph structure is made up of three main analyses that have to be taken into account when choosing the desired workflow:

| Stream | Module | Depends on |
|-------|------|--------|
| `Read-based`| Pre-processing | - |
| `Assembly-based`| Assembly | Pre-processing |
| `Binning-based`| Binning | Assembly, Pre-processing|

In fact, these dependencies can not be overlooked when generating the workflow with Geomosaic. For instance, ignoring the `Assembly` module hinders the execution of the `Binning` module exactly because of the dependency-based structure.

The full tree of dependencies among all modules is shown here.

![modules_DAG](https://github.com/giovannellilab/GeoMosaic/assets/51702484/9323d0b3-073f-4836-b8bd-373f7d0e9c1f)


## Integrated modules

To summarize, the dependency tree has to be considered when ignoring specific modules, as they may inadvertently block other modules in the current or the next stream.

__Read-based__:
- Pre-processing
    - fastp
    - trimmomatic
    - trim-galore
- Functional annotation
    - mi-faser 
    - mi-faser (with custom database)
- Taxonomic annotation
    - Kaiju
    - metaphlan

__Assembly-based__:
- Assembly
    - metaSpades
    - megahit
- Assembly Qualitìy Check
    - quast
- Assembly Read-mapping
    - BBmap
- ORF prediction
    - prodigal
- Gene Coverage
    - HMM_cov

__Binning-based__:
- Binning
    - Multi-binners (CONCOCT + MAXBIN2 + METABAT2)
- Binning de-replication
    - DAS Tool
- Binning Quality Assessment
    - CheckM
- MAGs Retrieval
    - MAGs
- MAGs ORF prediction
    - Prodigal
- MAGs Taxonomic Annotation
    - GTDBTK
- MAGs Functional Annotation
    - DRAM


### Modules that still have to be integrated 
The following modules will be part of Geomosaic very soon. Some of them have already been tested and only need to be uploaded on the repository with the latest integrations.

__Read-based__:
- Functional annotation
    - mi-faser (with custom database)

__Assembly-based__:
- Functional Annotation:
    - ... Coming soon
- Taxonomic Annotation
    - ... Coming soon
- Domain Annotation
    - reCOGnizer (Coming soon)

__Binning-based__:
- MAGs Functional Annotation
    - KOfam Scan (Coming soon)
- MAGs Domain annotation
    - reCOGnizer (Coming soon)
- MAGs Quantification
    - ... Coming soon



# Installation

## Step 1
Clone the repository
```
git clone https://github.com/giovannellilab/GeoMosaic.git

cd GeoMosaic
```

## Step 2
Install packages and modules

It is recommended to use mamba instead of conda (much faster!).
```
conda env create -f geomosaic_env.yaml
```

or

(Recommended)

```
mamba env create -f geomosaic_env.yaml
```

Now the geomosaic environment can be activated
```
conda activate geomosaic
```

## Step 3
Install the geomosaic package in the python environment

```
pip install .
```

# Commands

Geomosaic pipeline has three main commands:
- _setup_
    - It creates the Geomosaic working directory and the relative sample folders based on the provided sample table, together with a Geomosaic config file (whose default name is: `gmsetup.yaml`)
- _workflow_
    - It allows the user to choose the modules and the relative packages to be used. Based on these choices, the command generates a Snakefile with the selected modules, a config file for snakemake, and a graph image to show the created workflow; the mentoned files are created in the Geomosaic directory.
- _unit_
    - (still in progress) It enables the selection of a module the user wants to execute with an alternative package. The command generates another Snakefile and a config file with the chosen module, both in the Geomosaic directory.

```
$ geomosaic -h
```

```
usage: geomosaic [-h] {setup,workflow,unit} ...

GeoMosaic: A flexible metagenomic pipeline combining read-based, assemblies and MAGs with downstream analysis

options:
  -h, --help            show this help message and exit

commands:
  {setup,workflow,unit}
    setup               It creates the geomosaic working directory and the relative samples
                        folders based on the provided sample table
    workflow            It allows to choose the desired modules and the relative packages. 
                        Based on you choices, the command will create a 
                        Snakefile (in the geomosaic directory) with the 
                        chosen modules, the config file for snakemake, and a 
                        graph image to show the created workflow
    unit                It allows to choose and run just one module to execute an alternative 
                        package for that module. The command create another Snakefile a config file 
                        (both in the geomosaic directory) with the chosen module
```


## `geomosaic setup`

This commands should be the first one to be executed as it sets up the Geomosaic working directory with the corresponding folder and sample names.

``` 
geomosaic setup -h
```

``` 
usage: geomosaic setup -d DIRECTORY -t SAMPLE_TABLE [-s SETUP_FILE] [-w WORKING_DIR] [-n PROJECT_NAME] [--skip_wdir_checks] [--nocopy] [-h]

Required Arguments:
  -d DIRECTORY, --directory DIRECTORY
                        Path to the directory that contains raw reads (fastq.gz files) (default: None)
  -t SAMPLE_TABLE, --sample_table SAMPLE_TABLE
                        Path to the user sample table (default: None)

Optional Arguments:
  -s SETUP_FILE, --setup_file SETUP_FILE
                        Output name for the Geomosaic setup file (yaml extension). 
                        This file is required for the < geomosaic workflow > command. 
                        (default: gmsetup.yaml)
  -w WORKING_DIR, --working_dir WORKING_DIR
                        Path for Geomosaic to create its working directory (default: geomosaic)
  -n PROJECT_NAME, --project_name PROJECT_NAME
                        Name of the project (no-space) (default: GeoMosaic_Workflow)
  --skip_wdir_checks
  --nocopy              Suggested flag if the provided raw reads directory is a
                        backup of the original files. In this case, Geomosaic creates
                        only a symbolic link of the raw reads to its working directory. 
                        Note: This flag cannot be used if there are multiple files for each R1 and
                        R2 sample reads, as Geomosaic will 'cat' them to a single file. (default: False)

Help Arguments:
  -h, --help            Show this help message and exit

```

`setup` command has two required arguments:
- (`-t`) the __sample table__ including all names of the reads files and the desired sample names. It is expected to provide a table with three columns having the following headers: `r1`, `r2`, `sample`. For instance:

| r1 | r2 | sample |
| ---- | ----| ----|
| S1_L001_R1_fastq.gz |  S1_L001_R2_fastq.gz | sample1|
| S1_L002_R1_fastq.gz |  S1_L002_R2_fastq.gz | sample1|
| S2_L001_R1_fastq.gz |  S2_L001_R2_fastq.gz | sample2|
| S2_L002_R1_fastq.gz |  S2_L002_R2_fastq.gz | sample2|
| S3_L001_R1_fastq.gz |  S3_L001_R2_fastq.gz | sample3|
| ... |  ... | ... |

__`NOTE 1: Sample name with no spaces`__: the values on the `sample` column should __*not*__ present any space as it increases the folder organization complexity. However, Geomosaic will perform a check (assertion) and possibly print an Error message describing the line that containes the space.

__`NOTE 2: Different line with the same sample name are allowed`__: the sequencing data are often splitted for a single sample. In this case, is it quite common to `cat` them all in one file; this is performed for both R1 (read R1) and R2 (read R2). Geomosaic accepts allows the same sample name in multiple lines of the provided table, as it will `cat` all the reads R1 in one file R1 and all the reads R2 in one file R2. This case is also presented in the example table above (line 2,3 and 3, 4).

In the `NOTE 2 scenario`, Geomosaic will perform a `group by` of R1 and R2 files based on the `sample` column to then use the `cat` command. For instance, by performing a groupy by on the provided example table, the following files are obtained:

>| r1 | r2 | sample |
>| ---- | ----| ----|
>| [S1_L001_R1.fastq.gz, S1_L002_R1.fastq.gz] |  [S1_L001_R2.fastq.gz, S1_L002_R2.fastq.gz] | sample1|
>| [S2_L001_R1.fastq.gz, S2_L002_R1.fastq.gz] |  [S2_L001_R2.fastq.gz, S2_L002_R2.fastq.gz] | sample2|
>| [S3_L001_R1.fastq.gz, ... ]|  [S3_L001_R2.fastq.gz, ...] | sample3|
>| ... |  ... | ... |


- (`-d`) the __directory__ containing all raw reads. The name of the listed files has to match the ones provided in the tabular table.


The `setup` command has various optional arguments:
- (`-s`) The output name for the setup file of Geomosaic. Default: `gmsetup.yaml` (in the current directory).
- (`-w`) Path to create the working directory in. Default: `geomosaic` folder created in the current directory.
- (`-n`) A project name can be specified with this parameter. It is recommended to use a name without any space.
- (`--skip_wdir_checks`)  ...implementation is still under evaluation
- (`--nocopy`) This parameter can be useful if the directory specified in the argument `-d` already contains a backup of the original files.

__`NOTE 3: --nocopy parameter not allowed in NOTE 2 scenario`__: due to the need to `cat` all sample sequencing reads in one file, the `--nocopy` parameter is not allowed as it creates a symbolic link of the original sequencing file to the Geomosaic working directory. Indeed, `--nocopy` parameter can be used when there is a couple of file (R1 and R2) per sample.


### Example usage `geomosaic setup`
Assuming my sequencing reads are in the folder termed `sequencing_mg_expedition2023` and my tabular file is called `sample_table_expedition2023.tsv`,
the `setup` command can be executed as follows

``` 
geomosaic setup -d sequencing_mg_expedition2023 -t sample_table_expedition2023.tsv
```

or providing optional parameters to add further information
``` 
geomosaic setup -d sequencing_mg_expedition2023 \
                -t sample_table_expedition2023.tsv \
                -s gmsetup_exp2023.yaml \
                -w ./geomosaic_exp2023 \
                -n Geomosaic_EXP2023
```

## `geomosaic workflow`

After having successfully executed the `setup` command, Geomosaic is ready to create your desired workflow.

```
geomosaic workflow -h
```

```
usage: geomosaic workflow -s SETUP_FILE [-p] [-m MODULE] [-h]

Required Arguments:
  -s SETUP_FILE, --setup_file SETUP_FILE
                        Geomosaic setup file created from the 'geomosaic setup ...' command.

Optional Arguments:
  -p, --pipeline        Execute the default pipeline of geomosaic.
  -m MODULE, --module_start MODULE
                        Module where to start creating the workflow (Default: pre_processing)

Available Modules:
  
  - pre_processing - Module: Pre processing with quality check
  - func_classification_rb - Module: Functional classification [Read-based]
  - tax_classification_rb - Module: Taxonomic classification [Read-based]
  - assembly - Module: Assembly
  - assembly_qc - Module: Assembly evaluation with metrics
  - binning - Module: Binning
  - binning_derep - Module: Binning Deeplication
  - binning_qa - Module: Binning Quality Evaluation
  - assembly_qc_readmapping - Module: Assembly evaluation by read mapping
  - gene_coverage - Module: tracking coverage for genes of interest through HMM models
  - orf_prediction - Module: perform ORF prediction
  - domain_annotation - Module: Domain annotation on Assembly
  - mags_retrieval - Module: get MAGs based on Contamination and Completeness threshold
  - mags_func_annotation - Module: Perform annotation of filtered MAGs
  - mags_tax_annotation - Module: Perform taxonomic annotation of filtered MAGs
  - mags_orf_prediction - Module: perform ORF prediction for each retrieved MAG
  - mags_domain_annotation - Module: perform domain-based annotation for each retrieved MAG

Help Arguments:
  -h, --help            show this help message and exit
```

This command has both a required and an optional argument:

- (`-s`) (REQUIRED) Specifiy the name of the Geomosaic config file, obtained with the `setup` command.
- (`-p`) (OPTIONAL) With this flag, a default pipeline can be executed (... work in progress). In this case, the `workflow` command does not lallow the user to choose the modules and the corresponding packages, and it rathers runs a built-in workflow.
- (`-m`) (OPTIONAL) Module where to start creating the workflow (Default: pre_processing)

### Example usage `geomosaic workflow`

By executing this command, Geomosaic starts loading the provided config file, and then it asks for the desired package to be used for each module.
It is important to considered the above mentioned dependencies among the modules:

![workflow_empty](https://github.com/giovannellilab/GeoMosaic/assets/51702484/974e32e0-3a85-44c7-832e-9963f1b88070)



```
geomosaic workflow -s gmsetup_exp2023.yaml
```

```
GeoMosaic Process: Loading variables from GeoMosaic setup file... OK

Module: Pre processing with quality check
0) -- Ignore this module (and all successors) --
1) fastp
2) Trim-Galore
3) Trimmomatic
1
```
<img width="600" alt="fastp" src="https://github.com/giovannellilab/GeoMosaic/assets/51702484/342e29a6-5e7d-47ff-b945-a790e244da11">


As it is shown, geomosaic will ask for each module the desired package, waiting for the user input.

this input must be a integer value corresponding to the choice. Typing `0` will ignore the module and all the next modules that depends on it. In this case, `fastp` was chosen by typing `1`.

```
Module: Functional classification [Read-based]
0) -- Ignore this module (and all those that follow) --
1) mi-faser
0

Module: Taxonomic classification [Read-based]
0) -- Ignore this module (and all those that follow) --
1) Kaiju
2) MetaPhlAn
0

```

<img width="600" alt="no_annotation_readbased" src="https://github.com/giovannellilab/GeoMosaic/assets/51702484/d3158f3e-55e7-40d8-9464-225f56e95415">


```
Module: Assembly
0) -- Ignore this module (and all those that follow) --
1) MetaSpades
2) MegaHit
1

```

<img width="600" alt="assembly" src="https://github.com/giovannellilab/GeoMosaic/assets/51702484/74cfe0c4-149e-4458-8739-b3a7d3ffb639">


```
Module: Assembly evaluation with metrics
0) -- Ignore this module (and all those that follow) --
1) Quast
0

Module: Assembly evaluation by read mapping
0) -- Ignore this module (and all those that follow) --
1) BBMap
1

```

<img width="600" alt="assembly_qc_readmapping" src="https://github.com/giovannellilab/GeoMosaic/assets/51702484/1f8fe663-ba02-45d6-b0f3-17c8b7ffb3c2">


```
Module: perform ORF prediction
0) -- Ignore this module (and all those that follow) --
1) Prodigal
0

```

<img width="600" alt="no_orfprediction_genecoverage" src="https://github.com/giovannellilab/GeoMosaic/assets/51702484/abc0a773-0605-42e1-b561-6925cf89be84">


__*IMPORTANT*__: In case the module `orf_prediction` is ignored, the module `gene_coverage` is skipped as it depends upon `orf_prediction`.


At this point Geomosaic continues asking for modules

```
Module: Binning
0) -- Ignore this module (and all those that follow) --
1) MaxBin2 + MetaBat2 + Concoct
1

Module: Binning De-replication
0) -- Ignore this module (and all those that follow) --
1) DAS_tool
1

Module: Binning Quality Evaluation
0) -- Ignore this module (and all those that follow) --
1) CheckM
1

Module: get MAGs based on Contamination and Completeness thresholds
0) -- Ignore this module (and all those that follow) --
1) MAGs HQ
1

Module: Perform annotation of filtered MAGs
0) -- Ignore this module (and all those that follow) --
1) DRAM on MAGs
1

Module: Perform taxonomic annotation of filtered MAGs
0) -- Ignore this module (and all those that follow) --
1) GTDBTK on MAGs
1

Module: perform ORF prediction for each retrieved MAG
0) -- Ignore this module (and all those that follow) --
1) Prodigal on MAGs
0

```

<img width="600" alt="no_mags_orf_prediction" src="https://github.com/giovannellilab/GeoMosaic/assets/51702484/d433521c-4017-465d-a61c-b7ae9970d4c6">


After having chosen all desired modules, Geomosaic asks for values for additional parameters. For instance, in the workflow described above the module `MAGs Retrieval` was chosen. Since it regards the retrieval of high quality MAGs based on the contamination and completness, Geomosaic asks the user additional parameters.

```
[Additional Parameter to retrieve HQ MAGs] Description: COMPLETENESS parameters to filter retrieved bins
Required parameter: integer value - Suggested value: 90: 
90

[Additional Parameter to retrieve HQ MAGs] Description: CONTAMINATION parameters to filter retrieved bins
Required parameter: integer value - Suggested value: 10: 
10

Building DAG of jobs...
```

Suggested values have been inserted.

In the last step, Geomosaic generates three files in its working directory:
- the Snakefile with the rules for each chosen module, ready to run the metagenomic pipeline for all samples;
- the config file for snakemake execution (which is different from the config file generated by `geomosaic setup`);
- an image file showing the snakemake execution order.


## `geomosaic unit`
It allows to choose and run just one module to execute an alternative package for that module. The command creates additional Snakefile and config file for the chosen modules in the geomosaic directory.

```
geomosaic unit -h
```

```
usage: geomosaic unit -s SETUP_FILE -m MODULE [-h]

Required Arguments:
  -s SETUP_FILE, --setup_file SETUP_FILE
                        Geomosaic setup file created from the 'geomosaic setup ...' command.
  -m MODULE, --module MODULE
                        Modules to execute.

Available Modules:
  
  - pre_processing - Module: Pre processing with quality check
  - func_classification_rb - Module: Functional classification [Read-based]
  - tax_classification_rb - Module: Taxonomic classification [Read-based]
  - assembly - Module: Assembly
  - assembly_qc - Module: Assembly evaluation with metrics
  - binning - Module: Binning
  - binning_derep - Module: Binning Deeplication
  - binning_qa - Module: Binning Quality Evaluation
  - assembly_qc_readmapping - Module: Assembly evaluation by read mapping
  - gene_coverage - Module: tracking coverage for genes of interest through HMM models
  - orf_prediction - Module: perform ORF prediction
  - domain_annotation - Module: Domain annotation on Assembly
  - mags_retrieval - Module: get MAGs based on Contamination and Completeness threshold
  - mags_func_annotation - Module: Perform annotation of filtered MAGs
  - mags_tax_annotation - Module: Perform taxonomic annotation of filtered MAGs
  - mags_orf_prediction - Module: perform ORF prediction for each retrieved MAG
  - mags_domain_annotation - Module: perform domain-based annotation for each retrieved MAG

Help Arguments:
  -h, --help            show this help message and exit
```

This command has two required arguments:

- (`-s`) (REQUIRED) Specifiy the name of the Geomosaic config file, obtained with the `setup` command.
- (`-m`) (OPTIONAL) Module where to start creating the workflow (Default: pre_processing)

### Example usage `geomosaic unit`
```
geomosaic unit -s gmsetup_exp2023.yaml -m assembly
```
After executing this command, geomosaic will ask you for the desired package and then for the dependencies that have been run (which is not executed)
```
GeoMosaic Process: Loading variables from GeoMosaic setup file... 
--> OK <--

Module: Assembly
0) -- Ignore this module (and all successors) --
1) MetaSpades
2) MegaHit
1
GeoMosaic Note: It is assumed also that those modules dependencies have already been run with GeoMosaic
GeoMosaic Note: 'assembly' depends on the following modules:
	- pre_processing

Now you need to specify the package/s that you used for those dependencies.

Module: Pre processing with quality check
0) -- Ignore this module (and all successors) --
1) fastp
2) Trim-Galore
3) Trimmomatic
1
Building DAG of jobs...
```



# Run the GeoMosaic created pipeline
___`This section is still in progress and under optimization process`___


Once the Snakefile(s) have been obtained, Geomosaic is ready to run the pipeline.

The internal command to perform this action is currently under development.

At the moment the pipeline can be executed with the following command, keeping in mind that two inputs are required:
- path to the created Snakefile
- number of cores: this value has to correspond to the total number of cores required to execute all samples. For instance, if there are 10 samples and the user wants to execute the created pipeline in 5 cores for each samples, the value to provide is 50 (__still in progress...__)
- specifying the use of conda for external packages environment

```
snakemake --cores 50 --use-conda -s ./geomosaic_exp2023/Snakefile.smk
```



