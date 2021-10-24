
Before you do anything. Save everything you have in Unreal and then close the editor entirely.
Commit any changes you have to your branch and push them. Your github desktop should show 0 changed files.

Once you've done that change your branch to the main branch. Then click the fetch origin button

![pic](https://i.gyazo.com/8e61dd8e388f91ee868d0feb0a2b28cc.png)

The fetch origin should show a whole bunch of commits to pull in. Click it again and wait until it finishes pulling down all the changes.

Now switch back to your branch.

Re-select the branch drop down and select the bottom option

![pic2](https://i.gyazo.com/c0eae06daa82a667ec98128f5a19fd37.png)

select main

![pic3](https://i.gyazo.com/a406fd65c46367157294b12bd676c136.png)

If at this point you get a warning saying there are conflicts, stop what you're doing and let me know. I'll work with you to solve the conflicts. Chances are there will be some with the Shooter.uasset in particular.

If you dont see anything complaining about conflicts, go ahead and press "create merge commit"

Good practice is to then push that change up to your branch

![pic4](https://i.gyazo.com/5a5691bcece283b02ce2f718c3422d88.png)

Almost done. Before you start the engine, head to where you keep the project folder.

Rebuild the project files by right clicking the uproject file

![pic5](https://i.gyazo.com/62e957ed92129e6e66cff423450d0d31.png)

Open the visual studio solution which should be right above the uproject file.

In the solution explorer (window on the right of visual studio. if its not there press Ctrl + alt + L), rebuild the unrealplayground project by right clicking it and hitting the rebuild button

![pic6](https://i.gyazo.com/88fd7073ae0c4346227af1e03306b6e0.png)

If you dont get any warnings, theres one last step.

Launch the project and make 1000% sure you press the Compile button up top. The engine may crash since its messing with things in the scene, just restart and hit compile again. Let me know if you run into any issues
