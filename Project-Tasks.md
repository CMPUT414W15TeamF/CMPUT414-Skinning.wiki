## Progress
Weekly progress reports:
* [Lab 6: Week 1 (March 2 - 6)](https://docs.google.com/a/ualberta.ca/document/d/1hW_Qb8Bh2U_vQin1wRPNeUzF6E1-_WQwzydetCWXSSA/edit)
* [Lab 7: Week 2 (March 7 - 14)](https://docs.google.com/a/ualberta.ca/document/d/19pVwrBlAXLte3yqC1L_jLDREnaP8RwxopmMBAJaeheM/edit)
* [Lab 8: Week 3 (March 15 - 21)](https://docs.google.com/a/ualberta.ca/document/d/1oBzXy6tH6AtVmkzZrjPkW_SEFiOFWAKgN6aAFbJFqIY/edit?usp=drive_web)
* [Lab 9: Week 4 (March 22 - 28)](https://docs.google.com/a/ualberta.ca/document/d/1PS6OlweJM0A_yWjembBQPRI442m9dTtAsGZUCMx2heQ/edit)


## Legend
* [X] Marks a task as done.
* [ ] Marks a task as not done.

### Project Tasks For Week 4 (March 22 - 28)
1. [X] Run tests using LBS, DQS, and a mix of the two, and gather visual perceptual results (videos + screenshots) as well as the FPS.

2. [X] Perform small user study. Each member finds 3 people to show the different results to, they decide which looks better.

3. [X] Play around with mixing LBS with DQS to find which setting gives the best results (eg. using 60% LBS result with 40% DQS result).

4. [X] Continue timer and camera work if not quite done.

5. [X] Clean up and complete documentation, including instructions on how to use, and also list of files what were changed including description of what was changed.

### Project Tasks For Week 3 (March 15 - 21)
1. [X] Meet with Nassim to go over dual quaternion skinning. Implement dual quaternion skinning in pinocchio (done), and fix the wierd artifacts happening, which may be the cause of some bugs.

2. [X] Even if dual quaternion skinning isn't looking great, find a way to blend the results of linear blend skinning with that of dual quaternion skinning. 

3. [X] Take a look through the scripts and programs we found looking around (list available at [https://github.com/CMPUT414W15TeamF/CMPUT414-Skinning/wiki/Open-Source-Tools-Available](https://github.com/CMPUT414W15TeamF/CMPUT414-Skinning/wiki/Open-Source-Tools-Available) ) and try them out to see if we can also use them for comparison, or learn something from their implementations.

4. [X] Implement pausing pinocchio and / or showing the time during the animation so we can fairly compare different screenshots of different techniques. (Basically create a visible timer).

5. [X] Implement setting fixed camera angles to use for fair comparisons of LBS and our own changes.

### Project Tasks For Week 2 (March 7 - 14)
1. [X] Get Pinocchio compiling. If unable to do so, emergency meeting for a change of plans.

2. [ ] Find a metric to measure quality other than human perception. Do by Saturday. Ideas: performance, ie. time taken for skinning; mesh comparison using tool Polymeco [Silva et al. 2005] to measure the geometric
and normal deviation between each of the meshes generated. Code in this / these metrics(s) (eg. if skinning time is a metric, modify the code to record skinning time and output it).

3. [X]  If the code is able to compile, change the spot in the code we think is the LBS algorithm to see if we were right. Slightly modifying the algorithm should produce messed up results. Take a screenshot of the changed code and the resulting effect.

4. [ ] Decide on one of the algorithm changes from last week, and modifying the code to implement it. Record the results, and write what changes to the algorithm were made.

5. [ ] For each of the four test models, each member skins it, and takes screenshots at specific moments during the animation where candy wrapper artifacts are occurring. These moments should be predefined (maybe code to take a screenshots at specific times if possible?) These will be the base images used for comparison. This should be done by Tuesday, March 9. Each member should be using the model they chose during last week's project tasks.

### Project Tasks For Week 1 (March 2 - 6)

1. [X] Use pinocchio to skin a character. Each group member must skin one character and show the TA.

2. [X] Read over the code and understand what each module does. All members must do this. Then find the module(s) in which the character skinning is done (the code we’ll be modifying).

3. [X] Each member will choose one test model to be used for testing (4 models in total). Make sure they comply with input needed for pinocchio. Add them to the repo. 

4. [ ] Skin these characters using default LBS. Make a short report on findings to later be used as a base for comparison against other techniques. This should include test models chosen, results of skinning the test models, screenshots, problems noticed or possible improvements.

5. [X] Decide on changes to be made for next set of testing. This could either be modifications to the LBS algorithm, or completely switching it out and using a new algorithm. Make a list of 4 possible experiments
to try, accessible [here](Algorithm-Changes).