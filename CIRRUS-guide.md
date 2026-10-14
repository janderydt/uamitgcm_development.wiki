:warning:  **Answers to all your CIRRUS questions are most likely found on the [documentation pages](https://docs.cirrus.ac.uk/user-guide/introduction/).**

*** 

#### Table of Contents  
[Storage space](#disk-space)  
<!--- --->
[Extra Python packages](#extra-python-packages)  
<!--- --->
[Useful bash commands](#useful-bash-commands)  
<!--- --->
[Setting up SSH keys](#ssh-keys)  
<!--- --->
[MATLAB Compiler Runtime](#matlab-compiler-runtime)     
<!--- --->
[Cloning &Uacute;aMITgcm](#cloning-&uacute;amitgcm)
<!--- [Variables and modules for MITgcm](#variables-and-modules-for-mitgcm) --->
[Enabling access to development experiments](#development-experiments)

***

# Storage space
When you log in to CIRRUS, the default directory will be `/home/n02/n02/$LOGNAME`. This space is backed up, but storage is limited. Only use this for important files or local software installs. You can use `cd $HOME` to navigate to your home directory.

Model code that is stored elsewhere (github, ...), model input files and model output are best stored in the `/epccfs` partition (this is the equivalent to /work on ARCHER2): `/epccfs/n02/n02/$LOGNAME`. Note that this space is not backed up.

You might find it useful to add a symbolic link to your `/epccfs` partition in your `/home` directory: `ln -s /epccfs/n02/n02/$LOGNAME /home/n02/n02/$LOGNAME/work`. This allows you to access your work partition through `cd $HOME/work`.

***

# Extra Python packages

Certain &Uacute;aMITgcm features require python packages that do not come with the default Cray distribution. Install xmitgcm and MITgcmutils using the instructions provided [here](https://docs.cirrus.ac.uk/user-guide/python/#installing-your-own-python-packages-with-pip). In particular, you will need to set up your virtual python environment, and install the packages using `python -m pip install xmitgcm` and `python -m pip install MITgcmutils`. If you are using xmitgcm to convert your MITgcm output from binary to NetCDF, you will also need the Python packages xarray and netCDF4. You can do a local install with `python -m pip install xarray` and `python -m pip install netcdf4`. It might also be good to source the virtual python environment at login, by adding a line to your `.bashrc` file, as detailed [here](#useful-bash-commands).

***

# Useful bash commands
Cirrus does not currently read the $HOME/.bashrc file, but it does read the $HOME/.bash_profile file, so, if you wish to read a $HOME/.bashrc file, you can add the following to your $HOME/.bash_profile file (or create one, if it doesn't exist):
`if [ -f $HOME/.bashrc ]; then`
`        . $HOME/.bashrc`
`fi`

Consider adding the following variables and shortcuts to your `$HOME/.bashrc` file
* A variable to access the top directory of the work partition:  
`export WORK=/epccfs/n02/n02/$LOGNAME`

* A line to load the python modules and personal environment.  
`module load cray-python`.   
`source /epccfs/n02/n02/$LOGNAME/path_to_your_environment/bin/activate`.  
Alternatively, you can load the modules and source the environment each time you run &Uacute;aMITgcm.  
Then add the following lines to deal with general python stuff:  
`export PYTHONUSERBASE=$WORK/.local`  
`export PATH=$PYTHONUSERBASE/bin:$PATH`  
`export PYTHONPATH=$PYTHONUSERBASE/lib/python3.9/site-packages:$PYTHONPATH`. 
Note that you will need to adjust the last line depending on your version of python. Version 3.9 works fine.

* Some useful shortcuts to check job status, account status and disk quota:  
`alias qtop='squeue -u $LOGNAME -o "%.10j %.8i %.9P %.5D %.10T %.8M %.11l"'`   
`alias accounts='sacctmgr show assoc where user=$LOGNAME format=account%20,user'`  
`alias quota='df -h PWD'`  

***
# SSH keys

The &Uacute;aMITgcm source code and example configuration are stored on [GitHub](https://github.com/knaughten/UaMITgcm). The easiest way to work with GitHub repositories on ARCHER2 is through SSH. You will need to generate an SSH key on ARCHER2 and add it to the ssh-agent first. Follow instructions on the [GitHub website](https://docs.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) if you are unsure how to do that (be careful to follow the Linux instructions). Then add the newly generated SSH public key to your GitHub account following instructions [here](https://docs.github.com/en/github/authenticating-to-github/adding-a-new-ssh-key-to-your-github-account). Note that you won't be able to install xclip as instructed in step 1, so just navigate to the `~\.ssh` folder and use `vim` (or any other favourite editing tool) to copy the content of the public key to your clipboard and across to GitHub.

*** 

# MATLAB Compiler Runtime

To run &Uacute;aMITgcm on ARCHER2 you require a compiled version of the &Uacute;a MATLAB code and an installation of the MATLAB Compiler Runtime (MCR). The following steps will guide you through the installation of MCRv2025a on CIRRUS, which is compatible with the &Uacute;a beta branch. Note that the CIRRUS libraries might also support older/newer versions of Matlab. This would only be advised if your &Uacute;a code relies on an older/newer release. You can check [here](https://uk.mathworks.com/products/compiler/matlab-runtime.html) for the path to the appropriate release.  

### Installation:  
* Download and unzip the MATLAB Runtime installation package:  
`wget "https://ssd.mathworks.com/supportfiles/downloads/R2025a/Release/1/deployment_files/installer/complete/glnxa64/MATLAB_Runtime_R2025a_Update_1_glnxa64.zip" $HOME/`     
`unzip $HOME/MATLAB_Runtime_R2025a_Update_1_glnxa64.zip -d $HOME/MATLAB_Runtime_temp`  
* Make a new installation directory:  
`mkdir /epccfs/n02/n02/$LOGNAME/MCR_2025a`  
* If you have an active X-window, run `./install` (no `sudo` needed) from `$HOME/MATLAB_Runtime_temp` and specify `/epccfs/n02/n02/$LOGNAME/MCR_2025a` as the installation directory
* If you do not have an active X-window to interact with MATLAB dialog boxes, installation can be done in silent mode. There are several options. The default command is:  
`./install -mode silent -agreeToLicense yes -destinationFolder /epccfs/n02/n02/$LOGNAME/MCR_2025a -tmpdir /epccfs/n02/n02/$LOGNAME/tmp`  
This is rather wasteful on disk space because it will install all the toolboxes you are licensed for, whereas &Uacute;a only requires the core MATLAB install. (Note: the Optimization and Machine Learning toolboxes might be required for optional features.) To limit the silent install to the required toolboxes only, download and save [mcr_R2025a_installer_input.txt](https://github.com/janderydt/UaMITgcm_development/wiki/files/mcr_R2025a_installer_input.txt) in your `$HOME/MATLAB_Runtime_temp` directory, edit the file to reflect the path of your destinationFolder, and use the following command to execute the install:  
`./install -inputFile $PWD/mcr_R2023b_installer_input.txt`. 
* You can remove `MATLAB_Runtime_R2025a_Update_1_glnxa64.zip` and `$HOME/MATLAB_Runtime_temp`

***

# Cloning &Uacute;aMITgcm

Once you have set up your [SSH keys](#ssh-keys), you can clone the &Uacute;aMITgcm repository into an appropriate local folder as follows:  
`git clone -b archer2 --recursive git@github.com:knaughten/UaMITgcm.git local_dir`
An appropriate local directory could be `/work/n02/n02/$LOGNAME/uamitgcm/uamitgcm_archer2`. Note that this command clones the archer2 branch. The master branch contains other example setups that were created for simulations on ARCHER, but these are currently incompatible with ARCHER2. Note that the recursive clone will automatically add a range of &Uacute;a and MITgcm releases as submodules to your git directory. Example experiments will require different releases, as shown in [this Table]().   

Once you cloned the &Uacute;aMITgcm repository, you will need to update the `mitgcm_python` and (when applicable) `xmitgcm` submodules, which are linked in the tools folder. From your local &Uacute;aMITgcm directory (e.g. `/work/n02/n02/$LOGNAME/uamitgcm/uamitgcm_archer2`), run   
`git submodule update --remote tools/mitgcm_python`

If you accidentally update all submodules (MITgcm,...) to the latest version, then just cd into each submodule that's tied to a particular commit, get the specific commit hash from the GitHub links, and then run `git checkout abcdefgh` where abcdefgh is the commit hash.

***

<!--- Variables and modules for MITgcm

Specific information on how to compile and run MITgcm on ARCHER2 can be found [here](https://docs.archer2.ac.uk/research-software/mitgcm/). In particular, note that you are advised to set the environmental variables

`export MITGCM_ROOTDIR=$WORK/UaMITgcm/MITgcm_67s`   
`export PATH=$MITGCM_ROOTDIR/tools:$PATH`   
`export MITGCM_GENM_FLAGS= #  is replaced by create_case (may be empty)`   
`export MITGCM_FFLAGS='' # '' is replaced by create_case (may be empty)`   
`export MITGCM_OPT=$WORK/UaMITgcm/example/dev_linux_amd64_gfortran_archer2`
 
and load the programming and NetCDF modules

`module load PrgEnv-gnu`   
`module load cray-hdf5-parallel`   
`module load cray-netcdf-hdf5parallel`

It is best to execute the above commands in a separate script prior to building and/or starting a slurm job to run the model. An example can be found in the `example/MISOMIP_999/run_mitgcm/scripts` folder in the archer2 branch.--->


# Development experiments

Some other experiments you might find useful:
`git clone git@github.com:janderydt/UaMITgcm_development.git local_dir`
An appropriate local directory could be `/work/n02/n02/$LOGNAME/uamitgcm/uamitgcm_development`.

***

