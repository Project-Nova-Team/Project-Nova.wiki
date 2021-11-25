In the [**previous wiki post**](https://github.com/Project-Nova-Team/Project-Nova/wiki/Blueprint-getters-and-setters), we discussed blueprint getters and setters. These help us consistently change other values belonging to an object in both C++ and blueprint. This article tackles the third way properties are changed, in the editor's detail panel.

Take for example our door's bIsLocked bit field property:

![UProp](https://github.com/Project-Nova-Team/Project-Nova/blob/main/wiki/imgdump/PostEditProp.png)

Since it is marked as "EditAnwyhere", we gain the ability to change its value in the details panel:

![Details](https://github.com/Project-Nova-Team/Project-Nova/blob/main/wiki/imgdump/DoorDetailPanel.png)

Unlike blueprints that generate their own getters/setters however, the editor does not care about calling any functions and instead changes the raw value of the property. To get around this, unreal provides a virtual function on AActor that we can override:

![Definition](https://github.com/Project-Nova-Team/Project-Nova/blob/main/wiki/imgdump/PostEditDef.png)

PostEditPropertyChanged is called whenever the editor makes a change to a property directly. By overriding this function, we can check which property changed and determine if we should execute any code. It's important to note that these overrides should ALWAYS be wrapped in the #if WITH_EDITOR preprocessor. These functions are only called in the editor and will not be available in builds. To optimize the builds, conditionally compiling them is a must.

To actually call a function lets look at the implementation of an override:

![Implementation](https://github.com/Project-Nova-Team/Project-Nova/blob/main/wiki/imgdump/PostEditImpl.png)

 As mentioned before, also wrap the implementation in the preprocessor! Be sure you also call the Super implementation at some point!

```cpp
FName PropertyName = (e.Property != NULL) ? e.Property->GetFName() : NAME_None;
```

The line of code above is simply getting the name of the property. You should call this exactly once on each override.

```cpp
if (PropertyName == GET_MEMBER_NAME_CHECKED(ADoor, bIsLocked))
```

Here we are simply checking if the property name we just assigned is equal to the property we care about in question.
```cpp
GET_MEMBER_NAME_CHECKED()
```
This macro is simply asking the ADoor class "Hey, do you have a UPROPERTY named bIsLocked?"

Inside that if statement is where you can call the custom code you want. In this case I'm simply calling the setter function I use in C++ and Blueprints. By doing this, you can successfully call code during editor time and guarantee that there are no discrepancies on any of your accessors!
