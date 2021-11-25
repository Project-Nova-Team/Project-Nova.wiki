When working in blueprint event graphs, two of the most common nodes accessed are the get and set nodes of a UPROPETY. Take for example this bIsGlowing bit field UPROPERTY.

![BP Accessor](https://github.com/Project-Nova-Team/Project-Nova/blob/main/wiki/imgdump/GetSet.png)

To declare a property like this in C++ it would look something like this

![UProp](https://github.com/Project-Nova-Team/Project-Nova/blob/main/wiki/imgdump/GlowProp.png)

The BlueprintReadWrite specifier provides blueprint a default get (Read) and set (Write). By default, their implementation is the very standard:

![Default](https://github.com/Project-Nova-Team/Project-Nova/blob/main/wiki/imgdump/DefaultAccessor.png)

Note that these C++ functions were written manually. When you mark a UPROPERTY as BlueprintReadWrite, these functions are implicitly created in blueprint classes and only called by the blueprint get/set nodes. This is just a visual representation of what those functions look like in the generated blueprint code.

Often times though we want to have C++ getters/setters, take for example this alteration on the SetIsGlowing function:

![Custom](https://github.com/Project-Nova-Team/Project-Nova/blob/main/wiki/imgdump/BetterSet.png)

This set function also lets us do any other tasks besides just changing the variable in question, like setting the actors rotation. This can be used in C++, but if we use the get and set blueprint nodes we still call the default implementation. To make the blueprint getter and setter call our custom C++ function we must do the following:

![Macro specifiers](https://github.com/Project-Nova-Team/Project-Nova/blob/main/wiki/imgdump/AccessorMacros.png)

Simply mark which get/set function the property should use. Its important to note I removed the BlueprintReadWrite specifier. This is because the BlueprintSetter specifier is implicitly marking the object as BlueprintReadWrite. In the case of only a getter, you still need to remove the BlueprintReadOnly as well since the BlueprintSetter implicitly marks it as such.

Now when you use a get/set node in blueprint it will execute your custom C++ accessor function!