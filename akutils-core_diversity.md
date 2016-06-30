
### akutils core_diversity - run the akutils core_diversity workflow  

**Usage (order is important):**  

    akutils core_diversity <input> <mapping_file> <comma_separated_categories> <processors_to_use>  
    
    <input> can be any of the following:  

        help            detailed help  
        table.biom      an input table (non-normalized)  
        table           an input table prefix  
        OTU_tables/     an input table directory  
        ALL             will process all tables three directories down  

**Inputs:**  

    table.biom          -- An input table. Should be non-normalized. Will attempt to  
                        generate normalized tables if not present (CSS transformation).  
    table               -- A input table prefix (without extension). Will process  
                        any tables named thusly three directories down.  
    OTU_tables/         -- A input directory containing OTU tables.  
    ALL                 -- Will look for and process all tables found three directories  
                        down (e.g. in OTU tables directories from pick_otus output).  
    help                -- This useful help screen.  

**Mapping file:**  

Your QIIME-formatted metadata mapping file.  

**Comma-separated categories:**  

A list of categories from your mapping file. A single comma is allowed between
each category (no spaces). akutils will attempt to validate supplied categories
against your supplied mapping file. To list available metadata categories, run:

    mapcats.sh <mapping_file>	

**Processors to use:**  

An integer value. The number of CPU cores to utilize.  

***

## Example output  

**Html front page with collapsible panels:**  
![core diversity html output](https://github.com/alk224/akutils-v1.2/blob/master/img/akutils_core_div_output.png)  
  
**Links to run summary data:**  
![Run summary links](https://github.com/alk224/akutils-v1.2/blob/master/img/run_summary_data.png)  

**Summary counts comparing OTUs to taxonomic assignments:**  
![OTU summary data by taxon](https://github.com/alk224/akutils-v1.2/blob/master/img/summary_data_by_taxon.png)  

**Automatic extraction of representative sequences to fasta files:**  
![fasta file links with counts](https://github.com/alk224/akutils-v1.2/blob/master/img/fasta_links.png)  

**Automatic alignment of multi-OTU taxon assignments with Mafft:**  
![mafft links](https://github.com/alk224/akutils-v1.2/blob/master/img/mafft_links.png)  

**Mafft alignment example:**  
![mafft alignment example](https://github.com/alk224/akutils-v1.2/blob/master/img/mafft_aln.png)  

**Taxonomic plots by category:**  
![taxonomic plots by category](https://github.com/alk224/akutils-v1.2/blob/master/img/taxa_plots_by_cat.png)  

**Beta diversity output includes stats, 2D/3D PCoA, 3D NMDS, and boxplots:**  
![beta diversity output](https://github.com/alk224/akutils-v1.2/blob/master/img/beta_div_output.png)  

**Group significance analysis at OTU level and different taxonomic levels:**  
![group significance output](https://github.com/alk224/akutils-v1.2/blob/master/img/group_significance.png)  

**Alpha diversity output includes stats and plots for each category:**  
![alpha diversity output](https://github.com/alk224/akutils-v1.2/blob/master/img/alpha_diversity.png)  

**Additional automatic output via Phyloseq (trees, network):**  
![phyloseq output](https://github.com/alk224/akutils-v1.2/blob/master/img/phyloseq_panel.png)  

**Example tree output using Phyloseq and R graphics:**  
![phyloseq tree](https://github.com/alk224/akutils-v1.2/blob/master/img/phylum_tree.png)  

**Example network output using Phyloseq and R graphics:**  
![phyloseq network](https://github.com/alk224/akutils-v1.2/blob/master/img/network.png)  
