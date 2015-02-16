

# Illumina demultiplexing

The demultiplexing process separates the data from each run into data files for each sample. It also converts the data from BCL format into compressed fastq format (fastq.gz).

Demultiplexing applications:
* HiSeq: bcl2fastq (known as CASAVA) http://support.illumina.com/downloads/bcl2fastq_conversion_software_184.html
* MiSeq: done internally on the instrument computer by MiSeq Reporter
* NextSeq: bcl2fastq2 http://support.illumina.com/downloads/bcl2fastq-conversion-software-v215.html

Demultiplexing results:
* One data file / directory per sample
* Global demultiplexing statistics

Inputs to the demultiplexing process (per flowcell):
* Data in BCL format. One dataset per flowcell.
* Per-project information:
 * Project name
 * Read length
 * Number of indexes
 * Index read length
* Per-sample information:
 * Project
 * Lane
 * Index
* Per lane information
 * Index type used


