# Writing your first JSON scene

At the time of writing this I have yet to create a JSON schema, but I hopefully will.
Inside the Scenes folder, create a file called whatever you want but make sure to add .json. Inside, define an objects array: 

```json
{
    "objects": [

    ]
}
```

Next, add some objects to the array. We will be using cube.obj for this example but feel free to use any obj model you want

```json
{
    "objects": [
        {
            "mesh": "obj",
            "file": "../../../cube.obj",
            "name": "cube"
            "position": [0, 0, 0],
            "rotation": 0,
            "scale": 2,
            "texture": "texture",
            "mass": 1,
            "physics": 0
        }
    ]
}
```

Add some lighting to the scene. The whole thing should look like

```json
{
    "objects": [
        {
            "mesh": "obj",
            "file": "../../../cube.obj",
            "name": "cube"
            "position": [0, 0, 0],
            "rotation": 0,
            "scale": 2,
            "texture": "texture",
            "mass": 1,
            "physics": 0
        }
    ],

    "lights": [
        {
            "type": "default",
            "position": [1, 4, 0],
            "color": [1, 1, 1]
        }
    ]
}
```

Finally, add another array called "settings" after the first two. It should look like
```json
{
    "settings": {
        "gravity": -9.81,
        "ambient": 0.5
    }
}
```

I will now explain what each of these properties are, though quite self-explanatory so feel free to skip ahead.

• mesh defines the type of object (so far only mesh exists)
• file defines the file path of the obj model to render
• position defines the position in 3D space of the obj model, Y representing up here
• rotation defining the rotation in 3D space of the obj model. So far only a float value.
• scale defining the scale of the model. So far only a float value too.
• texture defining the texture of the model
• mass defining the mass of the model (1 = default)
• physics defining whether it is a rigidbody (physics not implemented yet), 0 means no physics

lights:
• type defining the type of light
• position defining the position of the light source
• color defining the color of the light source

settings:
• ambient defining the strength of ambient world lighting
• gravity defining the gravity of objects falling (default is -9.81 or -9.81m/s^2, Earth's gravity for reference)
