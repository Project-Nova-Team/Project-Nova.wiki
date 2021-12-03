Scriptable triggers are custom triggers that let you execute any logic you want when the player or enemies enter a trigger region. To create one, start by heading to the project directory

```
Content/Blueprints/Gampeplay/Triggers
```

Right click the ScriptableTrigger object and press "Create Child Blueprint Class"

![Img](https://github.com/Project-Nova-Team/Project-Nova/blob/main/wiki/imgdump/BlueprintClass.png)

Name the child class something descriptive that hints at where its being used and what is does. For example, UpperLevel_PowerOutageTrigger. This tells others this trigger is used on the upper floor and is what causes the power outage.

Note: In the blueprint event graph, feel free to delete all the greyed out nodes as they will not be used.

By default, triggers will only activate on the player character. To change this, select the root actor and search the details panel for "Trigger White List". You can add other pawns like Gorm_BP to enable AI invoking trigger events as well.

To add functionality, right click an empty space in the event graph and add the Trigger Activated event.

![Img](https://github.com/Project-Nova-Team/Project-Nova/blob/main/wiki/imgdump/TriggerEvent.png)

This will add the following node which you can execute custom logic off of

![Img](https://github.com/Project-Nova-Team/Project-Nova/blob/main/wiki/imgdump/TriggerActivated.png)

For example, lets unlock a door in the level. To do this, we need to add a variable to a door object on the blueprint

![Img](https://github.com/Project-Nova-Team/Project-Nova/blob/main/wiki/imgdump/TriggerVariable.png)

Give the variable a descriptive name and be sure to click the eye icon on the right so the image shows the eye as open. This makes the variable public which lets us assign the door in the level.

![Img](https://github.com/Project-Nova-Team/Project-Nova/blob/main/wiki/imgdump/TriggerAccessibility.png)

By default, all variables added are booleans. Our variable is not a true false statement, it is a door. To change that we need to change the variable type.

![Img](https://github.com/Project-Nova-Team/Project-Nova/blob/main/wiki/imgdump/TriggerVariableType.png)

Search door in the drop down menu and two options should appear. Both Door and Door_BP are valid choices. However, should we make custom changes to the door blueprint that do not exists on the source C++ file, Door_BP will offer us more creative control.

![Img](https://github.com/Project-Nova-Team/Project-Nova/blob/main/wiki/imgdump/TriggerVariableDoor.png)

You can now drag your new door variable into the event graph and select the "Get" option. Drag a pin off the variable and search "Set Is Locked". Now, drag the execution pin off the "Trigger Activated" event onto the Set Is Locked node.

![Img](https://github.com/Project-Nova-Team/Project-Nova/blob/main/wiki/imgdump/TriggerUnlockDoor.png)

We're done with scripting! Make sure you hit compile and save before moving onto the last step.

Now that the blueprint is done, we just need to assign the door we want to unlock. Drag the blueprint into the level and then search the details panel for the variable name, "Door to Unlock". You should see an empty variable field which you will fill in with the particular door in the level you want to unlock. Now when the player steps into that trigger, the door will unlock!

Reminder: By default triggers will activate themselves only a single time. To change this, modify the "Trigger More Than Once" variable!
