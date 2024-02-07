# ProcaryaSV
* an SV/CNV calling pipeline focused on bacterial genomes
* consensus-based  SV/CNV merging from 6 callers -  [DELLY2](https://github.com/dellytools/delly), [LUMPY](https://github.com/arq5x/lumpy-sv),
[Pindel](https://github.com/genome/pindel), [CNVnator](https://github.com/abyzovlab/CNVnator),[INSurVeyor](https://github.com/kensung-lab/INSurVeyor), and [CNproScan](https://github.com/robinjugas/CNproScan). 

# Installation
The only option to download the ProcaryaSV is to clone/download the GitHub repository. \
The ProcaryaSV folder can be stored anywhere, the path to the Snakefile is defined either in the bash script (WORKFLOW_DIR=) \
or by the user-defined snakemake command (--snakefile option).

Before running the ProcaryaSV, it is neccessary to create a Conda environment, named _ProcaryaSV_conda_ in our example: \
`conda create --name ProcaryaSV_conda -c bioconda -c conda-forge snakemake mamba` 

All other stuff is being handled by the pipeline.

# ProcaryaSV required inputs
<ul>
<li>YAML configuration file -- you can find the example in config.yaml with all parameters </li>
<li>sequencing reads --  place reads in the folder structure: "<EXAMPLE_DATA>/results/raw_reads". The path structure /results/raw_reads is necessary. <EXAMPLE_DATA> is folder name defined by you.  </li>
<li>fasta reference file -- filename and filepath specified in the yaml configuration file </li> 
</ul>

## YAML configuration file contains:
**General settings:**
* **path to and name of reference FASTA file used for alignment**
* paired-end reads tags - e.g. ["_R1", "_R2"], or ["_1", "_2"], or any-other user defined matching the sequencing reads name pattern. 
* reads_extension - e.g. ".fastq", or ".fq", or ".fastq.gz", or ".fq.gz" or any-other user defined. The read extension should be used by tools used in the pipeline. 
* callers - Python list of callers to be used. 
* reads_trimming - true or false, if you want to trim adapters and low-quality ends with TrimGalore
* QCreports - true or false, if you want to create FASTQC and MultiQC reports

**CNproScan settings:**
* cnproscan_GC_normalization: true or false, true for CNproScan' optional GC normalization
* cnproscan_MAPPABILITY_normalization: true or false, true for CNproScan' optional mappability normalization
* cnproscan_ORIC_normalization: true or false, true for CNproScan' optional origin of replication normalization, requires the cnproscan_ORIC_POSITION
* cnproscan_ORIC_POSITION: NA - integer, use DORIC database to search the origin of replication of the used FASTA reference record

**ProcaryaSV merging SV/CNV settings:**
* procaryaSV_minCallersCNV: 3 - integer, minimal callers threshold to call the CNV (DEL or DUP), recommended 2 or 3
* procaryaSV_minCallersINV: 2 - integer, minimal callers threshold to call the INV - Inversions, recommended 2
* procaryaSV_minCallersINS: 1 - integer, minimal callers threshold to call the INS - Insertions, recommended 1
* procaryaSV_min_sv_length: 1 - integer, minimal SV length to include the CNV/SV
* procaryaSV_max_sv_length: NA - integer, maximal SV length to include the CNV/SV, certain callers call  very long false events
* procaryaSV_maxGap: 2000 - integer, maximal Gap between SVs before they are merged together. SVs further than this maxGap are not merged

**Survivor merging SV/CNV settings:**
* survivor_minCallers: 3 - integer, minimal callers threshold to include the CNV/SV, recommended 2 or 3
* survivor_min_sv_length: 1 - integer, minimal SV length to include the CNV/SV
* survivor_max_allowed_space: 1000 - integer, maximal Gap between SVs before they are merged together. SVs further than this maxGap are not merged

**samples**
* here you define the prefixes of your sample names - e.g. filename **S01_R1.fastq** -> **S01** is the prefix. Each prefix should be unique. 

If your data contains mixed sequencing reads name pattern, run the pipeline separately for each batch. 


## Required folder structure
The ProcaryaSV pipeline assumes certain folder structure, e.g. it takes sequencing reads from the /results/raw_reads folder. 
Please, create the initial following structure and place the sequencing data within:
```
<EXAMPLE_DATA>/results/raw_reads    (EXAMPLE_DATA is folder name defined by you)
```

Other folders are created and filled with outputs by the pipeline:
```
<EXAMPLE_DATA>/results  (EXAMPLE_DATA is folder name defined by you)
    - raw_reads - created by you, put the sequencing reads here
    - callers_name - created by pipeline - folders for each SV/CNV caller's results
    - references - created by pipeline - alignment indexes
    - mapped - created by pipeline - BAM files
    - merged_procaryaSV - created by pipeline - procaryaSV CNV and SV called
    - merged_survivor - created by pipeline - survivor CNV and SV called
    - reports - created by pipeline - Qualimap, FastQC, Picard reports
<EXAMPLE_DATA>/results/logs - created by pipeline, logs stored here
```

## ProcaryaSV outputs
<ul>
<li> <strong>results/merged_procaryaSV</strong> - ProcaryaSV TSV files with merged SVs feature and coordinates; Venn diagrams; SV types representation plots </li>
<li> <strong>results/merged_survivor</strong> - SURVIVOR VCF files with merged SVs </li>
<li> <strong>results/mapped</strong> - BAM files </li>
<li> <strong>results/reports</strong> - various reports from FASTQC, Picard and Qualimap and </li>
<li> <strong>results/{delly2;lumpy;cnvnator;cnproscan;pindel}</strong> - caller's outputs </li>
</ul>

## How to run the ProcaryaSV pipelie
When you have filled the yaml configuration file and put the files in the folder structure you can start the Snakemake pipeline with this command:
```
snakemake --cores 12 --snakefile path_to_pipeline/Snakefile --directory path_to_DATA --configfile path/config.yaml --use-conda 
```

    --cores 12 - define number of threads
    --snakefile path_to_pipeline/Snakefile - define the path to the ProcaryaSV  Snakefile
    --directory path_to_DATA  - define the path to the data folder structure containing the results/raw_reads
    --configfile path/config.yaml  - define the path to the configuration  Snakefile

    --conda-frontend mamba -r   -  optional arguments, but recommended to use mamba for quicker package installation

Alternatively, you can run the example bash script **run_ProcaryaSV.sh**, which you can modify. 

**If you find some bugs, please fill the github bug report. I'll likely need example of the data to recreate the issue.**

