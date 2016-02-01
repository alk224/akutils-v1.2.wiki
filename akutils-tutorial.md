### akutils tutorial  

This tutorial assumes you have this [test data repository](https://github.com/alk224/QIIME_test_data_16S) in place. If you used the [akutils_ubuntu_installer](https://github.com/alk224/akutils_ubuntu_installer), this repository was automatically cloned for you. You will be guided through a typical workflow in QIIME (Caporaso et al., 2010) using the framework of akutils (Krohn, 2015).

**Use the help pages!**  
 1) Type any akutils command with no argument (or the wrong number of arguments) and you will see a usage screen.  
 2) Use autocomplete with your tab key. Autocomplete is enabled for akutils commands, so you can type "akutils" and then double-tap the tab key to see available options.  
 3) You can call command-specific help with -h or --help for all commands.  
 4) Help pages have been migrated to the [akutils wiki](https://github.com/alk224/akutils-v1.2/wiki). All commands are listed in the sidebar.  

**Run the workflow test once before you start the tutorial.**  
The test data includes a miniaturized version of the Greengenes database (McDonald et al., 2012) and everything is initially compressed. The initial workflow test will unpack all test data.

**Navigate to the test data folder for this tutorial.**  

    cd ~/QIIME_test_data_16S

**Always preserve your raw data.**  
Don't change the raw data folder. Instead, make a copy to work from (with recursive copy command), naming your working directory "tutorial":

    cp -r raw_data/ tutorial  

**Add database files to your working directory:**  
You will need a reference database for assigning taxonomy (97* files), a chimera reference for chimera removal (gold.fa), a template alignment for pynast alignment (core_set_aligned.fasta.imputed), and a lanemask file to filter a resulting alignment for tree construction (lanemask_in_1s_and_0s). All of these files are in the "gg_database" folder with the rest of the test data.

    cp -r gg_database/ ./tutorial/

**Add primer sequence files to your working directory:**  
These reside in the "resources" directory. One is for use with the format_database command, and the other for strip_primers. First make a new directory in your working directory and then copy the primer files to that new directory.

    mkdir ./tutorial/resources
    cp ./resources/primers* ./tutorial/resources/

**Navigate into your new tutorial directory and list the files:**  

    cd tutorial/  
    ls -l  

You can see there are 4 files here. An index file (idx.trim.fastq), two files for paired end reads (r1.trim.fastq, r2.trim.fastq), and a QIIME-formatted mapping file (map.mock.16S.nodils.txt). There is also the database directory (gg_database) and the new directory you made for the primers file (resources). You are now ready to start processing data.

**Format your database for your region of study:**  
This is not always done, but it is good practice and probably reduces computational requirements while improving accuracy (faster and better!). Werner et al. (2012) showed that even with the very short reads they had at the time there is systematic improvements to results. If you work with the 16S v4 region  (515f-806r) and you use an unmodified greengenes database, ~90% of the sequence you are referencing is non-target. What is happening during this step is that you are providing a file with primers to compare against your database, PrimerProspector (Walters et al., 2011) extracts the region of interest, then some bash magic compiles the result into a usable format. We will not be using a phylogenetic tree at this time.

    cp ./resources/primers_515F-806R.txt ./gg_database/  
    cd ./gg_database/  

Try calling the format_database script with no arguments. For all akutils commands, this will display a concise usage screen.

    akutils format_database  

Now issue the command to format the database:

    akutils format_database 97_rep_set_1000.fasta 97_taxonomy_1000.txt primers_515F-806R.txt 250 ./  

This will take the reference fasta, "97_rep_set_1000.fasta" and associated taxonomy file, "97_taxonomy_1000.txt" and use the primer data in "primers_515F-806R.txt," format the database with 250 base synthetic read lengths (515f-806r is ~253bp total), and output the results into the same directory.

The output message says there are several databases containing either in silico amplicons, forward reads, reverse reads, or a combination of all three (composite). I typically use the composite result since some databases (e.g. UNITE) may not have enough sequence to generate a reasonable number of in silico amplicons. By combining amplicon and read data, you will have a more complete database.

Change directory back up to the tutorial directory:

    cd ..  

**Establish your akutils configuration with your new database files:**  
Run the akutils configuration utility. It is interactive, so will ask explicitly for the information it needs. When it asks for local, global, or rebuild, choose "local." When it asks if you want new or copy, choose "new." Note the location of your new database files and add them to the configuration (use absolute paths).

    akutils configure

Files will be at (change $HOME to actual path):  
Reference: $HOME/QIIME_test_data_16S/tutorial/gg_database/515f_806r_composite.fasta  
Taxonomy: $HOME/QIIME_test_data_16S/tutorial/gg_database/515f_806r_composite_taxonomy.txt  
Chimeras: $HOME/QIIME_test_data_16S/tutorial/gg_database/gold.fa  
Alignment_template: $HOME/QIIME_test_data_16S/tutorial/gg_database/core_set_aligned.fasta.imputed  
Alignment_lanemask: $HOME/QIIME_test_data_16S/tutorial/gg_database/lanemask_in_1s_and_0s
CPU_cores: Enter number of processors you wish to use

Hit enter at the rest of the fields to leave them unchanged.

You can check the contents of a config file by running:

    akutils print_config


**Remove primer sequences from your data BEFORE analysis:**  
Again, not always done, but good practice. The test data are from 2x150 MiSeq data, so don't actually have residual primers. If using a longer read mode with shorter products, you might sequence through the primer at the 3' end. This is synthetic sequence you shouldn't use in any comparison since it could be the result of a mismatch. Even worse, index and flowcell sequences are right behind it which could create spurious clustering as you pick OTUs. This script uses fastq-mcf from ea-utils (Aronesty, 2011) to remove primer sequences, some bash magic to keep things in phase, and [fastx toolkit](http://hannonlab.cshl.edu/fastx_toolkit/index.html) to provide the final output.

    akutils strip_primers resources/primers.16S.ITS.fa r1.trim.fastq r2.trim.fastq idx.trim.fastq  

**Remove PhiX contamination from your data:**  
This might not be strictly necessary, but it can be a shock to realize that your demultiplexed data contains more than your sample data due to systematic issues with Illumina sequencing. PhiX is the control sequence used on Illumina sequencers and must be used in higher quantity with amplicon runs. During index reads, PhiX produces no signal and nearby clusters can generate enough signal to be read at the PhiX positions resulting in such data contamination. Filtering your data by taxonomic content probably is enough to get rid of it, but this script doesn't take too long, ensures it is all gone, and quantifies the amount of contamination in the data. Nelson et al. (2014) took measures to remove PhiX in their optimization of amplicon analysis, and Mukherjee et al. (2015) revealed that failure to do this by numerous investigators resulted in genomic assemblies rife with PhiX contamination, thus erroneous genome sequences.


**References:**

Aronesty E. (2011). ea-utils: Command-line tools for processing biological sequencing data. http://code.google.com/p/ea-utils

Caporaso JG., Kuczynski J., Stombaugh J., Bittinger K., Bushman FD., Costello EK., Fierer N., Peña AG., Goodrich JK., Gordon JI., Huttley GA., Kelley ST., Knights D., Koenig JE., Ley RE., Lozupone CA., McDonald D., Muegge BD., Pirrung M., Reeder J., Sevinsky JR., Turnbaugh PJ., Walters WA., Widmann J., Yatsunenko T., Zaneveld J., Knight R. (2010). QIIME allows analysis of high-throughput community sequencing data. Nature methods 7:335–6.

Krohn A. (2015). akutils: Facilitating analyses of microbial communities through QIIME. Zenodo. 10.5281/zenodo.18615

McDonald D., Price MN., Goodrich J., Nawrocki EP., DeSantis TZ., Probst A., Andersen GL., Knight R., Hugenholtz P. (2012). An improved Greengenes taxonomy with explicit ranks for ecological and evolutionary analyses of bacteria and archaea. The ISME journal 6:610–8.

Mukherjee S., Huntemann M., Ivanova N., Kyrpides NC., Pati A. (2015). Large-scale contamination of microbial isolate genomes by Illumina PhiX control. Standards in Genomic Sciences 10:1–4.

Nelson MC., Morrison HG., Benjamino J., Grim SL., Graf J. (2014). Analysis, optimization and verification of Illumina-generated 16S rRNA gene amplicon surveys. PloS one 9:e94249.
Walters WA., Caporaso JG., Lauber CL., Berg-Lyons D., Fierer N., Knight R. (2011). PrimerProspector: de novo design and taxonomic analysis of barcoded polymerase chain reaction primers. Bioinformatics 27:1159–61.

Werner JJ., Koren O., Hugenholtz P., DeSantis TZ., Walters WA., Caporaso JG., Angenent LT., Knight R., Ley RE. (2012). Impact of training sets on classification of high-throughput bacterial 16s rRNA gene surveys. The ISME journal 6:94–103.