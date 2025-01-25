# Modifying Return Values

When encountering a particularly annoying method which you wish to change in Minecraft or another mod's source code, you may wish to completely change the way it returns, so here's how to do that!

This can be done in two different ways, which are as follows:

## MixinExtras' `@ModifyReturnValue`
Start by creating a new Mixin. For both examples here we'll be using the hypothetical that you want to change the window title of Minecraft (because I can't be arsed to find something else to target here).
```java
// Mapped for Fabric's Yarn mappings (1.20.1), use https://linkie.shedaniel.dev/mappings to translate to other mappings.
package com.example.examplemod.mixin;

import net.minecraft.client.MinecraftClient;

import org.spongepowered.asm.mixin.Mixin;
import org.spongepowered.asm.mixin.injection.At;

import com.llamalad7.mixinextras.injector.ModifyReturnValue;

@Mixin(MinecraftClient.class)
public class WindowTitleMixin {

    @ModifyReturnValue(method = "getWindowTitle", at = @At("RETURN"))
    public String getWindowTitle(String original) {
        return "Yahaha :3";
    }
}
```
This might look complicated at first, but let's break it down.
```java
@ModifyReturnValue(method = "getWindowTitle", at = @At("RETURN"))
public String getWindowTitle(String original) {
    return "Yahaha :3";
}
```
This is all the code we really need to pay attention to, so now let's break it down into two parts.
```java
@ModifyReturnValue(method = "getWindowTitle", at = @At("RETURN"))
```
This is the important part. Think of `@ModifyReturnValue` as `@Inject`, but made specifically to change the value of a given method.<br>
So, dissecting this further, we can now take a look at what's _inside_ the annotation.
```java
method = "getWindowTitle", at = @At("RETURN")
```
This tells us that our targeted method is `getWindowTitle`, and we're injecting at the final `return` of the method. Seems simple now that we've stripped it down to just this, doesn't it?<br>
Now let's take a look at the other part which we removed when inspecting this.
```java
public String getWindowTitle(String original) {
    return "Yahaha :3";
}
```
So, let's analyse. We know the original method returns a String, and we've injected our code at the final `return` of the method.<br>
Notice in the parameters, that we have a String value passed in; This is the original value of `MinecraftClient#getWindowTitle`, and we can do all sorts of things with it.<br>
The important thing here is that our injected method _returns a String_. So now, we have the original String value, and the ability to return whatever new value we want, or to just modify the old one with stuff like .replace(), .replaceAll(), and so on.<br>
If you want to test this out further, try making it return differently based on boolean conditions, or do stuff to the original String to see how it ends p!
## Mixin's `@Inject`
Assuming the same hypothetical, let's now attempt to modify the return value using Mixin's `@Inject`!
Create a new Mixin, and add the following code:
```java
// Mapped for Fabric's Yarn mappings (1.20.1), use https://linkie.shedaniel.dev/mappings to translate to other mappings.
package com.example.examplemod.mixin;

import net.minecraft.client.MinecraftClient;

import org.spongepowered.asm.mixin.Mixin;
import org.spongepowered.asm.mixin.injection.*;
import org.spongepowered.asm.mixin.injection.callback.CallbackInfoReturnable;

@Mixin(MinecraftClient.class)
public class WindowTitleMixin_Mixin {

    @Inject(method = "getWindowTitle", at = @At("RETURN"), cancellable = true)
    public void getWindowTitle(CallbackInfoReturnable<String> cir) {
        cir.setReturnValue("Yahaha :3");
    }
}
```
Looks pretty different to doing it with MixinExtras, right? Don't worry, once you dissect it down, it becomes obvious how the two are alike.<br>
Let's strip it down to just the method, because that's all that we care about right now.
```java
@Inject(method = "getWindowTitle", at = @At("RETURN"), cancellable = true)
public void getWindowTitle(CallbackInfoReturnable<String> cir) {
    cir.setReturnValue("Yahaha :3");
}
```
Much nicer, but we can do better. Let's split it back to the annotation for now.
```java
@Inject(method = "getWindowTitle", at = @At("RETURN"), cancellable = true)
```
So, let's take a look at these annotation parameters.
```java
method = "getWindowTitle", at = @At("RETURN"), cancellable = true
```
Looks pretty familiar, we'll get to the changes in a bit. What we know hasn't changed is the targeted method, `getWindowTitle`, and the injection point, the final `return`.<br>
But there is one change... `cancellable = true`. This definitely wasn't there before. So why now? Remember this for now, we'll come back to it when we start analysing the method.
```java
public void getWindowTitle(CallbackInfoReturnable<String> cir) {
    cir.setReturnValue("Yahaha :3");
}
```
So, the method. We have a `void` type now (non-returning), and the parameter has changed. Let's figure out how this works.<br>
The class `CallbackInfoReturnable<>` has two methods we're going to look at for this tutorial, being `setReturnValue` and `getReturnValue`.<br>
This allows us to effectively enact the same code as with MixinExtras, but instead of our method being returned, we're modifying a variable that can get and set the return value at will.<br>
The reason I said to remember `cancellable = true` earlier, is because the method `setReturnValue` is technically cancelling the original `return`, and then redefining it, and calling it again.
So effectively, we can replicate the original String parameter from the MixinExtras version of this tutorial, by invoking `getReturnValue`, and invoke the `return` part of the MixinExtras version by calling `setReturnValue`.<br>
Again, I suggest messing around with this to see how stuff changes based on variables or method calls! Try things! Mess around and find out what does what!

This concludes the Modifying Return Values tutorial, I hope this was useful, and helped you in some way. See you next time!<br>
\- Mavity