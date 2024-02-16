This is a quick guide to setting up new &Uacute;aMITgcm jobs. We will assume you have an example setup available (below we will use `MISOMIP_999`). Various examples can be found in the [GitHub repository](https://github.com/knaughten/UaMITgcm/tree/archer2/example).

### 1. Local copies
Make a copy of the example setup on your Compile-machine and Run-machine, and rename appropriately, e.g.   
`cp -r <Run-Machine>:<path_to_UaMITgcm>:<UaMITgcm_repository>/example/MISOMIP_999 <Run-Machine>:<path_to_UaMITgcm>/cases/MISOMIP_001`.

### 2. Specify variables
Set some variables specific to your filesystem (all within the `MISOMIP_001` directory):
#### For Compile-Machine:
compile_ua.sh: MATLAB_PATH, REPO_DIR, UA_BUILD, UA_SOURCE
#### For Run-Machine:
mitgcm_run/scripts/case_setup: MITGCM_ROOTDIR   
run_coupler.sh: REPO_DIR, MIT_SOURCE   
run_ua.sh: MCR   
config_options.py: expt_name, work_dir, budget_code

### 3. Setup MITgcm:
Go to Run-Machine.   
`python setup_mit_misomip.py`   
`cd mitgcm_run/scripts`   
`./compile.sh`   
`./prepare_run.sh`   
`cd ../../`

### 4. Setup Ua:
Go to Compile-Machine.   
`./compile_ua.sh`   
`scp Ua <Run-Machine>:<path_to_UaMITgcm>/cases/MISOMIP_001/ua_run/`      
Go back to Run-Machine.   
`cp ua_custom/MISOMIP_999-RestartFile.mat ua_run/MISOMIP_001-RestartFile.mat`   
(note this will get overwritten during simulations.)

### 5. Run the model:
`sbatch --export=ALL -A n02-xxxxxx ./run_coupler.sh`
where xxxxxx is your unique budget code. Check your account on the SAFE portal to find out what budgets you have access to.

 

