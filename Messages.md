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