## Introduction

Zombi is a flexible platform of genome evolution written in Python 3.6 that can be used to generate species trees, genomes and sequences.

## The three main basic modes

There are **three main basic modes** to run **Zombi**: **T** (species Tree), **G** (Genomes) and  **S** (Sequences) 

![](https://github.com/AADavin/ZOMBI/blob/master/Images/ZombiGraphicAbstract.png)

You must run the computations in sequential order. This means that:
Computing **genomes** requires having computed previously a **species tree** computed with the T mode and 
computing **sequences** requires having computed previously **genomes** with the G mode.

* [Generating Species Trees (T)](https://github.com/AADavin/ZOMBI/wiki/Generating-Species-Trees)

* [Generating Genomes (G)](https://github.com/AADavin/ZOMBI/wiki/Generating-Genomes)

* [Generating a Sequences (S)](https://github.com/AADavin/ZOMBI/wiki/Generating-Sequences)

Besides these three main modes, there are other 11 advanced modes that you can use to obtain species tree, genomes and sequences using different evolutionary models. 
