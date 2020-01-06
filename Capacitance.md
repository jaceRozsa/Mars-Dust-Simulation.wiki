1. Open Maxwell3D
2. Create structures. This is personal preference on how to create them, but this is how I do it based upon the origin and using variables.
  a. Create the first plate on (0,0,0) extending in the positive X, Y, and Z directions. Set variables for the height, 
  width, and length. (Variables are set by going to the Project tab and finding Project Variables. Hit Add.) Typical plate 
  thickness is .03556mm. Material is copper.
  b. After creating the first plate, duplicate the plate along the Y and Z axis creating the length of one PCB and the 
  opposite PCB electrodes, respectively. Duplicate so that it creates every other electrode. This will make it easier to 
  assign an excitation later on.
  c.Create another plate between the first and third to create the opposite electrode. Duplicate like before. 
  d.Create trace in a similar manner. Use project variables for ease of modifying.
  e.Create the PCB boards using FR4 Epoxy as the material. Use project variables. 
  f.Create a large vacuum region around the entire project. I used absolute offset for X and Y at 75mm and absolute 
  position for Z at 75mm. This is somewhat arbitrary but create a large surrounding region.
3. Select your ground plates and ground trace under model in the project tree. 
  a. Right click and add an excitation. Assign a voltage of 0V. 
4. Repeat the previous step with your sensing plates and trace but with a voltage of 1V.
5. In the project manager, go to Analysis, right click, and select Add Solution Setup. 
  a. Set Maximum Number of Passes to 40 and under Convergence, change Refinement Per Pass to 65%.
6. In the project manager, go to Parameters, right click, select Add, and select Matrix. 
  a. Include both the grounding and sensing excitations in the matrix.
7. Run the solution (takes around 14 passes running for 8 minutes).
  a. Capacitance measurements can be seen by right clicking the Matrix and seeing solution or through the Solution tab 
     itself.
8. If you would like to create E fields on the structure, go to Draw and select Plane. 
  a. Create a plane wherever you wish on the structure. I usually choose somewhere centered.
9. With the plane selected in the project tree, right click Field Overlay in the Project Manager.
  a. Select Fields, E, E_Vector. Or whatever field you would like to plot. Click done.


