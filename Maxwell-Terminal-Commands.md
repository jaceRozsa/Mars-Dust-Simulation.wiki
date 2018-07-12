# Intro
This page contains information about the various commands that we use to run Maxwell from the command line. 

# Command and Explanation
## Current Command:
ansysedt -ng -logfile -batchoptions " 'Maxwell 3D/HPCLicenseType'='POOL' 'Desktop/ProjectDirectory'='/fslhome/jrozsa2/mxwll_wksp' 'Desktop/syslib'='/apps/ansys-em/19.1/AnsysEM19.1/Linux64/syslib' 'Desktop/userlib'='/apps/ansys-em/19.1/AnsysEM19.1/Linux64/userlib' 'Desktop/PersonalLib'='/fslhome/jrozsa2/mxwll_wksp/PersonalLib' " -distributed -machinelist num=100 -batchsolve ~/mxwll_wksp/board_2.aedt

## Explanation: 
'ansysedt -ng -logfile': ansysedt denotes the ansys executable. The path to this executable must first be added to the machine's PATH. This is done on marylou by using the 'module load ansys-em/19.1' command. -ng means 'No GUI' and -logfile requires the program to write it's output to a file that is automatically placed in the workspace unless a separate file is specified. 

'-batchoptions " '...' "': This command is used to change various Maxwell settings that are usually accessed through the Tools->Options section in the GUI. The first option sets the Maxwell high performance computing (HPC) license to 'POOL', which is essential because that is the type of license that we have and this enables us to run the simulation over multiple cores. The next three options tell the program where the system, user, and personal libraries are. The system and user libraries are crucial and in a predetermined location but the personal libraries are created in the location designated upon running the command. 

'-distributed': Enables high performance computing. 

'-machinelist num =100': Tells the program the number of cores that it will be spread across. Machinelist num is supposed to be able to integrate with a job scheduler. Currently the command is set to run across 100 cores. This can be changed but the number of cores must be the same as what is specified in the sbatch script that is written for marylou. 

'-batchsolve /path/to/project/file': The command used to designate that you are solving an analysis setup that is already saved in a project.    

# Activity Log
## Notes on current progress with dates
7/12/2018 - It appears that the current command '-machinelist num=' isn't working properly with the Fulton scheduler causing the simulation to be run on just four cores rather than the specified number. Today I tried to simulate a charged particle on 100 cores with  2 GB per core. However the simulation terminated in error after a few minutes due to a lack of memory. If the simulation was running properly, this would not have happened because we should be getting 200 GB or RAM and the simulations ran on the server with 16 GB of RAM for hours. 