### slurm usage

**Use the slurm utility for submitting jobs on a cluster**

[The cluster at NAU (monsoon)](https://nau.edu/hpc/) uses slurm for job management, so my default slurm script appears thusly:

    #!/bin/bash  
    #SBATCH --job-name=undefined  
    #SBATCH --output=dirpath/std_err.txt  
    #SBATCH --ntasks=1  
    #SBATCH --time=30  
    #SBATCH --mem-per-cpu=12000  
    #SBATCH --workdir=dirpath/  
    #SBATCH --partition=all  
    #SBATCH --hint=memory_bound  
    #SBATCH --cpus-per-task=32  
    #SBATCH --mail-type=ALL  

    ## Prepare software environment by loading needed modules.  If running  
    ## on a system besides the monsoon cluster at NAU, you should change  
    ## the modules that load here to match what is available in your  
    ## computing environment.  "module avail" should offer a list of  
    ## modules that you can use.  

    module load qiime  
    module load usearch/6.1.544  
    module load itsx/1.0.10  
    module load smalt/0.7.6  
    module load ea-utils/1.1.2-537  
    module load fastx_toolkit/0.0.14  
    module load hmmer/3.1b1  
    module load mafft/7.187  
    module load vsearch/1.1.3  
    module load fasttree/2.1.7  
    module load R  

    ## Run workflow script as saved.  Enter any commands you wish to run  
    ## below here.    

If working on monsoon at NAU, you can generate a script just like this with the [slurm_builder.sh command](https://github.com/alk224/akutils-v1.2/wiki/slurm_builder.sh). It is interactive and will ask for all the important information. By default, it will email the account associated with your monsoon user ID (abc123@nau.edu). The produced file will have a date and time stamp. Make sure to execute slurm_builder.sh ONLY within the directory in which you intend to execute it. This is because some of the paths are specific to the working directory when you run it. If you copy a slurm script to another directory, the output and working directory will still reference the original location.

After your script is built, type out a command that you wish to execute, but do NOT hit enter:

    akutils pick_otus ITS  

Then work around that command to redirect it as text, appending your slurm script:

    echo "srun akutils pick_otus ITS" >> slurm_script_20160214-0135PM.sh  

When you are sure your command is ready for execution, submit it with sbatch:

    sbatch slurm_script_20160214-0135PM.sh  

This will produce an output with your job ID:

    Submitted batch job 3681931

You can check the status of your job(s) like this (substitute your userID for abc123):

    squeue -u abc123

If your job has not started, maybe there are a lot of jobs in the queue. Get a count of queued jobs like this:

    squeue | wc -l

For a graphical representation of cluster load, look at the ganglia site: http://siris.hpc.nau.edu/ganglia/?r=hour&cs=&ce=&m=load_one&s=by+name&c=&tab=m&vn=&hide-hf=false  

If you find a problem and need to cancel your job, reference the job ID and use scancel:

    scancel 3681931

If you have other questions, email the super duper mega excellent support team. The email is on the [NAU HPC page](https://nau.edu/hpc/).

Happy slurming!!
