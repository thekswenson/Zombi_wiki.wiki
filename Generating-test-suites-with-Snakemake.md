## Overview

Suites of test datasets, with varying parameters, can be created using our
[Snakemake](https://snakemake.github.io/) library.
There are two ways to use our library:

1. Use the `zombiSnakemake` command to generate a suite of test datasets in your
project directory.

2. Use our library in your Snakefile.


## Using `zombiSnakemake`

Simply call `zombiSnakemake my_simulation_dir` and follow the simple
instructions printed to the terminal.


## Accessing our library from a Snakefile

1. Install Zombi in your mamba environment.
2. Import the library using `from zombi.snakemake.parameters import ZOMBI_EXPORT_SNAKEFILE`


## Directory structure of simulated data

Each set of simulated parameter values yields a new zombi project directory.
The path to this directory has the following structure (by default):

`simulations/sequences/treeparams-rep{X}/{TREE_PARAMS}/genomeparams-rep{X}/{GENOME_PARAMS}/sequenceparams-rep{X}/{SEQUENCE_PARAMS}`

where `X` is the replicate number, and each of `TREE_PARAMS`, `GENOME_PARAMS`,
and `SEQUENCE_PARAMS` are paths containing a folder for each _non-default_
simulation parameter.

> [!NOTE]
> The order that the directory names appear in these paths is dictated by the
> default parameter files in the Zombi installation, and so are predictable and
> stable.
