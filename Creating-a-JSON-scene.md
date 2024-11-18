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
```
{
    "settings": {
        "gravity": -9.81, // Default, because Earth's gravity is -9.81m/s^2
        "ambient": 0.5
    }
}
```
