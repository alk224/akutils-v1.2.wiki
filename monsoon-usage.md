# Using akutils on the Monsoon Compute Cluster at NAU  

[The monsoon high performance computing (HPC) resource at NAU](https://nau.edu/hpc/) provides a high capacity resource to the NAU community. You can use akutils on monsoon, but you may require some additional steps to get everything working correctly. akutils is designed primarily around use in Ubuntu linux (14.04). Monsoon runs CentOS and is up to v6.7. Most command line commands are the same, though a few are absent or a different version. 

**To call commands, you must load the correct module(s)**  
If you want to run QIIME on monsoon, you need to call the correct module. This is where an environment like monsoon becomes really handy because you could call older versions of QIIME if you need for some reason, or just run the latest one. To call a module, use the module load command. If you don't know which, you can use the module avail command to list all available modules.

    module load [some_module]  
    module avail  

![akutils tutorial](https://github.com/alk224/akutils-v1.2/blob/master/img/tutorial42.png)  

Module avail lists everything that is available and the list is quite long (screenshot is just a snippet). Unfortunately you cannot pipe the output to grep for easy searching, but you can use the tab key if you know generally what you are looking for. If looking for which versions of QIIME are available, you could type the module load command with "q" and then double tap the [tab] key to show potential autocompletion results:  

    module load q  

![akutils tutorial](https://github.com/alk224/akutils-v1.2/blob/master/img/tutorial43.png)  

You can see which options are available. I wouldn't choose the one with the "broke" label. I typically run qiime/1.9.1. But I almost never call this module by hand unless I need to check my syntax. Typically I am running akutils which calls each command for me. To do this, I run the [slurm_builder.sh](https://github.com/alk224/akutils-v1.2/wiki/slurm_builder.sh) script from akutils to produce a file to submit via sbatch to run a job. This script will produce output which should call all the modules I need, but it is good to check these over sometimes. Next we will set up a job to run the "akutils test" command.  

**Navigate into the QIIME_test_data_16S directory:**  

    cd ~/QIIME_test_data_16S/  

If you don't have this directory, go to your home directory and clone the repository.  

    cd  
    git clone https://github.com/alk224/QIIME_test_data_16S.git  

**Call slurm_builder.sh (from within the test data directory):**  

    slurm_builder.sh  

This takes you into the interactive slurm_builder script.  

![akutils tutorial](https://github.com/alk224/akutils-v1.2/blob/master/img/tutorial44.png)  

Answer "yes" to start producing your script.  

Enter a name. No spaces. Here I am entering "akutils_test":  

![akutils tutorial](https://github.com/alk224/akutils-v1.2/blob/master/img/tutorial45.png)  

Leave minutes and RAM at default by hitting enter rather than entering a new value:  

![akutils tutorial](https://github.com/alk224/akutils-v1.2/blob/master/img/tutorial46.png)  

Change the number of CPUs to 6 so that your job starts more quickly. This is accomplished because you would be requesting relatively few resources which helps your priority in the queue:  

![akutils tutorial](https://github.com/alk224/akutils-v1.2/blob/master/img/tutorial47.png)  

Leave the partition as "all" (most of the old partitions are no longer active). Just hit enter, and the script will exit with some useful output:  

![akutils tutorial](https://github.com/alk224/akutils-v1.2/blob/master/img/tutorial48.png)  

List the contents of the script with the cat command. You will need to adjust the command for your own script since slurm_builder.sh imposes a time/date stamp on your script:    

    cat slurm_script_20160707-1208PM.sh  

![akutils tutorial](https://github.com/alk224/akutils-v1.2/blob/master/img/tutorial49.png)  

You can see all of the modules are loaded for running akutils commands and the various settings for running on the cluster are present, but there still is no command for running your job. Next we will echo your command into the script. You could just open the script with an editor such as nano and type your command in, but then you lack the advantage of bash autocompletion in avoiding spelling errors while constructing your command. Rather, you should call the module you need to run the command on the command line to build your command and send the text to the file with an append redirect. Since akutils doesn't require a module, you can skip that right now. Instead, type akutils te and then hit the [tab] key:  

    akutils te[tab]  

![akutils tutorial](https://github.com/alk224/akutils-v1.2/blob/master/img/tutorial50.png)  

Bash autocompletion extends this to akutils test for you:  

![akutils tutorial](https://github.com/alk224/akutils-v1.2/blob/master/img/tutorial51.png)  

At this point do NOT hit [enter]. Instead, use your [home] key (most PC keyboards, some macs) to take your cursor back to the start of the line. Then type 'echo "' where the quote is up against akutils:  

![akutils tutorial](https://github.com/alk224/akutils-v1.2/blob/master/img/tutorial52.png)  

Next use your [end] key to take you back to the end of the line, then type '" >> slu[tab]' to complete your script name:  

![akutils tutorial](https://github.com/alk224/akutils-v1.2/blob/master/img/tutorial53.png)  

Now hit [enter] and then use cat to view your script contents again:  

![akutils tutorial](https://github.com/alk224/akutils-v1.2/blob/master/img/tutorial54.png)  

You can see the "akutils test" command has been added to the last line of the script (appended). Now submit your job to the queue with sbatch:  

![akutils tutorial](https://github.com/alk224/akutils-v1.2/blob/master/img/tutorial55.png)  

You can check the status of your job with squeue. My job started right away and has already run for a minute:  

![akutils tutorial](https://github.com/alk224/akutils-v1.2/blob/master/img/tutorial56.png)  

If I check my email there is a note from the slurm queue about my job starting:  

![akutils tutorial](https://github.com/alk224/akutils-v1.2/blob/master/img/tutorial60.png)  

You can also look at the output file with cat or tail to view job progress. This works best when your scripts have decent logging functions. I like to use the watch command with n1 (every second refresh) to tail the last 40 lines of the output to monitor job progress:  

    watch -n1 tail -40 output_slurmjob_akutils_test.txt  

![akutils tutorial](https://github.com/alk224/akutils-v1.2/blob/master/img/tutorial57.png)  

![akutils tutorial](https://github.com/alk224/akutils-v1.2/blob/master/img/tutorial58.png)  

The output appears a little mangled because akutils outputs text formatting with tput to make the standard output nicer to view. You can take advantage of this by using an editor such as less to parse the formatting (-R argument) while you view the text:  

    less -R output_slurmjob_akutils_test.txt  

![akutils tutorial](https://github.com/alk224/akutils-v1.2/blob/master/img/tutorial59.png)  

You can permanently set less to parse this output by adding the following lines to your ~/.bashrc file:  

    # Get color support for 'less'  
    export LESS="--RAW-CONTROL-CHARS"  

You can modify your bashrc with the nano text editor:  

    nano ~/.bashrc  

After you make changes to this file, you need to source it to set up your new environment:  

    source ~/.bashrc  

Eventually your job will complete, and slurm will alert you via email how it finished. Exit code 0 means nothing unexpected happened. Other exit codes probably indicate some kind of problem you will need to address. My email indicates exit code 0:  

![akutils tutorial](https://github.com/alk224/akutils-v1.2/blob/master/img/tutorial61.png)  

And if I view the output file I can see that things seem to have completed normally:  

![akutils tutorial](https://github.com/alk224/akutils-v1.2/blob/master/img/tutorial62.png)  

**.qiime_config file -- IMPORTANT!!!**  

The first time I ran this script while writing this tutorial things didn't go exactly as planned. A QIIME script was throwing an error, and I wouldn't expect the average user to be able to figure out which one or why. The culprit is the .qiime_config file in my home directory. Each of us has one specific to our monsoon account and you can modify this as you need. Most people seem to need to make some changes. Here is a screenshot of my (functional) .qiime_config file:  

![akutils tutorial](https://github.com/alk224/akutils-v1.2/blob/master/img/tutorial63.png)  

A few settings are specific to the user (temp_dir, working_dir). Set these to something in your scratch directory as mine are above.

Other settings are general and necessary (qiime_scripts_dir, python_exe_fp, cloud_environment, cluster_jobs_fp, blastall_fp, blastmat_dir). Make sure yours are set like mine if using qiime/1.9.1 module.

The rest tell QIIME where to find certain database files (template_alignment_lanemask_fp, pynast_template_alignment_fp, pynast_template_alignment_blastdb, assign_taxonomy_reference_seqs_fp, assign_taxonomy_id_to_taxonomy_fp). This is fine if you always are analyzing the same kind of data, but when you want to specify your database files these settings override the arguments passed to the actual commands through akutils. I assume you can delete these lines altogether, but I opted to leave the lines there but remove the setting. My script was breaking because one of these files the .qiime_config file pointed to was non-existent. Had my script not broken, I may have continued assuming that I was actually running my data against the files in my akutils settings (or even if I manually passed the file via a QIIME command) rather than realizing that the .qiime_config file is overriding my command arguments.

**More Monsoon tips and tricks:**  

Count how many jobs are currently pending and/or running:  

    squeue | wc -l  

List your jobs (pending or running):  

    squeue -u $USER  

        -- you can run as is or replace $USER with your userid  

Send data to monsoon with scp:  

    scp <file_to_send> <userid>@monsoon.hpc.nau.edu:/path/to/destination/  

        -- <file_to_send> is what you want to go to monsoon
        -- <userid> is your login ID for monsoon
        -- target destination must alread exist
        -- get /path/to/destination/ by navigating there and running "pwd"  

Retrieve data from monsoon with scp:  

    scp <userid>@monsoon.hpc.nau.edu:/path/to/data.tar.gz  

        -- <userid> is your login ID for monsoon  
        -- If you have many files, make your data into an archive for efficiency  

**More monsoon resources:**  

[Request monsoon account](https://nau.edu/hpc/monsoon-account-request-form/)  
[Monsoon FAQ page](https://nau.edu/hpc/faq/)  
[Monsoon documentation page](https://nau.edu/hpc/docs/)  
[Ganglia - monsoon resource consumption visualizations](http://siris.hpc.nau.edu/ganglia/)  