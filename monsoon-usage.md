# Using akutils on the Monsoon Compute Cluster at NAU  

[The monsoon high performance computing (HPC) resource at NAU](https://nau.edu/hpc/) provides a high capacity resource to the NAU community. You can use akutils on monsoon, but you may require some additional steps to get everything working correctly. akutils is designed primarily around use in Ubuntu linux (14.04). Monsoon runs CentOS and is up to v6.7. Most command line commands are the same, though a few are absent or a different version. 

**To call commands, you must load the correct module(s)**  
If you want to run QIIME on monsoon, you need to call the correct module. This is where an environment like monsoon becomes really handy because you could call older versions of QIIME if you need for some reason, or just run the latest one. To call a module, use the module load command. If you don't know which, you can use the module avail command to list all available modules.

    module load <some_module>  
    module avail  

![akutils tutorial](https://github.com/alk224/akutils-v1.2/blob/master/img/tutorial42.png)  

Module avail lists everything that is available and the list is quite long (screenshot is just a snippet). Unfortunately you cannot pipe the output to grep for easy searching, but you can use the tab key if you know generally what you are looking for. If looking for which versions of QIIME are available, you could type the module load command with "q" and then double tap the tab key to show potential autocompletion results:  

    module load q  

![akutils tutorial](https://github.com/alk224/akutils-v1.2/blob/master/img/tutorial43.png)  

You can see which options are available. I wouldn't choose the one with the "broke" label.




**Monsoon tips and tricks:**  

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