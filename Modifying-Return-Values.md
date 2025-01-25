# Modifying Return Values

When encountering a particularly annoying method which you wish to change in Minecraft or another mod's source code, you may wish to completely change the way it returns, so here's how to do that!

This can be done in two different ways, which are as follows:

## MixinExtras' @ModifyReturnValue
Start by creating a new mixin. For both examples here we'll be using the hypothetical that you want to change the window title of Minecraft (because I can't be arsed to find something else to target here).
```java
// Mapped for Fabric's Yarn mappings (1.20.1), use https://linkie.shedaniel.dev/mappings to translate to other mappings.
package com.example.examplemod.mixin;

import net.minecraft.client.MinecraftClient;

import org.spongepowered.asm.mixin.Mixin;
import org.spongepowered.asm.mixin.injection.*;

import com.llamalad7.mixinextras.injector.ModifyReturnValue;

@Mixin(MinecraftClient.class)
public class MinecraftClientMixin {

    @ModifyReturnValue(method = "getWindowTitle", at = @At(value = "RETURN"))
    private String getWindowTitle(String original) {
        return "Yahaha :3";
    }
}
```
This might look complicated at first, but let's break it down.
```java
@ModifyReturnValue(method = "getWindowTitle", at = @At(value = "RETURN"))
private String getWindowTitle(String original) {
    return "Yahaha :3";
}
```
// TODO: finish this tutorial