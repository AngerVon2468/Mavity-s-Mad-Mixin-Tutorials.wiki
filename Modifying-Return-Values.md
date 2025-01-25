# Modifying Return Values

When encountering a particularly annoying method which you wish to change in Minecraft or another mod's source code, you may wish to completely change the way it returns, so here's how to do that!

This can be done in two different ways, which are as follows:

## MixinExtras' `@ModifyReturnValue`
Start by creating a new mixin. For both examples here we'll be using the hypothetical that you want to change the window title of Minecraft (because I can't be arsed to find something else to target here).
```java
// Mapped for Fabric's Yarn mappings (1.20.1), use https://linkie.shedaniel.dev/mappings to translate to other mappings.
package com.example.examplemod.mixin;

import net.minecraft.client.MinecraftClient;

import org.spongepowered.asm.mixin.Mixin;
import org.spongepowered.asm.mixin.injection.*;

import com.llamalad7.mixinextras.injector.ModifyReturnValue;

@Mixin(MinecraftClient.class)
public class WindowTitleMixin {

    @ModifyReturnValue(method = "getWindowTitle", at = @At(value = "RETURN"))
    public String getWindowTitle(String original) {
        return "Yahaha :3";
    }
}
```
This might look complicated at first, but let's break it down.
```java
@ModifyReturnValue(method = "getWindowTitle", at = @At(value = "RETURN"))
public String getWindowTitle(String original) {
    return "Yahaha :3";
}
```
This is all the code we really need to pay attention to, so now let's break it down into two parts.
```java
@ModifyReturnValue(method = "getWindowTitle", at = @At(value = "RETURN"))
```
This is the important part. Think of `@ModifyReturnValue` as `@Inject`, but made specifically to change the value of a given method.<br>
So, dissecting this further, we can now take a look at what's _inside_ the annotation.
```java
method = "getWindowTitle", at = @At(value = "RETURN")
```
This tells us that our targeted method is `getWindowTitle`, and we're injecting at the final `return` of the method. Seems simple now that we've stripped it down to just this, doesn't it?<br>
Now let's take a look at the other part which we removed when inspecting this.
```java
public String getWindowTitle(String original) {
    return "Yahaha :3";
}
```
So, let's analyse. We know the original method returns a String, and we've injected our code at the final `return` of the method.