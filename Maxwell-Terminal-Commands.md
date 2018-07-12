# Intro
This page contains information about the various commands that we use to run Maxwell from the command line. 

# Activity Log
## Notes on current progress with dates

7/12/2018 - It appears that the current command 'machinelist num=' isn't working properly with the Fulton scheduler causing the simulation to be run on just four cores rather than the specified number. Today I tried to simulate a charged particle on 100 cores with  2 GB per core. However the simulation terminated in error after a few minutes due to a lack of memory. If the simulation was running properly, this would not have happened because we should be getting 200 GB or RAM and the simulations ran on the server with 16 GB of RAM for hours. 