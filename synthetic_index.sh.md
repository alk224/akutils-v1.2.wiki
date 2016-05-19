### synthetic_index.sh - make an indexing file from already demultiplexed data  

**Usage:**  

    synthetic_index.sh <mapping_file> <fastq_directory>  

        <mapping_file> is QIIME-formatted sample mapping file  
        <fastq_directory> contains demultiplexed sequence files  

Fastq files must be named identically to the sampleIDs contained in the mapping file, must contain a read designator (R1 or R2), and must have "fastq" extension (not fq).

**Example fastq file name:**  

    sampleID1.R1.fastq

Indexes will be built using the index sequences contained in the mapping file (BarcodeSequence column). You should ensure they are all the same length and that none are the same sequence.

Where possible, this script will utilize multiple processors (not yet functional as of 5/16/16). It will use the value for CPU_cores found in your global or local akutils config file.

This script works ONLY with MiSeq data. Could be easily modified for other data types, but is not intended for anything other than MiSeq output.

**Output files:**  

This script will take multiple demultiplexed input files, named explicitly in the mapping file, add the index sequences you list in your mapping file, and generate familiar read and index files that are fully multiplexed and in phase. If you have only one read per sample or paired end reads, this script should work fine. The outputs will be named thusly:

    synthetic_index_out/read1.fastq
    synthetic_index_out/read2.fastq
    synthetic_index_out/index.fastq


**Why do this?**  

Some sequencing providers will always provide every sample fully demultiplexed into separate fastq files. QIIME has several scripts for dealing with such data (e.g. multiple_split_libraries_fastq.py), but sometimes they don't work as desired, depending on an individual's preferred workflow. I find this script is easier (though possibly slower) and provides the reliable workflow I have come to be so familiar with. The output of this can be used directly with the QIIME command, split_libraries_fastq.py, or as input for akutils pick_otus.  

**Public data**  

Often repositories will require a person submitting fastq data (as an archive for publication) to provide demultiplexed data. If you want to examine data stored in a public repository this way, then this script offers a way to quickly make such data ready for analysis in QIIME via usual workflows.  
