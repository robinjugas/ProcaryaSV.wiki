# ProcaryaSV
* an SV/CNV calling pipeline focused on bacterial genomes
* build with Snakemake workflow
* sequencing reads QC and trimming
* sequencing reads alignment
* 6 SV/CNV callers -  [DELLY2](https://github.com/dellytools/delly), [LUMPY](https://github.com/arq5x/lumpy-sv),
[Pindel](https://github.com/genome/pindel), [CNVnator](https://github.com/abyzovlab/CNVnator),[INSurVeyor](https://github.com/kensung-lab/INSurVeyor), and [CNproScan](https://github.com/robinjugas/CNproScan)
* consensus-based SV/CNV merging 

# Installation
The only option to download the ProcaryaSV is to clone/download the GitHub repository. \
The ProcaryaSV folder can be stored anywhere, the path to the Snakefile is defined either in the bash script (WORKFLOW_DIR=) \
or by the user-defined snakemake command (--snakefile option).

Before running the ProcaryaSV, it is neccessary to create a Conda environment, named **ProcaryaSV_conda** in our example: \
`conda create --name ProcaryaSV_conda -c bioconda -c conda-forge snakemake=9.8.0 graphviz`

All other stuff is being handled by the pipeline.

# Inputs preparation
<ul>
<li>YAML configuration file -- <strong>you can find the example in config.yaml with all parameters</strong> </li>
<li>sequencing reads --  place reads in the folder structure: "<EXAMPLE_DATA>/results/raw_reads". The path structure /results/raw_reads is necessary. <EXAMPLE_DATA> is folder name defined by you.  </li>
<li>fasta reference file -- filename and filepath specified in the yaml configuration file </li> 
</ul>

## YAML configuration file contains:
**General settings:**
* **path to and name of reference FASTA file used for alignment**
* paired-end reads tags - e.g. ["_R1", "_R2"], or ["_1", "_2"], or any-other user defined matching the sequencing reads name pattern 
* reads_extension - e.g. ".fastq", or ".fq", or ".fastq.gz", or ".fq.gz" or any-other user defined. The read extension should be used by tools used in the pipeline 
* callers - Python list of callers to be used 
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
The ProcaryaSV pipeline assumes certain folder structure, e.g. it takes sequencing reads from the /results/raw_reads folder and copies the FASTA reference file to /results/references. 

**Please, create the initial following structure and place the sequencing data within:**
```
<EXAMPLE_DATA>/results/raw_reads    (EXAMPLE_DATA is folder name defined by you)
```

Other folders are created and filled with outputs by the pipeline:
```
<EXAMPLE_DATA>/results  (EXAMPLE_DATA is folder name defined by you)
    - raw_reads - created by user, put the sequencing reads here
    - callers_name - created by pipeline - folders for each SV/CNV caller's results
    - references - created by pipeline - alignment indexes
    - mapped - created by pipeline - BAM files
    - merged_procaryaSV - created by pipeline - procaryaSV CNV and SV called
    - merged_survivor - created by pipeline - survivor CNV and SV called
    - reports - created by pipeline - Qualimap, FastQC, Picard reports
<EXAMPLE_DATA>/logs - created by pipeline, logs stored here
```

# Run the ProcaryaSV

After you prepared the inputs, we recommend using the included BASH script **run_ProcaryaSV.sh**, which you should modify. You should check and modify the following variables:
* WORK_DIR= path to the <EXAMPLE_DATA> where you place the data
* WORKFLOW_DIR= path to the ProcaryaSV repository folder
* CPU_CORES= Integer with user-defined number of CPU cores to be used
* YAML_CONFIG= path or name of YAML configuration file
* conda activate **ProcaryaSV_conda**  or any other name of conda environment you created during the Installation step


# ProcaryaSV outputs
<ul>
<li> <strong>results/merged_procaryaSV</strong> - ProcaryaSV TSV files with merged SVs feature and coordinates; Venn diagrams; SV types representation plots </li>
<li> <strong>results/merged_survivor</strong> - SURVIVOR VCF files with merged SVs </li>
<li> <strong>results/mapped</strong> - BAM files </li>
<li> <strong>results/reports</strong> - various reports from FASTQC, Picard and Qualimap and </li>
<li> <strong>results/{delly2;lumpy;cnvnator;cnproscan;pindel;insurveyor}</strong> - caller's outputs </li>
</ul>



**If you find some bugs, please fill the github bug report. I'll likely need example of the data to recreate the issue.**

