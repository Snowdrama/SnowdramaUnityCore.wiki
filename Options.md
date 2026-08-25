Options are very simple ways to do player settings, there's a bunch of stuff built around them like audio management and such built in, but for things like input settings and difficulty this can also be used.

There is a file in resources that have the default option file, this will get loaded and written the first time the player loads the game. 

Here's a mouse senstivity example, there's options sliders that can change the value and then you'd use it like this:

```cs
//the second value is the default value
var angleX = MouseMotion.X * Options.GetFloat("mouse_sensitivity_x", 0.5f); 
```

If you need to set the value it's
```cs
Options.SetFloat("mouse_sensitivity_x", 0.5f);
```

# Callbacks

Options now has the ability to bind callbacks to listen for changes, useful so you don't poll the options every frame.
```cs
//NOTE: This example is off the top of my head and might be wrong but should be close! lol I'll fix it at some point

private float _mouseSensitivityX = 0.5f;

private void OnEnable()
{
    //get the current value
    _mouseSensitivityX = Options.GetFloat("mouse_sensitivity_x", 0.5f);
    //then bind a callback for when it changes
    Options.AddFloatCallback("mouse_sensitivity_x", OnMouseSensitivityChanged);
}

private void OnDisable()
{
    Options.RemoveFloatCallback("mouse_sensitivity_x", OnMouseSensitivityChanged);
}

private  void OnMouseSensitivityChanged(float newValue)
{
    _mouseSensitivityX = newValue;
}

private void Update()
{
    //Now we're not polling the Options every frame!
    var angleX = MouseMotion.X * _mouseSensitivityX; 
}

```