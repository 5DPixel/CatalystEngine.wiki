So far: The properties and methods you can use on gameobjects are:
• Position, a Vector3 (OpenTK.Mathematics.Vector3),
• Rotation, a float
• Scale, a float
• Name, a string, the name of the gameobject defined in the JSON scene
• physicsType, a string, defined in the JSON scene for the gameobject
• ID, a unique identifier for each gameobject (int)
• _Texture, my Texture class, methods defined are:
```
new Texture(string filePath);
```

```
Texture.Bind();
```

```
Texture.Unbind();
```
and
```
Texture.Delete();
```

To delete gameobjects, it is currently my scene class,
```
Scene.Delete(GameObject.ID);
```
