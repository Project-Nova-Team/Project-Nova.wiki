Once you have imported an animation, turning into a montage is easy. Simply right click the asset you want to turn into a montage.

![image](https://user-images.githubusercontent.com/54965702/158630713-683cd9f8-b294-45ed-8532-0a1c5ae0ca7f.png)

Then, select Create AnimMontage. I reccomend naming the file AM_"INSERT ANIMATION NAME HERE".

You can test to see what these animations look like by doing the following.

1. Open the template level.
2. If there is a player character in the level (Formerly known as BP_Shooter), delete it. You can always add it back later.
3. In the content browser, navigate to Content/Blueprints/Animation

To test the appearance of first person gameplay animations, drag and drop "BP_FirstPerson_Gameplay" into the level
To test the appearance of first person cutscene animations, drag and drop "BP_FirstPerson_Cutscene" into the level

4. Click on the character you just added to the level, on the right hand side is the details panel which should look like this

![image](https://user-images.githubusercontent.com/54965702/158631746-d9696386-b829-46c2-87d2-7b57a2a5def3.png)

5. Add the animation you just created to the "Test Animation" variable.

NOTE: If this variable is missing, make sure you have selected the root actor in the details panel "BP_FirstPerson_Gameplay(SELF)" or "BP_FirstPerson_Cutscene(SELF)"

When you press play, you should now see what the animation looks like from the perspective of the player.
