Tags are a tool for quickly registering and unregistering game objects that are grouped together and getting them in easy way.

There's 2 ways to use this, the tag component, and by registering via a script. 
### The Tags Component
First you can use the Tags component and just apply tags there, the tags are case and spelling sensitive. 

Once assigned, this game object will automatically register with the tag specified. 

Here we assign the 'Enemy' Tag using the tag component. 

<img width="464" height="149" alt="image" src="https://github.com/user-attachments/assets/eaa9e0c7-5d12-480a-b022-7a72fa5bdf7c" />

### Registering with a Script

Sometimes you want to do this in a script to ensure it's done on everything that uses a script. 

An example of this might be again enemies or bullets. To do that you just call:

```cs
private void OnEnable()
{
	TagObjects.RegisterTaggedObject("Enemy", this.gameObject);
}
private void OnDisable()
{
	TagObjects.UnregisterTaggedObject("Enemy", this.gameObject);
}
```

# Getting Objects
You can get objects using a tag by using the static function to get all things with a tag. 

Anything that's been registered correctly should be returned as a list. 

```cs
private void DoSomething()
{
    var allEnemies = TagObjects.GetObjectsByTag("Enemy");
    //do something to all enemies
}