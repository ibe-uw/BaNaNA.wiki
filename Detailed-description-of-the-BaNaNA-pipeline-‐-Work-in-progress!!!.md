### 1. Length and quality filtering

> **Filtlong** - quality and length filtering of raw FASTQ reads

### 2. Extracting 18S rDNA gene

> **Barrnap** - predicting location of ribosomal RNA genes 

> **extracting_rrna.py** – extracting rRNA gene chosen in the config.yaml file (preferably 18S rRNA gene)
> * rrna_extraction_stats_{sample}.txt – log file providing information about detected rRNA fragments

### 3. Error clustering and consensus creation

> **NanoPlot** - checking the quality of FASTQ reads filtered with Filtlong

> **clustering_threshold.py** – calculating threshold of clustering based on error rate calculated by NanoPlot

> **VSEARCH** – clustering reads by threshold calculated by clustering_threshold.py script

> **mafft_consensus.py** – removing cluster which contain less than 4 sequences, aligning sequences in remaining clusters using MAFFT, creating consensus by comparing each position within the alignment

### 4. Polishing and samples merging

> **minimap.py** – mapping clusters to the consensus sequences

> **Racon** – polishing the consensus sequences using output of Minimap2

> **add_sample_id.py** – adding sample name to the FASTA headers of polished consensus sequences

> Merging consensus sequences from all the samples into one FASTA file

### 5. Chimera removal

> **VSEARCH** – two rounds of removing chimeric sequences: (1) using database specified in the config.yaml file (--uchime_ref); (2) _de novo_ (--uchime2_denovo) 

### 6. Final clustering and OTUs creation

> **VSEARCH** – clustering all consensus sequences at 99% identity and extracting centroid sequences (OTUs)

> **remove_Nseqs.py** – removing OTUs which contain too many ambiguous nucleotides (Ns).

### 7. Taxonomic annotation

> **VSEARCH** – assigning the taxonomy using global alignment option and database specified in the config.yaml file 

> **get_taxonomy_table.py** – creating tsv table from VSEARCH output; an optional step only applicable to the PR2 database in the proper format (see Download PR2 database and Configure BaNaNA sections)

### 8. Abundance calculations and creating OTUs table

> **abundance.py** – calculating abundance based on the number of sequences in clusters from final clustering and error clustering (steps 3 and 6)

> **get_otu_table.py** – creating tsv table of abundance of each OUT in each sample
