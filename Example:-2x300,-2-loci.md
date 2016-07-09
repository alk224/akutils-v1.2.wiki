# Example: 2x300 sequencing, 2 loci on the same run (16S and ITS2)  

***Wiki in progress 7/8-9/16***  

Here is an example analysis from start to finish. A colleague agreed to let me post the analysis I am doing for him as I work through it here, so it represents real data we hope to one day publish. This analysis encompasses 45 samples from a total of 192 on the run. The other samples belonged to other users who requested the same loci and sequencing mode, but are not of interest to us here. Every sample on the run was sequenced for both 16S V4 (515F-806R) and ITS2 (5.8S_fun-ITS4_Fun). Sequencing was carried out on an Illumina MiSeq running in 2x300 mode. 2x300 sequencing uses MiSeq v3 chemistry compared to 2x250 or 2x150 runs which use v2 chemistry. v3 runs allow for imaging of more of the flowcell surface which results in more reads which is useful when you have many samples, or if you are doubling up your loci. However, 300 base reads are longer than the 16S v4 product (~253bp primer to primer), so we will want to take care to remove 3' primer sequences and use reads that are appropriately sized. This run used separate sequencing primers specific to each locus so the start of each read is just beyond the 5' primer. As well, this run used single-indexing so we may encounter higher levels of PhiX contamination and/or sample cross-talk.  

**Check raw files -- map files and fastqs**  

