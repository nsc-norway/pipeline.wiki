# Illumina sequence data demultiplexing

The demultiplexing process separates the data from each run into data files for each sample. It also converts the data from BCL format into compressed fastq format (fastq.gz).

Demultiplexing applications:
* HiSeq: bcl2fastq (known as CASAVA) http://support.illumina.com/downloads/bcl2fastq_conversion_software_184.html
* MiSeq: done internally on the instrument computer by MiSeq Reporter
* NextSeq: bcl2fastq2 http://support.illumina.com/downloads/bcl2fastq-conversion-software-v215.html

