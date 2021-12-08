This guide will show you how you can add additional collision to interactable objects so they don't need to be looked at perfectly, but still provide the interaction prompt. These colliders have no other influence on gameplay whatsoever and only enhance the ability for a player to interact with an object.

By default, interactable objects will only become interactable when their physics geometry is looked at

![img](https://github.com/Project-Nova-Team/Project-Nova/blob/main/wiki/imgdump/InteractionDefault.PNG)

To change this, open your object blueprint and select the "add component button" in the top left above the Actor component hierarchy. Search for "collision" and select the best primitive collider to suite your needs. In this example, I will be adding a sphere collider to the wrench.

![img](https://github.com/Project-Nova-Team/Project-Nova/blob/main/wiki/imgdump/InteractionComponent.PNG)

IMPORTANT! Make sure the collision you add is nested under the root component (in this case the Static Mesh Component). This will make sure the object's new interactable collision volume updates its position when the actor itself moves around the level.

![img](https://github.com/Project-Nova-Team/Project-Nova/blob/main/wiki/imgdump/InteractionWarning.PNG)

With the new collision component selected, go to the details panel and find the collision sub section. Change the Collision Preset to "Interaction".

![img](https://github.com/Project-Nova-Team/Project-Nova/blob/main/wiki/imgdump/InteractionLayer.PNG)

Lastly, return to the blueprint and position/scale the collider to your liking. Be sure to compile and save when you are done editing the blueprint

![img](https://github.com/Project-Nova-Team/Project-Nova/blob/main/wiki/imgdump/InteractionEdit.PNG)