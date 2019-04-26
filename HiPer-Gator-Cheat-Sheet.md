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