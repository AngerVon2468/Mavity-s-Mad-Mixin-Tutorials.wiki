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
Now let's go over to our mixin package (for example purposes, ours is in `com.example.examplemod.mixin`).<br>
