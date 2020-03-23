## UD [Wiki](http://docs.hpc.udel.edu/abstract/caviness/caviness) page of Caviness

## Log into Caviness
```
ssh yourudid@caviness.hpc.udel.edu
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
PATH=/opt/shared/anaconda/5.2.0-python2/bin:$PATH
PATH=/opt/shared/slurm/17.11.8/bin:$PATH
PATH=/opt/shared/singularity/2.5.1/bin:$PATH
PATH=/opt/shared/matlab/r2018a/bin:$PATH
PATH=/opt/shared/r/3.5.1/bin:$PATH
PATH=/opt/shared/gcc/8.1.0/bin:$PATH
PATH=/opt/shared/cmake/3.11.3/bin:$PATH
PATH=/opt/shared/openmpi/3.1.1-intel/bin:$PATH
PATH=/work/cbbi/sw/fsl/5.0.11/bin:$PATH
PATH=/work/cbbi/sw/fsl/5.0.11/etc/fslconf:$PATH                                                                       


export 
# Setup a fancy shell command prompt: @TODO these modifications hide useful information. I would recommend to delete them from the docs. 

prompt1="\[\e[0;33m\][\A]\[\e[0m\]" # Display the time in the bash prompt
prompt2="\[\e[1;39m\]\u@\h:\W\$\[\e[0m\] " # Add username@host:dir$
PROMPT_COMMAND='PS1="\[\e[1;37m\e[44m\]${project_name}\[\e[0;0m\]${prompt1}${prompt2}"'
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
vpkg_require anaconda
source activate cbbi
workgroup cbbi
source  ${FSLDIR}/etc/fslconf/fsl.sh 

```
Do the same thing of `.bashrc`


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

Note: ALWAYS log into a session using `tmux` before you run the code to ensure that if something happen (computer logged off, went to sleep, shutdown, etc.) your process continue running. Otherwise, you will loose your job. 

## Run fmriPrep on Cluster
`workgroup -g cbbi`

`salloc --gres=gpu --mem 64G `

`vpkg_require singularity `

`singularity run --cleanenv --bind /work/cbbi/sw/freesurf/freesurfer/:/var/license /work/cbbi/qlab/images/fmriprep-20.0.3.simg {targetBidsFilesPath} {targetDerivativeFilesPath}  participant --fs-license-file /var/license/licence.txt`

Note: this freesurfer license is under the name of Hassan Baker. We need a QLAB license. Also, you may change the allocated resources in step 2 to what you need. 

## Managing Python Packages

You can use `anaconda` to install python packages. First, we need to import anaconda: 

` vpkg_require anaconda/5.2.0:python2`

OR

` vpkg_require anaconda/5.2.0:python3`

Note that we have two different versions for Python2.X and Python3.X.

Second, we need to create a Virtual Environment for Anaconda. This is necessary since each group needs to import their own packages separately on their own scope. 

`conda create --name cbbi   ` 
**TODO**: I assume this should happen once, so I already created this env for all `cbbi` member. However, I noticed that the environment was created on my home directory. @Reader: please ignore this command and proceed to the next one. If it breaks, please let @bakerhassan know. 

Then, we need to activate this env by the command: 

`source activate cbbi`

Then, you install the package you need using the following command:

` conda install -c anaconda {packageName}`

Tip: it's better to search the package name in Anaconda repo so you can precisely address the package name. Sometimes Python packages have different names and needs more parameters to download. 


Note: Anaconda contains the majority of Python packages but sometimes you won't find them in the Anaconda repo.

Note: If you manage your python packages with Anaconda, then that Anaconda's Virtual Env should always be active. A simple way to find if  Anaconda's Virtual Env is active is seeing this in the command line:

`(<pre> <b>cbbi</b> </pre>) [(cbbi:{userName})@login00]$`


Caution: If you want to experiment new packages. For instance, want to use a beta version of Numpy package, don't install packages in the same env. Instead duplicate another env from `cbbi` using this command:

`conda create --name {{testingEnvName}} --clone cbbi`

