Messages uses a global messaging pattern to send messages between objects without direct coupling.

# Basic usage

First define a message and the parameters, there can only be 5 parameters before you need to use things like structs or tuples.
```cs
using Snowdrama.Core;

//a message that sends just a single string
public void MyFirstMessage : AMessage<string> {}
```

Then set up a listener that wants to know about the message:

```cs
using Snowdrama.Core;

public class MyListener : MonoBehaviour
{
    MyFirstMessage storedMessageVar;

    void OnEnable()
    {
        //get a reference
        messageObject = Messages.Get<MyFirstMessage>();
        //bind the listener
        messageObject.AddListener(GotMessage);
    }
    void OnDisable()
    {
        //remove the listener before disabling or destroying
        messageObject.RemoveListener(GotMessage);
        //we ref count usages so we can do cleanup of unused messages
        //please ensure you're returning messages!
        Messages.Return<MyFirstMessage>(); 
        messageObject = null;
    }

    void GotMessage(string messageContents)
    {
        Debug.Log($"We got a message! {messageContents}")
    }
}
```

Then all we need to do is dispatch a message from another class!

```cs
using Snowdrama.Core;

public class MySender : MonoBehaviour
{
    MyFirstMessage storedMessageVar;

    void OnEnable()
    {
        //get a reference
        messageObject = Messages.Get<MyFirstMessage>();
        //No need to bind a listener because we're the sender!
    }

    void OnDisable()
    {
        Messages.Return<MyFirstMessage>(); 
        messageObject = null;
    }

    void Update()
    {
        messageObject.Dispatch($"[{this.name}]:We sent a message!");
    }
}
```

If you're calling it often it's more performant to keep a reference to the message object

However If it's not being called regularly you can also just use `GetOnce` insead of `Get`

> [!WARNING]
> It's important to use Get ONLY if you are caching, and later you are returning with `Messages.Return<MyFirstMessage>()` because the Messages system uses ref counting to help manage memory, so it will free things that have no users left If you use `Get` instead of `GetOnce` the application will never free the memory and you could get effectively a memory leak by never freeing unused message objects or message hubs. 
```cs
public class MySender : MonoBehaviour
{
    void Start(){
        Messages.GetOnce<MyFirstMessage>($"Called once on start! No Reference needed!");
    }
}
```

If you end up needing to separate messages to create multiple channels, you can use a hub!

Hubs have their own set of messages, and are named so you can create multiple hubs for different object groups
```cs
var someHub = Messages.GetHub("SomeHubName");
var someMessage = someHub.Get<MyFirstMessage>();
```

Don't forget to return hubs as well so we can clean up memory internally!
```cs
Messages.ReturnHub("SomeHubName");
```

# Message Register/Update/Unregister Pattern
Messages have one major issue, they all are global which makes them useful for things like, mapping in game stuff to a singleton, for example the player health bar, ammo count, score counters, etc. 

Sometimes however you need to have the same signal for multiple sources, in cases where you need this you can use 2 techniques, MessageHubs or Register/Update/Unregister callbacks with unique names strings. 

Let's go over the more complex Register/Update/Unregister pattern. 

For player health you may have a singleton for the health UI and that's okay
```cs
// PlayerHealthChanged(float currentHealth, float maxHealth)
public class PlayerHealthChanged : AMessage<float, float> {}
```

But let's say you wanted to add health bars for enemies, how would you have a unique health bar per enemy? this is where Register/Update/Unregister comes in
```cs
// RegisterHealthBar(string uniqueName, Vector3 initialPosition)
public class RegisterHealthBar : AMessage<string, Vector3> {}
// UpdateHealthBar(
//    string uniqueName, 
//    float currentHealth, 
//    float maxHealth, 
//    Vector3 initialPosition
//)
public class UpdateHealthBar : AMessage<string, float, float, Vector3> {}
// UnregisterHealthBar(string uniqueName)
public class UnregisterHealthBar : AMessage<string> {}
```

This lets you use a pool of health bar objects, you Register the enemy as needing a health bar, you then update the health bar every frame with the health bar's position, and then when the enemy dies, you Unregister, which hides the health bar and returns it to the pool. 

