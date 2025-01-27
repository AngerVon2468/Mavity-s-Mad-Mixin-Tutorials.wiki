# Creating A New Mixin
Before being able to do anything useful with Mixins, you must first learn how to create one. Let's go through this step by step (This tutorial assumes you've already setup Mixin for your development environment).<br>
Open or create the file `<yourmodidhere>.mixins.json`, it should be in the path `src/main/resources/<yourmodidhere>.mixins.json` (Replace <yourmodidhere> with your mod id).<br>
It should look something like this:
```json
{
    "required": true,
    "package": "com.example.examplemod.mixin",
    "compatibilityLevel": "JAVA_17",
    "mixins": [
    ],
    "injectors": {
        "defaultRequire": 1
    }
}
```
If it doesn't exist already, paste in the above content, but change the `package` to be the path to your `mixin` package in your mod.<br>
Keep this file in mind for now, we'll need it later.<br>
Now let's go over to our `mixin` package in our mod (for example purposes, ours is in `com.example.examplemod.mixin`).<br>
For the purposes of this tutorial, let's call our Mixin class `ExampleMixin`. Now, let's put the following inside it:
```java
// Mapped for Fabric's Yarn mappings (1.20.1), use https://linkie.shedaniel.dev/mappings to translate to other mappings.
package com.example.examplemod.mixin;

import net.minecraft.item.Item;

import org.spongepowered.asm.mixin.Mixin;

@Mixin(Item.class)
public class ExampleMixin {
}
```
Looks pretty normal, other than the `@Mixin` annotation at the top, so let's check that out.<br>
```java
@Mixin(Item.class)
```
This bit of code is actually really simple, it specifies that this class is a Mixin class, and shows the targeted class that would be Mixin-ed by this class.<br>
Now, this class won't actually do anything in it's present form, it won't even work right now even if we did write an `@Inject` method (There'll be another tutorial for `@Inject` and the basics of actually performing Mixin soon), so let's fix that.<br>
Open back up `<yourmodidhere>.mixins.json`. In the `mixins` array, add a new string, with the name of the class we created for mixin. It should look something like this after you've done so:
```json
{
    "required": true,
    "package": "com.example.examplemod.mixin",
    "compatibilityLevel": "JAVA_17",
    "mixins": [
      "ExampleMixin"
    ],
    "injectors": {
        "defaultRequire": 1
    }
}
``` 
Now Mixin knows to load all modifications present from this class into Minecraft when we launch! Simple! You have now created a basic Mixin class that you can use to inject into Minecraft and other mods for it!

This concludes the Creating A New Mixin tutorial, I hope this was useful, and helped you in some way. See you next time!<br>
\- Mavity