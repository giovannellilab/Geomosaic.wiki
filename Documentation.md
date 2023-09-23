
__GEOMOSAIC__ is a flexible metagenomic pipeline combining biological and geochemical data to outline biosphere-geosphere interactions.

# Table of Contents
1. [Introduction](#introduction)
    - [GeoMosaic Graph Structure](#geomosaic-graph-structure)
    - [Integrated modules](#integrated-modules)
    - [Modules that still have to be integrated ](#modules-that-still-have-to-be-integrated )
3. [Installation](#installation)
4. [Commands](#commands)
    - [`geomosaic setup`](#geomosaic-setup)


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