# MessageHub Pattern

Sometimes however you don't have a global pool of things, like the health bar pool example, but you still want decoupling that's unique per entity. To do this you use a MessageHub. MessageHubs work similar to normal messages, when you use `Messages.Get<Something>();` you're actually pulling from a default "Global" MessageHub. 

> [!WARNING]
> Reminder to pay attention to the `OnDisable` sections and correctly return any cached uses of the messages to avoid memory leaks.

But lets say you want decoupling without a singleton, then you want a Message Hub, this will allow you to use a message without needing to pass the user string like in the Message Register/Update/Unregister Pattern 

Basically similar to messages you can get a message hub and then instead of using the static `Messages.Get<SomeMessageType>()` you instead use the hub:
```cs
var myHub = Messages.GetHub("Some Unique Name");
var myMessage = myHub.Get<SomeMessageType>();
```

An example might be having a switch interact with another object like a door, you want these decoupled because different types of switches may allow interaction like pressure plates or something else, but the message is the same.
```cs
public class OpenDoorMessage : AMessage {}
public class CloseDoorMessage : AMessage {}
```


Now all switch types can use the open or close door to interact with doors. 

```cs
public class Switch 
{
	[SerializeField] private string uniqueHandle; 
	private MessageHub hub;
	private OpenDoorMessage openMessage;
	private CloseDoorMessage closeMessage;
	private bool open = false;
	public void OnEnable()
	{
		hub = Messages.GetHub(uniqueHandle);
		openMessage = hub.Get<OpenDoorMessage>();
		closeMessage = hub.Get<CloseDoorMessage>();
	}
	private void OnDisable()
	{
		hub.Return<OpenDoorMessage>();
		hub.Return<CloseDoorMessage>();
		Messages.ReturnHub(uniqueHandle);
	}
	
	public void OnInteract()
	{
		if(open)
		{
			//close the door
			open = false;
			closeDoorMessage.Dispatch();
		}
		else
		{
			//open the door
			open = true;
			openDoorMessage.Dispatch();
		}
	}
}
```

```cs 
public class PressurePlate
{
	[SerializeField] private string uniqueHandle; 
	private MessageHub hub;
	private OpenDoorMessage openMessage;
	private CloseDoorMessage closeMessage;
	private bool open = false;
	public void OnEnable()
	{
		hub = Messages.GetHub(uniqueHandle);
		openMessage = hub.Get<OpenDoorMessage>();
		closeMessage = hub.Get<CloseDoorMessage>();
	}
	private void OnDisable()
	{
		hub.Return<OpenDoorMessage>();
		hub.Return<CloseDoorMessage>();
		Messages.ReturnHub(uniqueHandle);
	}
	
	//objects pushed into zone on top of pressure plate
	public void OnTriggerEnter()
	{
		if(!open)
		{
			//open the door
			open = true;
			openDoorMessage.Dispatch();
		}
	}
	public void OnTriggerExit()
	{
		if(open)
		{
			//open the door
			open = false;
			closeMessage.Dispatch();
		}
	}
}
```


```cs
public class Door 
{
	[SerializeField] private string uniqueHandle; 
	private MessageHub hub;
	private OpenDoorMessage openMessage;
	private CloseDoorMessage closeMessage;
	private bool open = false;
	public void OnEnable()
	{
		hub = Messages.GetHub(uniqueHandle);
		openMessage = hub.Get<OpenDoorMessage>();
		openMessage.AddListener(OnOpenDoor);
		closeMessage = hub.Get<CloseDoorMessage>();
		openMessage.AddListener(OnCloseDoor);
	}
	private void OnDisable()
	{
		hub.Return<OpenDoorMessage>();
		hub.Return<CloseDoorMessage>();
		Messages.ReturnHub(uniqueHandle);
	}
	public void OnOpenDoor()
	{
		open = true;
		//TODO: Add logic to actually open the door
	}
	public void OnCloseDoor()
	{
		open = false;
		//TODO: Add logic to actually close the door
	}
}
```
