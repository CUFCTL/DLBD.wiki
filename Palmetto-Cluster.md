# Palmetto Cluster

If you already have a Palmetto account created, skip this step.  If you have not yet gained access to Palmetto, please go to [Palmetto Cluster](http://www.palmetto.clemson.edu/palmetto/) to request an account.


## Logging into Palmetto
Once you have an account, you can log in with your Clemson username and password.  To log into palmetto simply use the following command:
```
# Log into Palmetto (without X-forwarding)
ssh <username>@user.palmetto.clemson.edu
```
```
# Log into Palmetto (with X-forwarding)
ssh -X <username>@user.palmetto.clemson.edu
# OR (if -X doesn't seem to work with displaying)
ssh -Y <username>@user.palmetto.clemson.edu
```

This should log you onto the Palmetto Cluster and you should see the following:

```
Last login: Fri Jan 27 11:18:13 2017 from 96.163.21.198.tigernet.wifi.dyn.clemson.edu
 -----------------------------------------------------------------------------
       Welcome to the PALMETTO CLUSTER at CLEMSON UNIVERSITY

   * Email ithelp@clemson.edu with questions or to report problems.

   * Quarterly maintenance periods:  late May (followed by Top 500 benchmark),
     early August, late November and early Feb.  Email will be sent
     before each period with details of cluster availability.

   Documentation and sample programs:
         User guide:  http://www.palmetto.clemson.edu/palmetto
    Sample programs:  https://github.com/clemsonciti/palmetto-examples
       Cluster load:  http://head.palmetto.clemson.edu/stats/
            Jupyter:  https://www.palmetto.clemson.edu/jupyterhub/docs

   Useful commands:
     module avail             - list software packages
     qstat -xf jobid          - check status of jobid
     qstat -Qf queuename      - check status of queuename
     checkquota               - check your disk quota
     checkqueuecfg            - check general workq max running limits
     cat /etc/hardware-table  - list node hardware: ram,cores,chip,etc.
     qpeek                    - look at running job's stdout or stderr
     whatsfree                - see what type of nodes are free right now

   Palmetto "office hours" are every Wednesday 8am-11am Barre Hall room 2138

   Please do not use /home as your PBS working directory. This impacts
   performance for everyone. Jobs with /home as working directory
   may be killed as performance deteriorates.

   DO NOT RUN JOBS/PROGRAMS/TESTS ON THE USER LOGIN NODE.
   THEY WILL BE TERMINATED WITHOUT NOTICE. NO EXCEPTIONS.
   Use qsub -I to get an interactive node.
```

## File Transfers
Without special methods, it is impossible to view images/non-text data on the Palmetto Cluster.  For this reason, an FTP/SFTP client is needed for viewing result images or other data that you would like to visualize.  The easiest way to transfer data from the cluster to your machine for viewing is [FileZilla](https://filezilla-project.org/).  Other FTP/SFTP clients are available; however, this is most likely the easiest software to use and is compatible with most operating systems.  For those more inclined to perform command line file transfer, you can also simply use the following command to retrieve data from Palmetto:

```
scp <username>@user.palmetto.clemson.edu:<directory-of-file>/<filename> <local-machine-destination>
```

Add information about installing and using software on Palmetto Cluster.