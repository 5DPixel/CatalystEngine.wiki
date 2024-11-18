# Writing your first JSON scene

At the time of writing this I have yet to create a JSON schema, but I hopefully will.
Inside the Scenes folder, create a file called whatever you want but make sure to add .json. Inside, define an objects array: 
`
{
    "objects": [
        
    ]
}`
. Next, add some objects. 

`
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
`

Now, add some lights. The whole thing should look like this:
`{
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
            "position": [ 1, 4, 0 ],
            "color": [ 1, 1, 1 ]
        }
    ]
}
`

Finally, add another array called settings after lights defining the gravity and ambient lighting:

`    "settings": [
        {
            "gravity": -9.81, //Default, because Earth's gravity is -9.81m/s^2
            "ambient": 0.5
        }
    ]`