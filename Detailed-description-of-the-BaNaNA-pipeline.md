# Welcome to the BaNaNA Wiki!

<p align="center"><img src="https://github.com/ibe-uw/BaNaNA/blob/main/imgs/graphical_abstract.png" height="400"/></p> 
<p align="right">Created with BioRender.com</p> 

The pipeline takes as an input basecalled and demultiplexed reads in a FASTQ format and outputs four files, which are placed in the `final` folder. The four output files are:
* `otus.fasta` - final OTUs sequences
* `otu_table.tsv` - table of abundance of each OTU in each sample
* `taxonomy.tsv` - taxonomy of each OTU directly from VSEARCH
* `taxonomy_table.tsv` - taxonomy of each OTU in a form of a TSV table (created based on `taxonomy.tsv`)

## Detailed description of the pipeline

### 1. Length and quality filtering - removes low quality reads

> **Filtlong** - quality and length filtering of raw FASTQ reads

**output:** filtered FASTQ reads

### 2. Extracting 18S rDNA gene - getting good quality 18S rRNA genes

> **Barrnap** - predicting location of ribosomal RNA genes 

> **extracting_rrna.py** – extracting rRNA gene chosen in the config.yaml file (preferably 18S rRNA gene)
> * rrna_extraction_stats_{sample}.txt – log file providing information about detected rRNA fragments

**output:** good quality 18S rRNA genes inn a FASTA format

### 3. Error clustering and consensus creation - eliminate errors and indels by clustering, filtering and obtaining custom consensus sequences of 18S rRNA genes

> **NanoPlot** - checking the quality of FASTQ reads filtered with Filtlong

> **clustering_threshold.py** – calculating threshold of clustering based on error rate calculated by NanoPlot

> **VSEARCH** – clustering reads by threshold calculated by clustering_threshold.py script

> **mafft_consensus.py** – removing cluster which contain less than 4 sequences, aligning sequences in remaining clusters using MAFFT, creating consensus by comparing each position within the alignment

**output:** filtered clusters and consensus sequences of 18S rRNA gene

### 4. Polishing and samples merging - eliminate errors and indels by polishing and merging samples into a single file

> **minimap.py** – mapping clusters to the consensus sequences

> **Racon** – polishing the consensus sequences using output of Minimap2

> **add_sample_id.py** – adding sample name to the FASTA headers of polished consensus sequences

> Merging consensus sequences from all the samples into one FASTA file

**output:** single FASTA file containing polished 18S rRNA gene sequences from all the analysed samples

### 5. Chimera removal - detecting and removing chimeric sequences

> **VSEARCH** – two rounds of removing chimeric sequences: (1) using database specified in the config.yaml file (--uchime_ref); (2) _de novo_ (--uchime2_denovo) 

**output:** non-chimeric sequences of 18S rRNA gene

### 6. Final clustering and OTUs creation - removing duplicated sequences  clustering and creating final OTUs 

> **VSEARCH** – clustering all consensus sequences at 99% identity and extracting centroid sequences (OTUs)

> **remove_Nseqs.py** – removing OTUs which contain too many ambiguous nucleotides (Ns)

**output:** final OTUs

### 7. Taxonomic annotation - assigning the taxonomy and optionally modifying the output

> **VSEARCH** – assigning the taxonomy using global alignment option and database specified in the config.yaml file 

> **get_taxonomy_table.py** – creating tsv table from VSEARCH output; an optional step only applicable to the PR2 database in the proper format (see Download PR2 database and Configure BaNaNA sections)

**output:** file in TXT format containing taxonomy of each OTU and optionally a taxonomy result in a TSV format

### 8. Abundance calculations and creating OTUs table - calculating abundance of each OTU in each sample

> **abundance.py** – calculating abundance based on the number of sequences in clusters from final clustering and error clustering (steps 3 and 6)

> **get_otu_table.py** – creating tsv table of abundance of each OUT in each sample

**output:** a TSV table containing abundance of each OTU in each sample
