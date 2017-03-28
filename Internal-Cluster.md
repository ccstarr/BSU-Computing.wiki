# BSU Internal Cluster

### About SLURM

SLURM (Simple Linux Utility for Resource Management) is software for managing the cluster.

SLURM is a resource manager. This means that you request a certain amount of resources (cores and memory) for a certain period of time. Your request is placed in a queue. When those resources are available, they are allocated to you for your sole use, and your job is run.

SLURM is also a job scheduler. This means that it can rearrange jobs in the queue based on a number of factors to ensure the smoothest running of the system. For a small system like this, it will have not have much effect, but for example short jobs will be given priority over jobs from users who have lots of jobs waiting in the queue.

### Using the Cluster

1. Write your code and test it on your machine

2. Connect to the cluster's login node, named 'purcell'. Use ssh (Linux/OSX) or PuTTY (Windows). If you are outside the BSU network, you must connect to the network using F5/securid first.
Note that your home directory (or your Windows H: drive) is available on the login node and the computing nodes, so there is no need to copy files back and forth.

3. Test your code on the login node by using a small test data set and (for parallel software) no more than 3 cores.

Please note: The login node is for submitting jobs and running small tests ONLY. This node is shared amongst all users. Please do not run long or large jobs on this node.

4. Write a SLURM script.

5. Submit the job to the queue:

        sbatch myscript.txt

### Resource Allocation

When you submit your job, you will be allocated a certain number of cores and a certain amount of memory. Only you will be able to use these resources, and only for the time requested. At the end of your allocated time your job will be forcefully killed (losing any unsaved data) and the resources returned to the scheduler.

The 1TB of memory is divided into 64 blocks of 16,120MB per core. If you request more than 16GB of memory per core, you will be allocated more than one core, for example, if you request 1 core and 50GB of memory, you will be allocated 3 cores. This means that if only 1 core is available, your job will wait in the queue.

### Writing a SLURM Script

An example annotated SLURM script can be found here: https://raw.githubusercontent.com/ccstarr/BSU-Computing/master/SLURM_template.txt

SLURM is configured and resources requested using the #SBATCH statements. For each job you should check and update the top 3 lines as required, and the file also gives a few other options that you may want to set.

You will also need to enter the command(s) that you want the job to run. 

Note that unlike the HPC cluster, there is no need to specify an account or cluster name.

### Sharing with Other Users

If you wish to use a large number of cores or a large amount of memory, consider other users before taking all of the remaining resources. If you are running short jobs (eg less than 1 hour), you are welcome to use all remaining cores - the computer is here to be used, and is designed to run with all cores occupied. But if you are running longer jobs, please leave a few cores available for other people so they don't have to spend too long waiting in the queue. Equally, don't expect the system to always be immediately available - the queueing system is built to get the most use out of our computing resources.

### Modules

Software on the cluster is managed using 'modules'. This allows users to easily load and unload different versions of software. Many major programs will be available by default, but others will need to be loaded manually by users.

Load the latest version of a module:

        module load jags

Load a specific version of a module:

        module load jags/4.2.0

Unload a module (for example, an older version):

        module unload R

Show all modules that are currently loaded:

        module list

Show all available modules
       
        module avail

Search for a module with a given name (will show all modules starting with the characters given):

        module avail R

Further documentation can be found here: http://modules.sourceforge.net/c/module.html

When your job is run on the compute nodes, only a default set of modules will be loaded. If you want any other modules loaded you should add lines to the indicated spot of the SLURM submit script. This includes any modules that you have loaded in a .modules file.

If you find yourself regularly loading modules when you log in, you can add 'module load' commands to a hidden file in your home directory called .bashrc (it should already exist). As this is also used on other machines which don't have the modules command, you should hide any error messages by writing, for example:

        module load jags 2>/dev/null

### Basic SLURM Commands

Show the list of all queued and running jobs

        squeue

Show the number of cores currently in use:

        show-cores

Cancel a running or queued job - you can give either the job number or the job name, but note that the latter will cancel all jobs with that name:

        scancel jobidentifier

Show advanced job information:

        scontrol show job jobnumber

More comprehensive documentation can be found by looking at the 'man' pages or online here: https://slurm.schedmd.com/man_index.html

### Interactive Jobs

If you need to run an interactive ssh session on one of the compute nodes, you can request an interactive job. From the login node, run a command like:

        sintr -n1 -t 1:0:0

When the resources are available, an ssh window will open and you can run commands as you would on any other computer. Remember that after the requested time is up, the session will be forcefully terminated, killing any programs you have running at the time.

If you already have a job running on one of the compute nodes, you can ssh into that node as normal (without using the sintr command), and access all of your allocated resources. But be aware that if, for example, you have only requested one core, your ssh session and any programs you run from it will share that one core with the other task you have running.

### Array Jobs

If you want to run a large number of jobs with the same or similar commands, you want an array job. This can be created by adding a line to your SLURM script of the form:

        #SBATCH --array=1-20%4

The number after the percent sign restricts your task to running at most that many tasks at once (4 tasks simultaneously, in this example). This is optional, but please use it if you are have large arrays or long-running tasks, to ensure that cores remain available for other users.

For array jobs, the resources you request (cores, memory, etc) are for each element of the array, not the total. Also note that if you request multiple cores per task, the limit specifies the number of tasks, not cores.

Your tasks can find out which element number they are by examining the SLURM_ARRAY_TASK_ID environment variable. Within R, this can be read as follows:

        task_id <- as.numeric(Sys.getenv("SLURM_ARRAY_TASK_ID"))

### Job Output

Any output that would normally be written to the terminal (both stdout and stderr) is written to a file named slurm-nnnn.out where nnnn is the job number, created inside the directory from which sbatch was run. If you use the provided example script, you will also get a header giving a few details about the task. Advanced users can modify the bottom section of the SLURM script to edit or remove this header.

### Writing to Disk

You can write files to your home or project space as usual. You can also access your scratch space as usual, but be warned that this is VERY slow and should not be used for high-performance jobs.

Each of the compute nodes has temporary storage space in /local/scratch. There is 2TB of storage here, shared amongst all users. You are welcome to use this for storing temporary data or output. Data stored here is by default readable by other users, and will remain after your job ends, but is not backed up. At the end of each job, ideally in your source code or submit script, please copy any data you want to keep to another location and delete all the files you created. Any data remaining after 30 days may be deleted without warning by the system admins.

If you need to connect to a specific node at a later date to copy or delete data, use sintr with the -w option, for example:

        sintr -w tallis -t 1:0:0

Every job is also allocated temporary disk space in RAM. This is read and written to like normal files, but is stored in RAM, so it is considerably quicker to use. Be warned that any data stored here is deleted when the job exits, so should only be used for temporary data.

The folder is /run/user/uid, where uid is your Linux user ID number. This can be found by typing 'id -u' at the console. For example, if I see 
    $ id -u
    234567
then my folder is /run/user/234567

### Cluster Specifications

Login node: purcell
- 8 cores
- 12GB memory

Compute nodes: elgar, tallis
- Four 'sockets', each holding an Intel Xeon E7-8860 v3
- 64 cores total
- 1 TB total memory, approx 16GB per core
- (No GPU)
