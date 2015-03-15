## Progress
For progress updates / reports on tasks, visit [this link.](https://docs.google.com/a/ualberta.ca/document/d/1hW_Qb8Bh2U_vQin1wRPNeUzF6E1-_WQwzydetCWXSSA/edit)

## Legend
* [X] Marks a task as done.
* [ ] Marks a task as not done.


### Project Tasks For Week 3 (March 15 - 21)
1. [ ] Meet with Nassim to go over dual quaternion skinning, then see if we can change pinocchio to use that instead. 

2. [ ] Integrate a blending weight, so that we will be able to blend the results of linear blend skinning with that of dual quaternion skinning.

3. [ ] Try to identify knee, shoulder, and elbow joints on a skeleton. Then, only apply the blended result of dual quaternion skinning + LBS on those joints, while using LBS on other joints.

4. [ ] Implement pausing pinocchio and showing the time during the animation so we can fairly compare different screenshots of different techniques.

5. [ ] Implement setting fixed camera angles to also use for fare comparisons.

### Project Tasks For Week 2 (March 7 - 14)
1. [X] Get Pinocchio compiling. If unable to do so, emergency meeting for a change of plans.

2. [ ] Find a metric to measure quality other than human perception. Do by Saturday. Ideas: performance, ie. time taken for skinning; mesh comparison using tool Polymeco [Silva et al. 2005] to measure the geometric
and normal deviation between each of the meshes generated. Code in this / these metrics(s) (eg. if skinning time is a metric, modify the code to record skinning time and output it).

3. [X]  If the code is able to compile, change the spot in the code we think is the LBS algorithm to see if we were right. Slightly modifying the algorithm should produce messed up results. Take a screenshot of the changed code and the resulting effect.

4. [ ] Decide on one of the algorithm changes from last week, and modifying the code to implement it. Record the results, and write what changes to the algorithm were made.

5. [ ] For each of the four test models, each member skins it, and takes screenshots at specific moments during the animation where candy wrapper artifacts are occurring. These moments should be predefined (maybe code to take a screenshots at specific times if possible?) These will be the base images used for comparison. This should be done by Tuesday, March 9. Each member should be using the model they chose during last week's project tasks.

### OR 

1. [ ] Look to see if there's any automatic rigging scripts for either blender and 3DS max. Decide on either 3DS max or blender. Do by Saturday evening, March 6, 2015.

2. [ ] Find a metric to measure quality other than human perception. Do by Saturday. Ideas: performance, ie. time taken for skinning; mesh comparison using tool Polymeco [Silva et al. 2005] to measure the geometric
and normal deviation between each of the meshes generated.

3. [ ] Create a test model cylinder in either 3ds max or blender. Create a skeleton for it, and embed it manually. This will be our base testing subject. 

4. [X] Set up the wiki in the github repo to put our progress in and to show the TA updates. This should be done by Friday, March 5.	

5. [ ] Obtain evidence of some of the defects of Linear Blend Skinning by skinning the test cylinder model and then take screen shots of the collapsing joints / candy wrappers observed. This should be done by Tuesday, March 9. 

6. [ ]  Begin coding. Create stub functions we think will be needed, and try implementing a function that given a mesh and a skeleton, finds all the vertices of the mesh and all the bones / joints of the skeleton.


### Project Tasks For Week 1 (March 2 - 6)

1. [X] Use pinocchio to skin a character. Each group member must skin one character and show the TA.

2. [X] Read over the code and understand what each module does. All members must do this. Then find the module(s) in which the character skinning is done (the code we’ll be modifying).

3. [X] Each member will choose one test model to be used for testing (4 models in total). Make sure they comply with input needed for pinocchio. Add them to the repo. 

4. [ ] Skin these characters using default LBS. Make a short report on findings to later be used as a base for comparison against other techniques. This should include test models chosen, results of skinning the test models, screenshots, problems noticed or possible improvements.

5. [X] Decide on changes to be made for next set of testing. This could either be modifications to the LBS algorithm, or completely switching it out and using a new algorithm. Make a list of 4 possible experiments
to try, accessible [here](Algorithm-Changes).