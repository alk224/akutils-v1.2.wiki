### ITS analysis  

**Important notes for ITS-based analysis of fungi**  

ITS differs from 16S analysis in QIIME in several ways. First, it is a size-polymorphic locus. Because of an [issue](https://groups.google.com/forum/#!searchin/qiime-forum/min%2420per%2420read%2420fraction/qiime-forum/C0T8qxSlLzI/I-fXplxDhqYJ) with the [split_libraries_fastq.py](http://qiime.org/scripts/split_libraries_fastq.html) script in QIIME, demultiplexing and quality filtering of your data may not proceed as you expect. However, this will depend on how you preprocess your data. In short, the issue is that the calculation for required length (a percent of original read length) for a read to be retained is based only upon the first read in the supplied fastq file. If you are assessing single reads only (e.g., read1 data all of uniform length), you should be fine. If you joined your paired end reads your reads are likely of variable read length and you might be in for a little difficulty. You can use my [filter_fastq_by_length.sh](https://github.com/alk224/akutils-v1.2/wiki/filter_fastq_by_length.sh) script to extract reads of a certain size range. I recommend checking the spread of sizes first with [fastq_length_histogram.sh](https://github.com/alk224/akutils-v1.2/wiki/fastq_length_histogram.sh). I usually use [fastq-mcf from ea-utils](https://code.google.com/archive/p/ea-utils/) to filter my data at this point to a uniform length. You will want to turn off quality filtering, skew, and adapter filtering, and set your minimum and maximum length to the same value. You also will want to link your index read(s) to your sequence data to keep things in phase, and split things apart with [fastx_trimmer from fastx_toolkit](http://hannonlab.cshl.edu/fastx_toolkit/commandline.html) afterward.

**Link your 12bp index reads to your sequence data:**  

    concatenate_fastqs.sh index.fq read.fq  

**Use fastq-mcf to trim reads to a uniform 300bp:**  

    fastq-mcf -q 0 -k 0 -l 312 -L 312 n/a index_read.fq -o index_read-mcf.fq  

**Use fastx_trimmer to split your index and read data apart:**  

    fastx_trimmer -i index_read-mcf.fq -o idx.fq -l 12 -Q 33  
    fastx_trimmer -i index_read-mcf.fq -o rd.fq -f 13 -Q 33  

Data [produced at EnGGen](http://www.nau.edu/Merriam-Powell/EnGGen/DNA-Sequencing-and-Other-Services/) for fungi is usually targeting ITS2 with [primers designed by Taylor et al.](http://aem.asm.org/content/82/24/7217.abstract). To avoid secondary structure complications, the first read may be produced from the LSU end. While this is beneficial because of the higher sequence entropy at this end of the amplicon, it also means that your data is reverse-oriented relative to the [UNITE database](https://unite.ut.ee/) as well as to the Hmmer profiles that accompany the [ITSx tool](http://microbiology.se/software/itsx/). In addition this can cause trouble with some taxonomy assigners. To avoid all this headache, proceed with your joining (if desired) and demultiplexing as normal, but after demultiplexing (do it manually with [split_libraries_fastq.py](http://qiime.org/scripts/split_libraries_fastq.html)), reverse-complement your data before moving on to chimera filtering, ITSx filtering and/or OTU picking. Data produced with our universal tailing system is correctly oriented without the extra effort.  

**Split libraries manually with your fastx_trimmer output:**  

    split_libraries_fastq.py -i rd.fq -b idx.fq -m map.txt -o split_libraries -q 19 -r 0 -p 0.95  

Inspect your output BEFORE moving on (see the split_libraries/split_library_log.txt file). If I retain ~30% of my input data, I may decide I am satisfied. However, more data might be easily accessible by trimming your read down a little (less sequence, but better depth). To get a sense of read quality, run your rd.fq file through [fastqc](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/).

**Fastqc command:**  

    fastqc rd.fq  

Navigate to the output folder and click on the .html output. If working on a cluster, download the archive, extract it and then find the .html output. A typical amplicon run looks somewhat in between the [good example](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/good_sequence_short_fastqc.html) and the [bad example](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/bad_sequence_fastqc.html) provided at the fastqc website. The examples provided there are from very short reads which should all be exceptional quality. Amplicon runs are generally no shorter than 2x150 cycles on a MiSeq and deterioration of quality across the read is expected. 2x250 data will have worse quality than 2x150, and 2x300 data the last 100bp are typically complete garbage (even with genomic runs, but especially with amplicons). If you notice that the yellow bars of the quality box plot remains above q20 until base 220, you might try trimming your data to 220 bases and see if you benefit from greater data retention. You will need to process your data to see if you experience a loss in taxonomic accuracy. Conversely, low quality reads may contribute to a higher observance of singletons in the final OTU table (you should remove these!) and by removing the low quality 3' end, you could minimize this effect, thus retaining even more data over the course of the analysis.

When you are happy with your output from the split_libraries_fastq.py step, make a reverse-complement of the output.

**Reverse complement your output, leaving the headers unchanged:**  

    adjust_seq_orientation.py -i seqs.fna -r

**Rename the outputs for downstream use in akutils:**  

    mv seqs.fna seqs_original_orientation.fna  
    mv seqs_rc.fna seqs.fna  

Now you can execute the pick_otus script in akutils, or proceed with your preferred workflow. If using akutils, remember that it will use the [prefix/suffix OTU picker in QIIME](http://qiime.org/scripts/pick_otus.html) for dereplication. Because you reversed your reads, the tail end should now be considered the relatively uniform end. Set the value for prefix to "0" and then set some value for suffix (100 works well most of the time, but longer is OK).

**Run the [akutils configure](https://github.com/alk224/akutils-v1.2/wiki/akutils-configure) utility to adjust prefix and suffix values:**  

    akutils configure  

Alternatively, you can adjust configurable settings one at a time. If akutils is properly installed, tab-autocomplete will help you to correctly enter settings:    

    akutils configure Prefix_length 0  
        (hit enter to accept change)  
    akutils configure Suffix_length 100  
        (hit enter to accept change)  

**[Pick OTUs with akutils](https://github.com/alk224/akutils-v1.2/wiki/akutils-pick_otus) in ITS mode (includes chimera checking and ITSx steps):**  

    akutils pick_otus ITS  

I recommend running this command with a range of similarity or distance values. Swarm d1 often over-splits average Illumina data. I find d3-d5 are usually about right, depending on read length and quality. [See this page for details on running multiple values simultaneously.](https://github.com/alk224/akutils-v1.2/wiki/akutils-pick_otus)

It is optional, but after running pick_otus, you can run the [align_and_tree workflow](https://github.com/alk224/akutils-v1.2/wiki/akutils-align_and_tree). This will NOT produce a valid alignment because of the nature of the ITS region. Therefore, unifrac and PD metrics you obtain with a tree from this step should be considered INVALID! However, I find they are often in agreement with Bray-Curtis and it is interesting to see the trends. Alternatively, you can make use of [ghost-tree](https://github.com/JTFouquier/ghost-tree). Because the default scripts with ghost-tree restrict the output to those sequences that cluster against a database (closed reference only, or the reference component of an open-reference workflow), I wrote [preprocess_otus_for_ghost-tree.sh](https://github.com/alk224/akutils-v1.2/wiki/preprocess_otus_for_ghost-tree.sh) to rename tree tips according to your assigned taxonomy which permits use of denovo output and possibly open-reference output. So far this only works for sure with BLAST-assigned taxonomy. Hopefully I have a chance to test it with UCLUST and RDP assignments sometime soon. The tree you reference is based off of your reference database using the ghost-tree script. I usually copy it to my working directory since I might reformat my database at some point and I want a record of the tree I used with some particular project. Finally, [preprocess_otus_for_ghost-tree.sh](https://github.com/alk224/akutils-v1.2/wiki/preprocess_otus_for_ghost-tree.sh) runs much more quickly than the align_and_tree workflow so it is a big time saver. It may really affect your output so I recommend doing things both ways (with or without a ghost-tree). If you do use a ghost-tree, make sure to adjust your akutils configuration to reference that tree before running the core_diversity workflow.

**Set up your ghost-tree:**  

    preprocess_otus_for_ghost-tree.sh swarm_otus_d1/OTU_tables_blast_taxonomy/005_table.biom ghost-tree.nwk swarm_otus_d1/blast_taxonomy_assignment/merged_rep_set_tax_assignments.txt  

This will produce a new tree within a new directory within the OTU picking directory. In this case, it will be: 

    swarm_otus_d1/ghost-tree_output_005_table/005_table_ghost_tree.nwk  

Adjust your config file to see this tree (or AUTO to use a mafft-alignment tree if you ran align_and_tree workflow):  

    akutils configure Tree swarm_otus_d1/ghost-tree_output_005_table/005_table_ghost_tree.nwk  

If you did not run the align_and_tree workflow, leaving the "Tree" setting at AUTO will not find a tree and no phylogenetic metrics will be generated. You can now run the core_diversity workflow to generate your final output. If working on a cluster, make sure all the correct modules are loaded if you don't install things manually with anaconda or something like that. For more details, see the [slurm usage tutorial](https://github.com/alk224/akutils-v1.2/wiki/slurm-usage).

**Execute the [core_diversity workflow](https://github.com/alk224/akutils-v1.2/wiki/akutils-core_diversity):**  

    akutils core_diversity swarm_otus_d1/OTU_tables_blast_taxonomy/005_table.biom map.txt Category1,Category2,Description 12  

Inspect your output and proceed as necessary.
