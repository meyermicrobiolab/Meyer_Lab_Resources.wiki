Our lab's research computing subscription supports a directory at /ufrc/juliemeyer/.
Each lab member will have a home directory at /ufrc/juliemeyer/[user].
Your user name is the same as your gatorlink id.

### Running a script
     sbatch script_to_test.txt
   
### Get Job IDs
     squeue -A juliemeyer
Shows the IDs for all jobs run by the **entire lab** as denoted by the -A flag (where juliemeyer is the lab directory name)
      
     squeue -u [user]

Shows the job IDs for an **individual** user as denoted by the -u flag, replace [user] with your own username

### Cancel a job
     scancel [jobid]
Where the [jobid] is the job you want to cancel

### UFRC investment limits
Our research computing investment has limits on the amount of memory we can use. If one member is using the full memory ~60gb allotted for our investment on a running script, no new jobs for our lab group will start until the first job is finished. Thus, communication and collaboration among the lab members is important. The maximum wall time (on one script) for our group investment is 31 days. If you have memory intensive jobs like metagenome assembly with >50 million reads and binning MAGs on merged assemblies, you can use "burst", which allows you up to 100gb of memory, but a max wall time of 4 days. For more information, see [UFRC page on quality of service](https://help.rc.ufl.edu/doc/Account_and_QOS_limits_under_SLURM). You can customize the job-name to fit the task that you are performing. The "%j" will insert the unique jobid so each of your output files (the log and error files) with have the jobid.

An example of SLURM script header for using our regular investment with maximum memory and wall time:

```#!/bin/bash
#SBATCH --job-name=map_binsanity_%j
#SBATCH --output=map_binsanity_%j.log
#SBATCH --error=map_binsanity_%j.err
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user juliemeyer@ufl.edu
#SBATCH --nodes 1
#SBATCH --mem-per-cpu=60gb
#SBATCH --time=31-00:00:00

#
pwd; hostname; date

cd $SLURM_SUBMIT_DIR
```

An example of SLURM script header for using the "burst" quality of service with maximum memory and wall time:

```#!/bin/bash
#SBATCH --job-name=map_binsanity_%j
#SBATCH --output=map_binsanity_%j.log
#SBATCH --error=map_binsanity_%j.err
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user juliemeyer@ufl.edu
#SBATCH --nodes 1
#SBATCH --mem-per-cpu=100gb
#SBATCH --time=4-00:00:00
#SBATCH --account=juliemeyer
#SBATCH --qos=juliemeyer-b

#
pwd; hostname; date

cd $SLURM_SUBMIT_DIR
```


# HPG storage limits
We have a storage limit on HiPer Gator of **2 TB for the entire group**. It is very important not to use the hpg as long term storage! When we get raw sequencing data from ICBR, it will be backed up on the lab's external hard-drive. If you need to keep important intermediate files, please back them up on an external hard drive when you no longer need immediate access to them. The best way to move large files is with globus. You can set up an external hard drive as a globus endpoint and transfer files directly from hpg to the external hard drive, without downloading to your computer. See UFRC wiki on [how to use globus](https://help.rc.ufl.edu/doc/Globus) (you get a free account with your gatorlink id). It is fine to keep files on hpg if you are still working on them, but use compression whenever possible. Many bioinformatics tools will use .fastq.gz files as both input and output, so don't gunzip if you don't need to do so.