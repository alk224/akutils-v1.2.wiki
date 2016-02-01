### akutils tutorial  

This tutorial assumes you have this [test data repository](https://github.com/alk224/QIIME_test_data_16S) in place. If you used the [akutils_ubuntu_installer](https://github.com/alk224/akutils_ubuntu_installer), this repository was automatically cloned for you. You will be guided through a typical workflow in QIIME (Caporaso et al., 2010) using the framework of akutils (Krohn, 2015).

**Use the help pages!**  
 1) Type any akutils command with no argument (or the wrong number of arguments) and you will see a usage screen.  
 2) You can call command-specific help with -h or --help for all commands.  
 3) Help pages have been migrated to the [akutils wiki](https://github.com/alk224/akutils-v1.2/wiki). All commands are listed in the sidebar.  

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





**References:**

Caporaso JG., Kuczynski J., Stombaugh J., Bittinger K., Bushman FD., Costello EK., Fierer N., Peña AG., Goodrich JK., Gordon JI., Huttley GA., Kelley ST., Knights D., Koenig JE., Ley RE., Lozupone CA., McDonald D., Muegge BD., Pirrung M., Reeder J., Sevinsky JR., Turnbaugh PJ., Walters WA., Widmann J., Yatsunenko T., Zaneveld J., Knight R. 2010. QIIME allows analysis of high-throughput community sequencing data. Nature methods 7:335–6.

Krohn A. (2015). akutils: Facilitating analyses of microbial communities through QIIME. Zenodo. 10.5281/zenodo.18615

McDonald D., Price MN., Goodrich J., Nawrocki EP., DeSantis TZ., Probst A., Andersen GL., Knight R., Hugenholtz P. 2012. An improved Greengenes taxonomy with explicit ranks for ecological and evolutionary analyses of bacteria and archaea. The ISME journal 6:610–8.

Walters WA., Caporaso JG., Lauber CL., Berg-Lyons D., Fierer N., Knight R. 2011. PrimerProspector: de novo design and taxonomic analysis of barcoded polymerase chain reaction primers. Bioinformatics 27:1159–61.

Werner JJ., Koren O., Hugenholtz P., DeSantis TZ., Walters WA., Caporaso JG., Angenent LT., Knight R., Ley RE. 2012. Impact of training sets on classification of high-throughput bacterial 16s rRNA gene surveys. The ISME journal 6:94–103.