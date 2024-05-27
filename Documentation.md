
__GEOMOSAIC__ is a flexible metagenomic pipeline combining biological and geochemical data to outline biosphere-geosphere interactions.

# Table of Contents
1. [Introduction](#introduction)
    - [Geomosaic Graph Structure](#geomosaic-graph-structure)
    - [Integrated modules](#integrated-modules)
    - [Modules that still have to be integrated ](#modules-that-still-have-to-be-integrated )
3. [Installation](#installation)
4. [Commands](#commands)
    - [`geomosaic setup`](#geomosaic-setup)
        - [Example usage](#example-usage-geomosaic-setup)
    - [`geomosaic workflow`](#geomosaic-workflow)
        - [Example usage](#example-usage-geomosaic-workflow)
    - [`geomosaic unit`](#geomosaic-unit)
        - [Example usage](#example-usage-geomosaic-unit)
    - [`geomosaic prerun`](#geomosaic-prerun)
        - [Example usage with SLURM Available](#example-usage-geomosaic-prerun-slurm-available)
        - [Example usage with GNU Parallel Available](#example-usage-geomosaic-prerun-gnu-parallel-available)
    - [`geomosaic gather`](#geomosaic-gather)
        - [Example usage](#example-usage-geomosaic-gather)


# Introduction


Current metagenomics workflows can exploit three different streams of analysis: read-based, assembly-based, and binning-based. Read-based and/or assembly-based analyses are often neglected in favor of binning-driven inferences on the basis of their different reliability and sensitivity. However, the filtering steps involved in moving from reads to bins progressively reduce the potential amount of information, and thus the meaningfulness of the data obtained. There was, therefore, the need to create a metagenomic workflow that would combine these three different streams of analysis. Geomosaic was created to fit this purpose. It enables annotations to be performed on the three streams of analysis, and specially devised for the easy integration of the various programs and packages required. This approach maximizes the output of information gathered from raw data. 
Even so, Gemosaic flexibility allows the user to completely customize the analysis by choosing any stream of analysis, and to further tailor it with modules and packages. Thus, the Geomosaic workflow is sewed for the user purposes.

[Back to index](#table-of-contents)

## Geomosaic Graph Structure

The base graph structure is made up of three main analyses that have to be taken into account when choosing the desired workflow:

| Stream | Module | Depends on |
|-------|------|--------|
| `Read-based`| Pre-processing | - |
| `Assembly-based`| Assembly | Pre-processing |
| `Binning-based`| Binning | Assembly, Pre-processing|

In fact, these dependencies can not be overlooked when generating the workflow with Geomosaic. For instance, ignoring the `Assembly` module hinders the execution of the `Binning` module exactly because of the dependency-based structure.

The full tree of dependencies among all modules is shown here.

![modules_DAG](images/modules_DAG.png)

[Back to index](#table-of-contents)

## Integrated modules

To summarise, the dependency tree has to be considered when ignoring specific modules, as they may inadvertently block other modules in the current or the next stream of analysis.

<table>
    <thead>
        <tr>
            <th>Stream-level</th>
            <th>Modules</th>
            <th>Packages</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=7>Read-based</td>
            <td rowspan=3>Pre-processing</td>
            <td>fastp</td>
        </tr>
        <tr>
            <td>trimgalore</td>
        </tr>
        <tr>
            <td>trimmomatic</td>
        </tr>
        <tr>
            <td rowspan=1>Reads QC</td>
            <td>fastqc + reads count</td>
        </tr>
        <tr>
            <td rowspan=1>Functional Annotation</td>
            <td>mi-faser</td>
        </tr>
        <tr>
            <td rowspan=2>Taxonomic Annotation</td>
            <td>Kaiju</td>
        </tr>
        <tr>
            <td>MetaPhlAn</td>
        </tr>
        <tr>
            <td rowspan=14>Assembly-based</td>
            <td rowspan=2>Assembly</td>
            <td>metaSPAdes</td>
        </tr>
        <tr>
            <td>MEGAHIT</td>
        </tr>
        <tr>
            <td rowspan=1>Assembly Quality Check</td>
            <td>quast</td>
        </tr>
        <tr>
            <td rowspan=4>Read Mapping</td>
            <td>Bowtie2</td>
        </tr>
        <tr>
            <td>Bowtie2 - Output withou umapped reads</td>
        </tr>
        <tr>
            <td>BBMap</td>
        </tr>
        <tr>
            <td>BBMap - Output withou umapped reads</td>
        </tr>
        <tr>
            <td rowspan=1>Read Coverage</td>
            <td>CoverM (Contigs)</td>
        </tr>
        <tr>
            <td rowspan=1>Taxonomic Annotation</td>
            <td>Kraken 2</td>
        </tr>
        <tr>
            <td rowspan=1>ORF Prediction</td>
            <td>Prodigal</td>
        </tr>
        <tr>
            <td rowspan=1>Domain annotation</td>
            <td>reCOGnizer</td>
        </tr>
        <tr>
            <td rowspan=1>HMM Annotation</td>
            <td>HMMsearch</td>
        </tr>
        <tr>
            <td rowspan=2>Functional Annotation</td>
            <td>eggNOG-mapper</td>
        </tr>
        <tr>
            <td>KOfam Scan</td>
        </tr>
        <tr>
            <td rowspan=11>Binning-based</td>
            <td rowspan=1>Binning</td>
            <td>Multi-Binners (Metabat2 + MaxBin2 + SemiBin2)</td>
        </tr>
        <tr>
            <td rowspan=1>Binning De-replication</td>
            <td>DAS Tool</td>
        </tr>
        <tr>
            <td rowspan=1>Binning Quality Assessment</td>
            <td>CheckM</td>
        </tr>
        <tr>
            <td rowspan=1>MAGs Retrieval</td>
            <td>MAGs Retrieval</td>
        </tr>
        <tr>
            <td rowspan=1>MAGs Metabolism Annotation</td>
            <td>DRAM</td>
        </tr>
        <tr>
            <td rowspan=1>MAGs Taxonomic Annotation</td>
            <td>GTDB-Tk</td>
        </tr>
        <tr>
            <td rowspan=1>MAGs ORF Prediction</td>
            <td>Prodigal</td>
        </tr>
        <tr>
            <td rowspan=1>MAGs Domain Annotation</td>
            <td>reCOGnizer</td>
        </tr>
         <tr>
            <td rowspan=1>MAGs Functional Annotation</td>
            <td>KOfam Scans</td>
        </tr>
        <tr>
            <td rowspan=1>MAGs Coverage</td>
            <td>CoverM (Genome)</td>
        </tr>
        <tr>
            <td rowspan=1>MAGs HMM annotation</td>
            <td>HHMsearch</td>
        </tr>
    </tbody>
</table>


#### Modules that could be integrated in future
The following modules are under evaluation for future integration. 

__Read-based__:
- Functional annotation
    - mi-faser (with custom database)

__Assembly-based__:
- Functional Annotation:
    - Bakta
    - Prokka
- Taxonomic Annotation
    - cat/bat


However, if you know a module/package you would like to see integrated into Geomosaic, you can open an issue with all the information asking for this integration. At the moment, we accept only packages that can be installed from any Conda channel.

[Back to index](#table-of-contents)

# Installation
This installation methodology is temporary. 

__*We are planning to provide Geomosaic as conda package. Stay tuned.*__

## Step 1
Clone the repository
```
git clone https://github.com/giovannellilab/Geomosaic.git

cd Geomosaic
```

All these steps must be performed inside the folder of the cloned github repository.

## Step 2
Install packages and modules

It is recommended to use mamba instead of conda (much faster!).
```
conda env create -f environment.yaml
```

or

(Recommended)

```
mamba env create -f environment.yaml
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

[Back to index](#table-of-contents)

# Commands

Geomosaic pipeline has four main commands:
- _setup_
    - It creates the Geomosaic working directory and the relative sample folders based on the provided sample table, together with a Geomosaic config file (whose default name is: `gmsetup.yaml`)
- _workflow_
    - It allows the user to choose the modules and the relative packages to be used. Based on these choices, the command generates a Snakefile with the selected modules, a config file for snakemake, and a graph image to show the created workflow; the mentioned files are created in the Geomosaic directory.
- _unit_
    - It enables the selection of a module the user wants to execute with an alternative package. The command generates another Snakefile and a config file with the chosen module, both in the Geomosaic directory.
- _prerun_
    - This command allows you to install the required conda environments of your workflow/unit and (OPTIONAL) to create required scripts to execute Geomosaic on a cluster using SLURM
- _gather_
    - This command is useful to gather all the results obtained from your workflow and create tables and data that are ready to use for downstream analysis.

```
$ geomosaic --help
```

```
usage: geomosaic [-h] [-v] {setup,workflow,unit,prerun,gather} ...

Geomosaic: A flexible metagenomic pipeline combining read-based, assemblies and MAGs with downstream analysis

options:
  -h, --help            show this help message and exit
  -v, --version         show program's version number and exit

commands:
  {setup,workflow,unit,prerun,gather}
    setup               It creates the geomosaic working directory and the relative samples folders based on the provided sample table
    workflow            It allows to choose the desired modules and the relative packages. Based on you choices, the command will create a Snakefile (in the
                        geomosaic directory) with the chosen modules, the config file for snakemake, and a graph image to show the created workflow
    unit                It allows to choose and run just one module, for example to execute an alternative package for that module. The command create
                        another Snakefile a config file (both in the geomosaic directory) with the chosen module
    prerun              This command is usefull to install the required conda environments of your workflow/unit and create required scripts to execute
                        Geomosaic on a cluster using SLURM
    gather              This command is useful to gather all the results obtained from your workflow and create tables and data that are ready to use for
                        downstream analysis.
```

[Back to index](#table-of-contents)

## `geomosaic setup`

This commands should be the first one to be executed as it sets up the Geomosaic working directory with the corresponding folder and sample names.

```
geomosaic setup --help
```

```
usage: geomosaic setup -d DIRECTORY -t SAMPLE_TABLE [-s SETUP_FILE] [-c CONDAENV_GMFOLDER] [-e EXTERNALDB_GMFOLDER] [-f {tsv,csv,excel}] [-w WORKING_DIR]
                       [-n PROJECT_NAME] [--move_and_rename] [--skip_checks] [-h]

DESCRIPTION: It creates the geomosaic working directory and the relative samples folders based on the provided sample table

Required Arguments:
  -d DIRECTORY, --directory DIRECTORY
                        Path to the directory containing raw reads (fastq.gz files) (default: None)
  -t SAMPLE_TABLE, --sample_table SAMPLE_TABLE
                        Path to the user sample table (default: None)

Optional Arguments:
  -s SETUP_FILE, --setup_file SETUP_FILE
                        Output name for the geomosaic setup file (yaml extension). This file is necessary for the < geomosaic workflow > command. (default:
                        gmsetup.yaml)
  -c CONDAENV_GMFOLDER, --condaenv_gmfolder CONDAENV_GMFOLDER
                        This option allows to provide a path folder in which geomosaic is going to install all the conda environments of your workflow. This
                        option is very useful if you want to execute Geomosaic for different set of reads, as here you can provide the same folder and
                        prevent multiple installation of the same conda environments. (default: None)
  -e EXTERNALDB_GMFOLDER, --externaldb_gmfolder EXTERNALDB_GMFOLDER
                        This option allows to provide a path folder in which geomosaic is going to download all the external databases used by the packages
                        of your workflow. This option is very useful if you want to execute Geomosaic for different set of reads, as here you can provide
                        the same folder and prevent multiple donwload of the same external databases. (default: None)
  -f {tsv,csv,excel}, --format_table {tsv,csv,excel}
                        Format of the provided table. Allowed: tsv, csv, excel (default: tsv)
  -w WORKING_DIR, --working_dir WORKING_DIR
                        The Geomosaic working directory to create for its execution. Default: 'geomosaic' folder created in the current directory (default:
                        geomosaic)
  -n PROJECT_NAME, --project_name PROJECT_NAME
                        Name of the project. The first 8 Characters will be used for SLURM job name (default: Geomosaic_Workflow)
  --move_and_rename     Suggested flag if the provided raw reads directory is an already backup of the original files. In this case, geomosaic will create
                        only symbolic link of raw reads to its working directory. Note: This flag cannot be used if there are multiple files for each R1 and
                        R2 sample reads, as geomosaic will 'cat' them to a single file. (default: False)
  --skip_checks         If you are sure that every file is in its correct location and the sample names are filled correcyly, you can skip checks with this
                        flags. However we do not suggest to use it. (default: False)

Help Arguments:
  -h, --help            show this help message and exit

```

`setup` command has two required arguments:
- __REQUIRED__
    - (`-t`) the __sample table__ including all names of the reads files and the desired sample names. It is expected to provide a table with three columns having the following headers: `r1`, `r2`, `sample`. For instance:

        | r1 | r2 | sample |
        | ---- | ----| ----|
        | S1_L001_R1_fastq.gz |  S1_L001_R2_fastq.gz | sample1|
        | S1_L002_R1_fastq.gz |  S1_L002_R2_fastq.gz | sample1|
        | S2_L001_R1_fastq.gz |  S2_L001_R2_fastq.gz | sample2|
        | S2_L002_R1_fastq.gz |  S2_L002_R2_fastq.gz | sample2|
        | S3_L001_R1_fastq.gz |  S3_L001_R2_fastq.gz | sample3|
        | ... |  ... | ... |

        __`NOTE 1: Sample and reads name with no spaces`__: the values on the `sample` column (but also on the `r1` and `r2` columns) should __*not*__ present any space as it increases the folder organization complexity. However, Geomosaic will perform a check (assertion) and possibly print an Error message describing the line that containes the space.

        __`NOTE 2: Different lines with the same sample name are allowed`__: sequencing data are often splitted for a single sample. In this case, is it quite common to `cat` them all in one file; this is performed for both R1 (read R1) and R2 (read R2). Geomosaic allows the same sample name in multiple lines of the provided table, as it will `cat` all the reads R1 in one file R1 and all the reads R2 in one file R2. This case is also presented in the example table above (line 2,3 and 3, 4).

        In the `NOTE 2 scenario`, Geomosaic will perform a `group by` of R1 and R2 files based on the `sample` column to then use the `cat` command. For instance, by performing a groupy by on the provided example table, the following files are obtained:

        >| r1 | r2 | sample |
        >| ---- | ----| ----|
        >| [S1_L001_R1.fastq.gz, S1_L002_R1.fastq.gz] |  [S1_L001_R2.fastq.gz, S1_L002_R2.fastq.gz] | sample1|
        >| [S2_L001_R1.fastq.gz, S2_L002_R1.fastq.gz] |  [S2_L001_R2.fastq.gz, S2_L002_R2.fastq.gz] | sample2|
        >| [S3_L001_R1.fastq.gz, ... ]|  [S3_L001_R2.fastq.gz, ...] | sample3|
        >| ... |  ... | ... |


    - (`-d`) the __directory__ containing all raw reads. The name of the listed files has to match the ones provided in the tabular table.


The `setup` command has various optional arguments:
- __OPTIONAL__
    - (`-s`) The output name for the setup file of Geomosaic. Default: `gmsetup.yaml` (in the current directory).
    - (`-c`) This option is very useful if you are going to run geomosaic for different set of rawreads. By specifyin this folder, geomosaic will not reinstall all the conda environments. here you can provide the same folder and prevent multiple installation of the same conda environments. If not specified geomosaic will create a folder called `gm_conda_envs` inside the directory provided by the `-w` option.
    - (`-e`) Similarly to the `-c` parameter, This option is very useful if you are going to run geomosaic for different set of rawreads. By specifyin this folder, geomosaic can use already downloaded external databases. If not specified geomosaic will create a folder called `gm_external_db` inside the directory provided by the `-w` option.
        - For example, let's assume that in the following path `/mnt/storage/geomosaic_extdb` are already presents the following databases `kaiju_extdb`, `kraken2_extdb` and `checkm_extdb` (that were downloaded with Geomosaic), you can use this option as `-e /mnt/storage/geomosaic_extdb` . 
    - (`-f`) With this option you can specify the format separated value of the table provided with the flag `-t`.
    - (`-w`) The Geomosaic working directory to create for its execution. Default: `geomosaic` folder created in the current directory.
    - (`-n`) A project name can be specified with this parameter. It is recommended to use a name without any space.
    - (`--move_and_rename`) You can use this option to directly move the reads file from the directory specified in `-d` parameter instead of creating another copy.

        __`NOTE 3: --move_and_rename parameter not allowed in NOTE 2 scenario`__: due to the need to `cat` all sample sequencing reads in one file, the `--move_and_rename` parameter is not allowed in the `NOTE 2` scenario. Indeed, `--move_and_rename` parameter can be used when there is a single file for both R1 and R2 sequencing reads.

[Back to index](#table-of-contents)

### What to expect from this command
After completing this command you should see:
- a geomosaic setup file, by default called `gmsetup.yaml` that contains some essential information for the next commands. Do not modify this file.
- and the working directory for geomosaic (eventually provided with the option `-w`) which stores a directory for each of the user unique samples. Each sample folder contains containing two files: 
    - `R1.fastq.gz`
    - `R2.fastq.gz`

<img width="500" alt="geomosaic_setup_output" src="images/geomosaic_setup_output.png">

[Back to index](#table-of-contents)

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
                -n "Geomosaic EXP2023" \
                --move_and_rename
```


[Back to index](#table-of-contents)

## `geomosaic workflow`

After having successfully executed the `setup` command, Geomosaic is ready to create your desired workflow.

```
geomosaic workflow --help
```

```
usage: geomosaic workflow -s SETUP_FILE [-t THREADS] [-p {just_mags,glab,None}] [-m MODULE] [-h]

DESCRIPTION: It allows to choose the desired modules and the relative packages. Based on you choices, the command will create a Snakefile (in the geomosaic directory) with the chosen modules, the config file for snakemake, and a graph image to show the created workflow

Required Arguments:
  -s SETUP_FILE, --setup_file SETUP_FILE
                        Geomosaic setup file created from the geomosaic setup ... command.

Optional Arguments:
  -t THREADS, --threads THREADS
                        Threads to use (per sample).
  -p {just_mags,glab,None}, --pipeline {just_mags,glab,None}
                        Execute a default Giovannelli's Lab pipeline of Geomosaic (Completeness 50, Contamination 10). The pipeline 'glab' is a full
                        pipeline without the two modules on HMM annotation (assemby and mags). The pipeline 'just_mags' is a minimal set of modules to
                        retrieve MAGs without any annotation (Completeness: 50, Contamination: 10).
  -m MODULE, --module_start MODULE
                        Module where to start creating the workflow (Default: pre_processing)

Available Modules:
  
  - pre_processing - Module: Pre processing with quality check
  - reads_qc - Module: Quality check (and/or Reads Count) of the reads after Pre-Processing
  - func_classification_rb - Module: Functional classification [Read-based]
  - tax_classification_rb - Module: Taxonomic classification [Read-based]
  - assembly - Module: Assembly
  - assembly_qc - Module: Assembly quality evaluation with metrics [Assembly-based]
  - assembly_readmapping - Module: Read mapping the processed reads to the Assembly [Assembly-based]
  - assembly_coverage - Module: Assembly coverage computation [Assembly-based]
  - assembly_tax_annotation - Module: Taxonomic Annotation on Assembly [Assembly-based]
  - orf_prediction - Module: perform ORF prediction [Assembly-based]
  - domain_annotation - Module: Domain annotation on Assembly [Assembly-based]
  - assembly_hmm_annotation - Module: tracking coverage for genes of interest through HMM models [Assembly-based]
  - assembly_func_annotation - Module: Functional Annotation on Assembly [Assembly-based]
  - binning - Module: Binning
  - binning_derep - Module: Binning Deeplication [Binning-based]
  - binning_qa - Module: Binning Quality Evaluation [Binning-based]
  - mags_retrieval - Module: get MAGs based on Contamination and Completeness threshold [Binning-based]
  - mags_metabolism_annotation - Module: Perform annotation of metabolism on filtered MAGs [Binning-based]
  - mags_tax_annotation - Module: Perform taxonomic annotation of filtered MAGs [Binning-based]
  - mags_orf_prediction - Module: perform ORF prediction for each retrieved MAG [Binning-based]
  - mags_domain_annotation - Module: perform domain-based annotation for each retrieved MAG [Binning-based]
  - mags_func_annotation - Module: perform functional annotation on ORF retrieved from filtered MAGs [Binning-based]
  - mags_coverage - Module: Computing read coverage for each retrieved MAG [Binning-based]
  - mags_hmm_annotation - Module: tracking coverage for genes of interest through HMM models on MAGs [Binning-based]

Help Arguments:
  -h, --help            show this help message and exit

```

This command has both one required and different optional arguments:

- __REQUIRED__
    - (`-s`) Specifiy the name of the Geomosaic config file, obtained with the `setup` command.
- __OPTIONAL__
    - (`-p <pipeline>`) With this flag, User can choose already pre-defined workflows. Currently, two pipeline are integrated: `glab` which contains most of the annotation in all the streams level, `just_mags` which concern to run the minimal modules to obtain the mags. Both pipeline are now though to run with `completeness` and `contamination` 50 and 10 respectively.
    - (`-m`) Module where to start creating the workflow (Default: pre_processing)
    - (`-t`) Threads to use (per sample)

### What to expect from this command
After completing this command, Geomosaic generates three files in its working directory:
- `Snakefile.smk` - the Snakefile with the rules for each chosen module. This is the real pipeline;
- `config.yaml` - the config file for snakemake execution (which is different from the config file generated by `geomosaic setup`);
- `Snakefile_extdb.smk` - An additional Snakefile containing all the codes to setup external databases of the chosen packages. __This snakefile will be the first to be executed, in order to download the required data__.

<img width="300" alt="geomosaic_workflow_output" src="images/geomosaic_workflow_output.png">

It's all automated.

[Back to index](#table-of-contents)

### Example usage `geomosaic workflow`

**`IMPORTANT:` the following images may not refer to the modules that are integrated in the current version of Geomosaic. However, these images are very useful to understand how it works the creation of the workflow.** 

By executing this command, Geomosaic starts loading the provided config file, and then it asks for the desired package to be used for each module.
It is important to considered the above mentioned dependencies among the modules:

![workflow_empty](images/modules_DAG_white.png)


```
geomosaic workflow -s gmsetup_exp2023.yaml
```

```
Geomosaic Process: Loading variables from Geomosaic setup file... 
--> OK <--

[PRE_PROCESSING] - Module: Pre processing with quality check
0) -- Ignore this module (and all successors) --
1) fastp
2) Trim-Galore
3) Trimmomatic
1

[FUNC_CLASSIFICATION_RB] - Module: Functional classification [Read-based]
0) -- Ignore this module (and all successors) --
1) mi-faser (GS-21-all)
0

[TAX_CLASSIFICATION_RB] - Module: Taxonomic classification [Read-based]
0) -- Ignore this module (and all successors) --
1) Kaiju
2) MetaPhlAn
0

```

As it is shown, geomosaic will ask for each module the desired package, waiting for the user input.

this input must be a integer value corresponding to the choice. Typing `0` will ignore the module and all the next modules that depends on it. In this case, `fastp` was chosen by typing `1`, and the modules `func_classification_rb` `tax_classification_rb` were ignored.

<img width="600" alt="no_annotation_readbased" src="images/_read_based.png">


```
[ASSEMBLY] - Module: Assembly
0) -- Ignore this module (and all successors) --
1) MetaSpades
2) MegaHit
1

[ASSEMBLY_READMAPPING] - Module: Assembly evaluation by read mapping [Assembly-based]
0) -- Ignore this module (and all successors) --
1) Bowtie2
2) BBMap
1

[ASSEMBLY_QC] - Module: Assembly evaluation with metrics [Assembly-based]
0) -- Ignore this module (and all successors) --
1) Quast
0

[ASSEMBLY_TAX_ANNOTATION] - Module: Taxonomic Annotation on Assembly [Assembly-based]
0) -- Ignore this module (and all successors) --
1) Kraken2
1

[ORF_PREDICTION] - Module: perform ORF prediction [Assembly-based]
0) -- Ignore this module (and all successors) --
1) Prodigal
1


```

<img alt="assembly_qc_readmapping" src="images/_assembly_based_1.png">


```
[ASSEMBLY_COVERAGE] - Module: Assembly coverage computation [Assembly-based]
0) -- Ignore this module (and all successors) --
1) CoverM (Contigs)
0

[ASSEMBLY_FUNC_ANNOTATION] - Module: Functional Annotation on Assembly [Assembly-based]
0) -- Ignore this module (and all successors) --
1) eggNOG-Mapper
1

[DOMAIN_ANNOTATION] - Module: Domain annotation on Assembly [Assembly-based]
0) -- Ignore this module (and all successors) --
1) reCOGnizer
0

```

<img alt="no_orfprediction_genecoverage" src="images/_assembly_based_2.png">


__*IMPORTANT*__: Since that the module `assembly_coverage` is ignored, the module `assembly_hmm_annotation` is skipped as it depends upon `assembly_coverage`.


At this point Geomosaic continues asking for modules

```
[BINNING] - Module: Binning
0) -- Ignore this module (and all successors) --
1) MaxBin2 + MetaBat2 + SemiBin2
1

[BINNING_DEREP] - Module: Binning Deeplication [Binning-based]
0) -- Ignore this module (and all successors) --
1) DAS_tool
1

[BINNING_QA] - Module: Binning Quality Evaluation [Binning-based]
0) -- Ignore this module (and all successors) --
1) CheckM
1

[MAGS_RETRIEVAL] - Module: get MAGs based on Contamination and Completeness threshold [Binning-based]
0) -- Ignore this module (and all successors) --
1) MAGs HQ
1

[MAGS_FUNC_ANNOTATION] - Module: Perform annotation of filtered MAGs [Binning-based]
0) -- Ignore this module (and all successors) --
1) DRAM on MAGs
1

[MAGS_TAX_ANNOTATION] - Module: Perform taxonomic annotation of filtered MAGs [Binning-based]
0) -- Ignore this module (and all successors) --
1) GTDBTK on MAGs
1

[MAGS_ORF_PREDICTION] - Module: perform ORF prediction for each retrieved MAG [Binning-based]
0) -- Ignore this module (and all successors) --
1) Prodigal on MAGs
0

[MAGS_COVERAGE] - Module: Computing read coverage for each retrieved MAG [Binning-based]
0) -- Ignore this module (and all successors) --
1) CoverM (Genome)
1


```

<img alt="no_mags_orf_prediction" src="images/_binning_based.png">

Also in this situation, since that the module `mags_orf_prediction` has been ignored, the module `mags_hmm_annoation` has been removed due to the ignored dependency.

After having chosen all desired modules, Geomosaic asks for values for additional parameters. For instance, in the workflow described above the module `MAGs Retrieval` was chosen. Since it regards the retrieval of high quality MAGs based on the contamination and completness, Geomosaic asks the user additional parameters.

```
[Additional Parameter to retrieve HQ MAGs] Description: COMPLETENESS parameters to filter retrieved bins
Required parameter: integer value - Suggested value: 90: 
90

[Additional Parameter to retrieve HQ MAGs] Description: CONTAMINATION parameters to filter retrieved bins
Required parameter: integer value - Suggested value: 10: 
10
 
Geomosaic Process: Building preliminary workflow to prepare all the database of your workflow...
--> OK <--
```

The resulting conceptual map of the modules should be as follow:

<img alt="workflow" src="images/modules_DAG_workflow.png">

[Back to index](#table-of-contents)


## `geomosaic unit`
It allows to choose and run just one module to execute an alternative package for that module. The command creates additional Snakefile and config file for the chosen modules in the geomosaic directory.

```
geomosaic unit --help
```

```
usage: geomosaic unit -s SETUP_FILE -m MODULE [-t THREADS] [-h]

DESCRIPTION: It allows to choose and run just one module, for example to execute an alternative package for that module. The command create another Snakefile a config file (both in the geomosaic directory) with the chosen module

Required Arguments:
  -s SETUP_FILE, --setup_file SETUP_FILE
                        Geomosaic setup file created from the geomosaic setup ... command.
  -m MODULE, --module MODULE
                        Modules to execute.

Optional Arguments:
  -t THREADS, --threads THREADS
                        Threads to use (per sample).

Available Modules:
  
  - pre_processing - Module: Pre processing with quality check
  - reads_qc - Module: Quality check (and/or Reads Count) of the reads after Pre-Processing
  - func_classification_rb - Module: Functional classification [Read-based]
  - tax_classification_rb - Module: Taxonomic classification [Read-based]
  - assembly - Module: Assembly
  - assembly_qc - Module: Assembly quality evaluation with metrics [Assembly-based]
  - assembly_readmapping - Module: Read mapping the processed reads to the Assembly [Assembly-based]
  - assembly_coverage - Module: Assembly coverage computation [Assembly-based]
  - assembly_tax_annotation - Module: Taxonomic Annotation on Assembly [Assembly-based]
  - orf_prediction - Module: perform ORF prediction [Assembly-based]
  - domain_annotation - Module: Domain annotation on Assembly [Assembly-based]
  - assembly_hmm_annotation - Module: tracking coverage for genes of interest through HMM models [Assembly-based]
  - assembly_func_annotation - Module: Functional Annotation on Assembly [Assembly-based]
  - binning - Module: Binning
  - binning_derep - Module: Binning Deeplication [Binning-based]
  - binning_qa - Module: Binning Quality Evaluation [Binning-based]
  - mags_retrieval - Module: get MAGs based on Contamination and Completeness threshold [Binning-based]
  - mags_metabolism_annotation - Module: Perform annotation of metabolism on filtered MAGs [Binning-based]
  - mags_tax_annotation - Module: Perform taxonomic annotation of filtered MAGs [Binning-based]
  - mags_orf_prediction - Module: perform ORF prediction for each retrieved MAG [Binning-based]
  - mags_domain_annotation - Module: perform domain-based annotation for each retrieved MAG [Binning-based]
  - mags_func_annotation - Module: perform functional annotation on ORF retrieved from filtered MAGs [Binning-based]
  - mags_coverage - Module: Computing read coverage for each retrieved MAG [Binning-based]
  - mags_hmm_annotation - Module: tracking coverage for genes of interest through HMM models on MAGs [Binning-based]

Help Arguments:
  -h, --help            show this help message and exit

```

This command has two required and two optional arguments:
- __REQUIRED__
    - (`-s`) Specifiy the name of the Geomosaic config file, obtained with the `setup` command.
    - (`-m`) Module where to start creating the workflow (Default: pre_processing)

- __OPTIONAL__
    - (`-t`) Threads to use (per sample)


[Back to index](#table-of-contents)

### What to expect from this command
After completing this command, Geomosaic generates three files in its working directory:
- `Snakefile_unit.smk` - the Snakefile with the code for the chosen module and package.
- `config_unit.yaml` - the config file for snakemake execution.
- `Snakefile_extdb.smk` - Eventually, this file will be created by Geomosaic if the chosen module need an external data. Similarly to what described above for the `geomosaic workflow`, this file should be executed __before__ the `Snakefile_unit.smk`.

[Back to index](#table-of-contents)

### Example usage `geomosaic unit`

**`IMPORTANT:` the following images may not refer to the modules that are integrated in the current version of Geomosaic. However, these images are very useful to understand how it works the creation of the single unit module.** 

```
geomosaic unit -s gmsetup_exp2023.yaml -m assembly -t 20
```

After executing this command, geomosaic will ask you for the desired package and then for the dependencies that have been run (which is not executed)

```
Geomosaic Process: Loading variables from Geomosaic setup file... 
--> OK <--

Module: Assembly
0) -- Ignore this module (and all successors) --
1) MetaSpades
2) MegaHit
1
Geomosaic Note: It is assumed also that those modules dependencies have already been run with Geomosaic
Geomosaic Note: 'assembly' depends on the following modules:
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

[Back to index](#table-of-contents)

## `geomosaic prerun`
This command is very easy. It is usefull to install the required conda environments to run your workflow/unit.

```
geomosaic prerun --help
```

```
usage: geomosaic prerun -s SETUP_FILE --exec_type {slurm,gnu_parallel} [-u] [-t THREADS] [-f FOLDER_LOGS] [-l LIST_SAMPLE_OUTPUT] [-o OUTPUT_SCRIPT]
                        [-e EXTDB_OUTPUT_SCRIPT] [--noscript] [--ignore_samples IGNORE_SAMPLES] [-m MEMORY] [-p PARTITION]
                        [--mail_type {NONE,BEGIN,END,FAIL,REQUEUE,ALL}] [--mail_user MAIL_USER] [-n N_JOBS] [-h]

DESCRIPTION: This command is usefull to install the required conda environments of your workflow/unit and create required scripts to execute Geomosaic on a cluster using SLURM

Required Arguments:
  -s SETUP_FILE, --setup_file SETUP_FILE
                        Geomosaic setup file created from the geomosaic setup ... command.
  --exec_type {slurm,gnu_parallel}
                        Use this option to specify how do you want execute geomosaic. If SLURM is available on your cluster we suggest to use '--exec_type
                        slurm'. If not, you can use '--exec_type gnu_parallel'. More details on the Geomosaic Documentation.

Optional Arguments for BOTH SLURM and GNU PARALLEL:
  -u, --unit            Install the conda environment of your geomosaic unit.
  -t THREADS, --threads THREADS
                        Threads to use (per sample). This value will override the one specified in the workflow/unit (config file) and thus will replace
                        threads value in the config file. Default is None, means that is not going to be replace (Available for '--exec_type slurm' or '--
                        exec_type gnu_parallel')
  -f FOLDER_LOGS, --folder_logs FOLDER_LOGS
                        Folder for logs files. Default value is None means that slurm logs are saved in your current directory. However we suggest you to
                        specify it and if it does not exists, Geomosaic will create it. (Available for '--exec_type slurm' or '--exec_type gnu_parallel')
  -l LIST_SAMPLE_OUTPUT, --list_sample_output LIST_SAMPLE_OUTPUT
                        Filename where to write the list of samples. Default: list_samples.txt created in the current directory. (Available for '--exec_type
                        slurm' or '--exec_type gnu_parallel')
  -o OUTPUT_SCRIPT, --output_script OUTPUT_SCRIPT
                        Filename for the SLURM or GNU Parallel script. As default it will be created as slurm_geomosaic.sh or parallel_geomosaic in the
                        current directory (depending on the '--exec_type' option). (Available for '--exec_type slurm' or '--exec_type gnu_parallel')
  -e EXTDB_OUTPUT_SCRIPT, --extdb_output_script EXTDB_OUTPUT_SCRIPT
                        Filename for the SLURM or GNU Parallel script to execute external db setup. As default it will be created as
                        slurm_extdb_geomosaic.sh or parallel_extdb_geomosaic.sh in the current directory (depending on the '--exec_type' option). (Available
                        for '--exec_type slurm' or '--exec_type gnu_parallel')
  --noscript            Avoid creating scripts for SLURM or GNU Parallel. This option is useful if you have already created those scripts
  --ignore_samples IGNORE_SAMPLES
                        a comma separated list of Samples to ignore (no spaces). Example: --packages sample1,sample2 .

Optional Arguments ONLY for SLURM Specification:
  -m MEMORY, --memory MEMORY
                        Memory specification (in GB) for slurm job. (requires '--exec_type slurm' option)
  -p PARTITION, --partition PARTITION
                        Partition specification for slurm job in the cluster. (requires '--exec_type slurm' option)
  --mail_type {NONE,BEGIN,END,FAIL,REQUEUE,ALL}
                        Mail type to notify user about occurred even type in slurm. Ignore this option if you are not interested to get(requires '--
                        exec_type slurm' option)
  --mail_user MAIL_USER
                        Email where to to receive slurm notification type specified in '--mail_type'. (requires '--exec_type slurm' option)

Optional Arguments for GNU Parallel:
  -n N_JOBS, --n_jobs N_JOBS
                        Number of jobs to execute in parallel using GNU Parallel. More details on the Geomosaic Documentation. (requires '--exec_type
                        gnu_parallel' option).

Help Arguments:
  -h, --help            show this help message and exit

```

This command has both required and optional arguments. But as you can see it is very simple.

- __REQUIRED__
    - (`-s`) Specifiy the name of the Geomosaic config file, obtained with the `setup` command.
        - **IMPORTANT**: the file specified here should contain the path of the `gm_conda_envs`, so if in this path the conda environment were already installed, geomosaic (and in particular snakemake) can recognize it avoid multiple installation.

    - (`--exec_type`) Use this option to specify how do you want execute Geomosaic. If SLURM is available on your cluster we suggest to use `--exec_type slurm`, otherwise GNU Parallel will be used (`--exec_type gnu_parallel`). 
        - If you want to use Geomosaic on your personal computer GNU Parallel can be a good option. In this case, you should set the number of jobs to execute in parallel taking into account the number of cpus that you can use. For instance, if 36 cores are available you may want to set `n_jobs_in_parallel=4` and `threads_per_job=9` in script created from `geomosaic prerun ...`. This allows you to perform the Geomosaic pipeline for 4 samples in parallel at the same time, using 9 cpus each. 
        
        __However__, it is important to note that, while SLURM has an internal handles of resources such as Memory (RAM), Time or CPUs, GNU Parallel (to our knowledge) cannot perform this type of management, so __be sure__ that your available memory is enough to execute your your modules, for this number of samples at the same time.

        - **IMPORTANT**: be sure that if you are going to use `--exec_type` you also specify at least the options `-m`and `-p` (if are required from your cluster).

- __OPTIONAL Arguments for BOTH SLURM and GNU PARALLEL__
    - (`-u`) This option is necessary if you want to install the conda environment required to run your unit.
    - (`-t`) If specified this value will override the one specified in the workflow/unit (config file) and thus will replace threads value in the config file. (Available for '--exec_type slurm' or '--exec_type gnu_parallel')
    - (`-f`) Here you can specify a folder for logs files. Default is None, but we suggest you to specify it and if it does not exists, Geomosaic will create it. (Available for '--exec_type slurm' or '--exec_type gnu_parallel')
    - (`-l`) Filename where to write the list of samples. Default: list_samples.txt created in the current directory. (Available for '--exec_type slurm' or '--exec_type gnu_parallel')
    - (`-o`) Filename for the SLURM or GNU Parallel script. Default: slurm_geomosaic.sh or parallel_geomosaic.sh created in the current directory. (Available for '--exec_type slurm' or '--exec_type gnu_parallel')
    - (`-e`) Filename for the SLURM or GNU Parallel script to execute external db setup. Default: slurm_extdb_geomosaic.sh or parallel_extdb_geomosaic.sh created in the current directory. (Available for '--exec_type slurm' or '--exec_type gnu_parallel')
    - (`--noscript`) Avoid creating scripts for SLURM or GNU Parallel. This option is useful if you have already created those scripts
    - (`--ignore_samples <IGNORE_SAMPLES>`) a comma separated list of Samples to ignore (no spaces). This option is useful for example when no assembly was succefully retrieved. By providing these samples as comma separated (with no spaces) geomosaic will create the next slurm script and the list of samples ignoring the ones that are provided in this option
- __OPTIONAL FOR SLURM EXECUTION__
    - (`-m`) Memory specification in GB for slurm job sbatch specification. (requires '--exec_type slurm' option)
    - (`-p`) Partition specification for slurm job in the cluster. (requires '--exec_type slurm' option). Some HPC managements require to run certain jobs or parallel jobs in specific partition. With this option you can specify it.
    - (`--mail_type`) use this flag to specify the mail type for slurm event. Available values: NONE,BEGIN,END,FAIL,REQUEUE,ALL (requires '--exec_type slurm' option)
    - (`--mail_user`) Here you can specify your email of interest where to to receive slurm notification type specified in '--mail_type'. (requires '--exec_type slurm' option)
- __OPTIONAL FOR GNU PARALLEL EXECUTION__
    - (`-n`) Number of jobs to execute in parallel using GNU Parallel. (requires '--exec_type gnu_parallel' option)
    

These options allows you to create a minimal draft for slurm script. However, it is strongly recommended to see the [Slurm Documentation](https://slurm.schedmd.com/documentation.html).

[Back to index](#table-of-contents)

### Example usage `geomosaic prerun` [SLURM Available]
```
geomosaic prerun -s gmsetup_exp2023.yaml --exec_type slurm -t 30 -m 250 -p test -f slurm_logs
```

```

Geomosaic Process: Geomosaic will overwite the 'threads' value in the config file since it is idifferent.

Geomosaic Note: The following draft scripts for slurm execution were created (along with file containing the samples list):
	- /geomosaic_test/slurm_geomosaic.sh
	- /geomosaic_test/slurm_extdb_geomosaic.sh
	- /geomosaic_test/slurm_singleSample_geomosaic.sh
	- /geomosaic_test/list_samples.txt

These script can be considered minimal for SLURM. If you need you can modify them to add more SBATCH information.
More details can be retrieved to official SLURM Documentation.

Geomosaic Note: So now you are ready to go!

STEP 1): setup the required databases of your pipeline, by executing:
	$ sbatch /geomosaic_test/slurm_extdb_geomosaic.sh

STEP 2): once it is finished, you can execute the real pipeline:
	$ sbatch /geomosaic_test/slurm_geomosaic.sh

EVENTUALLY): if you need to execute your workflow/unit just for one sample you can execute the following script through sbatch (specifying your sample name of interest):
	$ sbatch /geomosaic_test/slurm_simpleSample_geomosaic.sh MYSAMPLE

Geomosaic Process: Installing all the conda environments of your workflow/unit. This may take a while...
Building DAG of jobs...

--> OK <--

```

#### What to expect after `geomosaic prerun` for SLURM
The following scripts are created the same folder of the `gmsetup.yaml`:

- `/geomosaic_test/slurm_geomosaic.sh`
- `/geomosaic_test/slurm_extdb_geomosaic.sh`
- `/geomosaic_test/slurm_singleSample_geomosaic.sh`
- `/geomosaic_test/list_samples.txt`


<img width="300" alt="slurm" src="images/slurm.png">


[Back to index](#table-of-contents)

### Example usage `geomosaic prerun` [GNU Parallel Available]
```
geomosaic prerun -s gmsetup_exp2023.yaml --unit --exec_type gnu_parallel -t 9 -n 4 -f gnuparallel_logs
```

```

Geomosaic Note: The following draft scripts for GNU Parallel execution were created (along with file containing the samples list):
	- /geomosaic_test/parallel_geomosaic.sh
	- /geomosaic_test/parallel_extdb_geomosaic.sh
	- /geomosaic_test/parallel_singleSample_geomosaic.sh
	- /geomosaic_test/list_samples.txt

These script can be considered minimal for GNU Parallel. Feel free to modify them to add more complex codes.
More details can be retrieved to official GNU Parallel Documentation.

Geomosaic Note: Since your using GNU Parallel, you should set the number of jobs to execute in parallel taking into account the number of cpus that you can use.
For instance, if 36 cores are available you can open the following file
/geomosaic_test/parallel_geomosaic.sh

and modify the following variables
n_jobs_in_parallel=4
threads_per_job=9.

Geomosaic Note: So now you are ready to go!

STEP 1): setup the required databases of your pipeline, by executing:
	$ bash /geomosaic_test/parallel_extdb_geomosaic.sh

STEP 2): once it is finished, you can execute the real pipeline:
	$ bash /geomosaic_test/parallel_geomosaic.sh

EVENTUALLY): if you need to execute your workflow/unit just for one sample you can execute the following script through bash (specifying your sample name of interest):
	$ bash /geomosaic_test/parallel_singleSample_geomosaic.sh MYSAMPLE

Geomosaic Process: Installing all the conda environments of your workflow/unit. This may take a while...
Building DAG of jobs...

--> OK <--

```

#### What to expect after `geomosaic prerun` for GNU PARALLEL {-}
The following script are created the same folder of the `gmsetup.yaml`:

- `/geomosaic_test/parallel_geomosaic.sh`
- `/geomosaic_test/parallel_extdb_geomosaic.sh`
- `/geomosaic_test/parallel_singleSample_geomosaic.sh`
- `/geomosaic_test/list_samples.txt`


<img width="300" alt="gnuparallel" src="images/gnuparallel.png">

[Back to index](#table-of-contents)


## `geomosaic gather`

This is an optional command that allows to create table `[obs x samples]` based on the obtained results of the executed workflows. It is avalaible only for some specific packages

```
geomosaic gather --help
```

```
usage: geomosaic gather -s SETUP_FILE [-f GATHER_FOLDER] [-p PACKAGES] [-u] [-h]

DESCRIPTION: This command is useful to gather all the results obtained from your workflow and create tables and data that are ready to use for downstream analysis.

Required Arguments:
  -s SETUP_FILE, --setup_file SETUP_FILE
                        Geomosaic setup file created from the geomosaic setup ... command.

Optional Arguments:
  -f GATHER_FOLDER, --gather_folder GATHER_FOLDER
                        Path where geomosaic can create the directory for gathering. Without any input, as default the folder 'gm_gathering' is created in
                        the working directory of Geomosaic.
  -p PACKAGES, --packages PACKAGES
                        a comma separated list of packages. Check the available packages in the section below. If you want to execute gather for specific
                        packages you can use this option as: --packages mifaser,kaiju,mags_gtdbtk,mags_dram.
  -u, --unit            Execute geomosaic gather considering the UNIT config file.

Available packages for Gathering:
  
  - mifaser
  - kaiju
  - kraken2
  - eggnog_mapper
  - recognizer
  - hmms_search
  - mags_gtdbtk
  - mags_recognizer
  - mags_dram
  - mags_hmmsearch
  - coverm_genome

Help Arguments:
  -h, --help            show this help message and exit
```

This command has both required and optional arguments.

- __REQUIRED__
    - (`-s`) Specifiy the name of the Geomosaic config file, obtained with the `setup` command.
- __OPTIONAL__
    - (`-f`) The path where Geomosaic can create the gather folder called `gm_gathering`. Without any inputs, it will be created in the Geomosaic `wdir`.
    - (`-p`) With this option, the user can specify as a comma separated list (without spaces) the packages of interest to create the gathering tables. Without any inputs, Geomosaic will execute gather for all the available packages.
    - (`-u`) This option is necessary if you want to execute the `gather` command taking into consideration the packages chosen in the `config_unit.yaml` file.

[Back to index](#table-of-contents)

### Example usage `geomosaic gather`

Executing the gathering for all the available packages
```
geomosaic gather -s gmsetup_exp2023.yaml
```

Executing the gathering only for some packages and specifying the folder where to create the gather directory

```
geomosaic gather -s gmsetup_exp2023.yaml -p kaiju,mifaser,coverm_genome -f /home/davide/geomosaic_test/
```

[Back to index](#table-of-contents)