Please follow the steps below to set up a difference resolution s2s run once the resolution for each component is decided.

Step 1: Create grid_spec.nc file for the coupled model.

Step 2: Create Initial conditions for subcomponents:  
    * Atmosphere model FV3 ICs  
    * ocean model MOM6 ICs  
    * Ice model CICE6 ICs  
    * Wave model WW3 ICs  

Step 3: Set up model configurations  
    * set up variables in nems.configure  
    * set up variables in model_configure   
    * set up namelist variables for FV3  
    * set up namelist variables for MOM6  
    * set up namelist variables for CICE6  
    * set up namelist variables for WW3  

Step 4: Set up run cases
    * copy fixed files
    * copy model configuration files
    * Copy job script

Step 5: compile the code

Step 6: submit job

Step 7: check results 