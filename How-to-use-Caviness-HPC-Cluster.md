## UD [Wiki](http://docs.hpc.udel.edu/abstract/caviness/caviness) page of Caviness
## [Why and how to use hpc](https://hpc-carpentry.github.io/hpc-intro/)

## Set up your ssh config file to enable X forwarding
* type `vi ~/.ssh/config`
* press the key i to enter the insert mode
* copy and paste the following into your config file (removing pre-existing information)
* after replace `yourudid` with your own id, press ESC.
* then type :wq! and press enter.
```
Host cavi
 Hostname caviness.hpc.udel.edu
 User yourudid
 ForwardX11 yes
 ForwardX11Trusted yes
```
note: if you are using putty on a PC, check out this [link](http://ocean.stanford.edu/courses/ESS141/PuTTY/). 

## Log into Caviness
```
ssh cavi
enter your ud password
workgroup --cd --group cbbi
```
## Check your storage quota
`my_quotas`

## Edit your .bashrc file
`vi ~/.bashrc`
* press the key i to enter the insert mode
* copy and paste the following into your .bashrc file (removing pre-existing information)

```
# User specific aliases and functions
PATH=/work/cbbi/sw/fsl/5.0.11/bin:$PATH
PATH=/work/cbbi/sw/fsl/5.0.11/etc/fslconf:$PATH                                                                       

if [ -f /etc/bash_completion ]; then
    . /etc/bash_completion
fi

# Aliases
alias ls="ls --color=auto"
```

* Press ESC, type `:wq` to save the .bashrc.
* Source the updated .bashrc file
`source ~/.bashrc`

add the following lines to `~/.bash_profile`:

```
export PATH
export FSLDIR=/work/cbbi/sw/fsl/5.0.11  
workgroup -g cbbi                                                                              
vpkg_require anaconda
source activate cbbi
source  ${FSLDIR}/etc/fslconf/fsl.sh 
```

apply what you've done for `.bashrc` on `.bash_profile`


## Use the Queuing system
SLURM (with some PBS compatibility functions) is the queueing system that is being used. SLURM has many capabilities that are extremely helpful in an HPC context. Teaching SLURM is beyond the scope of this intro document. Please familiarize yourself with the numerous tutorials on the web. Here is an example:

SLURM primer: http://www.nccs.nasa.gov/primer/slurm/slurm.html#quickstart

SLURM summary: http://slurm.schedmd.com/pdfs/summary.pdf

SLURM commands in relation to other batch managers: http://slurm.schedmd.com/rosetta.pdf


## Using tmux
tmux enables you to run a process in the background so when you exist your *session*, it will keep running. tmux *attaches* and *detaches* processes. Attach means create/get back to a session, detach means to leave the session but keeps it running. 

1. Attach a session: 
`tmux new -s {session_name} -d` in case you want to create a session. `-d` means detach, which means create a session without attaching it. 
`tmux attach-session -t {session_name}` in case you want to get back to another session.
2. Detach a session:
`tmux detach`
3. See all sessions:
`tmux ls`

Note: exit is different than detach. Exist will kill the session, detach will keep it in the background. So when you want to leave a session and want to keep it running, don't type `exit`
## Importing software: 

You can import software using `vpkg_require` command. For instance, `vpkg_require matlab`,  `vpkg_require anaconda` and so on so forth. 

## Use Matlab interactive GUI desktop
After you logged into the Caviness, type the following:
```
salloc --mem=32GB --time=01:00:00 --x11 -N1 -n1 --partition=_workgroup_
vpkg_require matlab
matlab &
```
More information about how to use Matlab on Caviness is available [here](https://docs.hpc.udel.edu/software/matlab/caviness).

## Allocate Resources
When you logged in to the Caviness, you will see the node you are in like:
`(cbbi:{username})@login00 `, which means you are in the login node. Login node is only for login and other light management work. You shouldn't run code on this node since isn't dedicated to heavy computations. So you need to allocate a node for your job. UD divides resources to different group so ensure you are logged into `cbbi` group. To allocate a resource: 
```salloc --gres=gpu --mem 64G ``` 
This command tells Caviness to allocate a GPU node with 64G. Then you will see something like this: 

```
salloc: Pending job allocation 6965931
salloc: job 6965931 queued and waiting for resources
salloc: job 6965931 has been allocated resources
salloc: Granted job allocation 6965931
salloc: Waiting for resource configuration
salloc: Nodes r00g01 are ready for job
```
And you will be logged into that node with the mentioned specifications. If there are no resources available you will see the terminal stucks on the second last line. You need to communicate with the group to free a resource or you may contact HPC. 

Note: ALWAYS log into a session using `tmux` before you run the code to ensure that if something happen (computer logged off, went to sleep, shutdown, etc.) your process continue running.