Here is a screenshot of my Nautilus (File browser in Ubuntu) window listing the contents of my raw_data directory:  
![akutils tutorial](https://github.com/alk224/akutils-v1.2/blob/master/img/Example2x300/tut01.png)  

**Mapping files**  

You can see the essentials are present. Both main fastq reads (read1.fastq, read2.fastq), the indexing fastq (index1.fastq) and map file for each locus (map.16S.txt, map.ITS.txt). Those fastq reads are huge files (13.1GB each). To start, I want to make sure my map files look alright. I will use the word count command (wc) with -l to list the number of lines (should be 45 samples):  

    wc -l map.16S.txt  
    wc -l map.*  
![akutils tutorial](https://github.com/alk224/akutils-v1.2/blob/master/img/Example2x300/tut02.png)  

I first did this specifying the 16S map, and got 46 lines in the file (first line is header). Then I used the glob "*" to read both files at the same time and they are both the same length.  

Next I will peek at the maps with the head command to make sure they are tab-delimited as sometimes LibreOffice saves my map files as comma-separated files if I am not careful enough.  

    head map.16S.txt  
    head map.ITS.txt  
![akutils tutorial](https://github.com/alk224/akutils-v1.2/blob/master/img/Example2x300/tut03.png)  

**Fastqc to check raw qualities**  

Looks good, as did the other one (not shown here). Next I want to get a sense of the raw fastq data. To do this I will use [fastqc](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/). If you don't know fastqc, you should try it out. Here is the very simple syntax:  

    fastqc read1.fastq  
    fastqc read2.fastq  
![akutils tutorial](https://github.com/alk224/akutils-v1.2/blob/master/img/Example2x300/tut04.png)  

Fastqc will report progress at 5% increments. As I mentioned, these are large files so I will do something else for a bit while these process (~15 minutes). To process the second read, I opened a second terminal and started fastqc on read2 simultaneously:  
![akutils tutorial](https://github.com/alk224/akutils-v1.2/blob/master/img/Example2x300/tut05.png)  

When fastqc is done, it will deposit a directory for each read as well as a .zip archive of the same result (handy if you need to email to your PI or a collaborator). In this screenshot I have also expanded the read_fastqc directory to reveal the fastqc_report.html file within:  
![akutils tutorial](https://github.com/alk224/akutils-v1.2/blob/master/img/Example2x300/tut06.png)  

Open fastqc_report.html in a browser. There will be a separate file for each read that you should inspect. Fastqc is meant mainly for genomic sequencing data whereas amplicon data has plenty of nuance that will cause fastqc to flag several portions of your reads for quality issues. This is normal, and you should simply pay attention to quality here. Even though fastqc indicates there are quality issues with these reads, I am quite comfortable moving forward from here:  

**Read 1 quality**  
![akutils tutorial](https://github.com/alk224/akutils-v1.2/blob/master/img/Example2x300/tut07.png)  

**Read 2 quality**  
![akutils tutorial](https://github.com/alk224/akutils-v1.2/blob/master/img/Example2x300/tut08.png)  

First notice that read 2 has lower quality than read 1. This is perfectly normal. Also notice the x-axis scale is not linear, so that precipitous drop in quality near the end is actually over a bit of distance with respect to the entirety of the read. Keep in mind this is just a starting place, and at this point we just want to know what the overall quality of the run is. My sense is these data are pretty nice and I will be able to use most of the reads. Some of the 3' low quality comes from sequencing through the 16S data (~50% of the run), so primer removal will improve upon the quality seen here. Read joining will further "rescue" some of the lower quality bases by alignment consensus.  

**Primer removal**  

Use the [akutils primer_file](https://github.com/alk224/akutils-v1.2/wiki/akutils-primer_file) command to get the reverse/complemented primer sequences from the akutils primer database and start the removal of primers from the 16S component:  

    akutils primer_file  

When I have done this for both primers, I get the following output:  
![akutils tutorial](https://github.com/alk224/akutils-v1.2/blob/master/img/Example2x300/tut09.png)  

The order of primers in the file here is important. Since we are doing directional primer removal (removing the rev/comp primer sequence used to produce read 1 from the tail of read 2 and vice versa), the primer name that corresponds to the first read must be first in the primer file. In this case, 515F was used to produce the first read, and 806R was used to produce the second read.

Now I can issue the command to remove 16S primers. Remember to issue the command first with no arguments to bring up [strip_primers usage](https://github.com/alk224/akutils-v1.2/wiki/akutils-strip_primers):  

    akutils strip_primers  
    akutils strip_primers 13 read1.fastq read2.fastq index1.fastq  
![akutils tutorial](https://github.com/alk224/akutils-v1.2/blob/master/img/Example2x300/tut10.png)  

This will take a while, but since the primers have already been read into the command, I can delete the existing primer file and get the ITS2 primers removing at the same time by building a new primer_file.txt:  

    rm primer_file.txt  
    akutils primer_file  
![akutils tutorial](https://github.com/alk224/akutils-v1.2/blob/master/img/Example2x300/tut11.png)  

Note the order of primers here. In our lab we sequence ITS2 in a "reverse direction" which reads from the LSU position first (ITS4_Fun), and from the 5.8S position second (5.8S_Fun).

Now remove ITS2 primers as well (exact same command as for 16S):  

    akutils strip_primers 13 read1.fastq read2.fastq index1.fastq  
![akutils tutorial](https://github.com/alk224/akutils-v1.2/blob/master/img/Example2x300/tut12.png)  

The end of the output gives me runtime for each data set. This is often important information to know if you are requesting resources on a computing resource (such as Monsoon at NAU). Here we see the 16S ran for about 45 minutes while the ITS ran for about 51 minutes:  

*16S:*  
![akutils tutorial](https://github.com/alk224/akutils-v1.2/blob/master/img/Example2x300/tut13.png)  

*ITS:*  
![akutils tutorial](https://github.com/alk224/akutils-v1.2/blob/master/img/Example2x300/tut14.png)  

The times are about equivalent, reassuring me that the loci are distributed proportionally across the run (~50% 16S or ITS). The ITS ran a little longer implying greater depth, but the primer sequences were longer, so maybe that incurred additional computational time. I am happy with this result and will move on.  



***Next revision start here***  
**Check results of primer removal by generating length histograms of fastqs**  

In the last output you may also have noticed where it says, "Zero empty fastq records found". In a previous version of this script which utilized fastq-mcf for primer/adapter removal, I would sometimes wind up with fastq entries where there should be a sequence and associated qual scores, but there was none. There was the header and the interleaving "+" character on the third line, but no bases or quals. The first time I saw this it was just 5 reads, so I used grep to identify the offending fastq headers and manually removed them from the reads. The next time I saw this it was many many thousands and I had to write a portion into my script to filter the empty records while keeping everything in phase (reads within sets of fastq files must be in the same order). I recently (late June, 2016) rewrote the strip_primers to use cutadapt instead of fastq-mcf and have not had any empty records, though I do see reads that are very short, which is part of the reason it is useful to perform the next step, inspecting the distribution of read lengths following primer removal.

First, list the current contents of the raw_data directory:  

    ls -l  
![akutils tutorial](https://github.com/alk224/akutils-v1.2/blob/master/img/Example2x300/tut15.png)  

This shows the new directories where the strip_primers output resides. Navigate into these directories (I have two terminal windows open that I am working from, one for each locus):  

    cd strip_primers_out_515Frc-806Rrc/  
    cd strip_primers_out_5.8S_Funrc-ITS4_Funrc/  

And list the contents of those directories (only showing 16S, but you should do it for both):  

    ls -l  
![akutils tutorial](https://github.com/alk224/akutils-v1.2/blob/master/img/Example2x300/tut16.png)  

You can see a log file there, which you should inspect. It has a bunch of lines because it contains your output from the cutadapt command which provides quite a bit of detail about what occurred during trimming. There is also a little amount of detail from the akutils strip_primers command including the primers used and the runtime. 

Use cat to view the log file (adjust command to your own file name):  

    cat log_strip_primers_20160708_0633PM.txt  


*Will continue wiki construction soon! (7/9/16)*  



