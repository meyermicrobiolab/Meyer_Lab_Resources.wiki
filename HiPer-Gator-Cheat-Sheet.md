### Running a script
     sbatch script_to_test.txt
   
### Get Job IDs
     squeue -A
Shows the IDs for all jobs run by the **entire lab** as denoted by the -A flag
      
     squeue -u [user]

Shows the job IDs for an **individual** user as denoted by the -u flag, replace user with your own username

### Cancel a job
     scancel [jobid]
Where the [jobid] is the job you want to cancel