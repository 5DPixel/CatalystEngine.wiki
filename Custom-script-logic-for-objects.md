# How to create custom script logic for GameObjects

Firstly, locate the file "CreateScript.py". Make sure you can run python and run this file to create boilerplate code for a script class. You will be prompted to provide the name of the class. After this, you should be provided with voids Start and Update, like here:

```
public override void Start(){
    //Code that runs when the application starts
}

protected override void Update(GameObject currentInstance){
    //Code that runs every frame
}
```

Here, write your own custom logic! Current methods defined for GameObject are only a few though, listed here
* Position (Vector3)
* Rotation (float)
* Scale (float)
* _Texture (my Texture class)
* physicsType (string, not implemented yet)
* Name (string)
* ID (an ID for the GameObject to use specifically to delete the object from the scene)

Next, to actually attach the script to a GameObject, use the custom attribute I have defined.
```
[ApplyToName("the name of your gameobject")]
```
This makes sure your code will only apply to a gameobject with that name, if no name is specified the code will not execute.

To actually run the code:
In window.cs, use the static class ScriptManager's method QueueScript, with an instance of your script class,
```
ScriptManager.QueueScript(new myScript());
```
To start all scripts currently queued for execution, which will be in OnLoad as well as QueueScript,
```
ScriptManager.StartAllScripts();
```
To update all scripts, in OnUpdateFrame write:
```
ScriptManager.UpdateAllScripts();
```
The UpdateAllScripts() and StartAllScripts() methods should already be called.