#### Table of Contents  
[Storage space](#disk-space)  
[Useful commands](#useful-bash-commands)  
[Cloning UaMITgcm](#cloning-uamitgcm)

***

# Storage space
When you log in to ARCHER2, the default directory will be `/home/n02/n02/$LOGNAME`. This space is backed up, but storage is limited. Only use this for important files or local software installs. You can use `cd $HOME` to navigate to your home directory.

Model code that is stored elsewhere (github, ...), model input files and model output should be stored in the `/work` partition: `/work/n02/n02/$LOGNAME`. Note that this space is not backed up.

You might find it useful to add a symbolic link to your `/work` partition in your `/home` directory: `ln -s /work/n02/n02/$LOGNAME /home/n02/n02/$LOGNAME/work`. This allows you to access your work partition through `cd $HOME/work`.

***

# Useful bash commands
Consider adding the following variables and shortcuts to your `$HOME/.bashrc` file
* A shortcut to access the top directory of the work partition:  
`export WORK=/home/n02/n02/$LOGNAME/work`

* Deal with general python stuff:  
`export PYTHONUSERBASE=$WORK/.local`  
`export PATH=$PYTHONUSERBASE/bin:$PATH`  

* Consider adding a line that adds the UaMITgcm python library to your path:  
`export PYTHONPATH=$PYTHONPATH:$WORK/UaMITgcm/UaMITgcm_source/MITgcm_67g/utils/python/MITgcmutils`  

* Some usefull shortcuts to check job status, account status and disk quota:  
`alias qtop='squeue -u $LOGNAME -a -l'`   
`alias accounts='sacctmgr show assoc where user=$LOGNAME format=account%20,user'`  
`alias quota='lfs quota -h -u $LOGNAME $WORK'`  

***

# Cloning UaMITgcm


