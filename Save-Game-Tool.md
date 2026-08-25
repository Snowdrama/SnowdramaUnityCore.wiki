The SaveManager and GameDataManager are both bootstrapped before scene load, so they should be available on Start.

Save manager only manages loading and saving, Game data manager is a global object that you can write data to without saving, and then when you trigger a save, it takes all the data from the game data manager, passes it to the save manager, and then writes it to disk. 

# Setup 

First you'll want to make a `SaveManagerSettings.jsonc` The easiest way to do this is by going to the Snowdrama menu at the top and selecting required Save Manager Settings JSON. 

Everything else is bootstrapped in during the loading of the engine, so everything else is handled for you. 

# Quick Rundown

Within a scene, the typical workflow would be you would on start get some information from the game data manager since it should already have whatever the current save game is that is loaded. For this example we'll be doing a coin pickup in a game. 

```cs
public class CoinPickup : MonoBehaviour
{
    [SerializeField] int coinId = 698008420;
    private bool _isPickedUp = false;

    public void Start()
    {
        //Get from the save game on start, if it's not listed, default is false
        _isPickedUp = GameDataManager.GetBool($"Coin_{coinId}", false);

        //if it's already picked up then we can just delete it now
        if(_isPickedUp)
        {
            Destroy(this.gameObject);
        }
    }
    private void PickUp()
    {
        //TODO: Trigger the message that adds 
        //the coin to the global coin count
        
        //on Pickup mark it as picked up and destroy!
        GameDataManager.SetBool($"Coin_{coinId}", true);
        Destroy(this.gameObject);
    }
    OnTriggerEnter()
    {
        //TODO: Check if the player is who entered
        Pickup();
    }
}
```
This is the start of our coin class. As you can see there is a rule for whether or not the item is picked up. And we check on start if the item has already been picked up and is listed as being picked up in the save game. And if so, then we destroy the coin. 

You can also see that we have an on trigger enter and on trigger enter we pick up the coin and it marks the coin as picked up.

This is a basic example, but you should be able to get the idea. These values are saved in the game data manager temporarily, so if the player were to quit without saving, these would not get serialized. However, due to the fact that the game data manager is a global object, these do persist between scenes. So you could switch scenes and come back and the coin would still be picked up. 

# Saving
Games have a lot of different ways of saving the game. In our case we will be doing a normal save from a save menu.

I've tried to make saving as easy as possible. There are two types of saves. There are auto saves and there are manual saves. These are kept in separate folders and managed by a single list of all saves. 

### Manual Saves
For starters there's the main way to save which is going through the game data manager. To save the game you simply need to request the save from the game data manager. You can either provide a save slot value or you can leave the value blank and it will save to the next available save slot. 

```cs
//Save to the first available save slot
GameDataManager.RequestSave();

//Save specifically to slot 3
GameDataManager.RequestSave(3);
```

This covers both menus that have long save lists with many saves, or games that have more retro-style save games that have a limited number of save slots. 

Requesting a save this way is the proper way to do this as requesting a save will also trigger things like the `SaveGameStartingSaveMessage` This message is triggered right before the save is actually serialized to disk. So any objects that implement a listener for this message will Be notified when the game is about to save so it can make sure it writes its data. 

While this may not be required for every object or every type of game, it's recommended you consider whether or not the state of an object will have been updated in the game data at the moment saving is triggered.

### Auto Saves
Auto Saves are a more hands on system. These don't automatically trigger callbacks as an autosave may not be desirable to ask all the objects for their data yet. 

If you want to ensure that's the case, then you can trigger a `SaveGameStartingSaveMessage` on your own:
```cs
//manually trigger the callback
Messages.GetOnce<SaveGameStartingSaveMessage>().Invoke();

//then auto save
SaveManager.AutoSave(GameDataManager.GetGameData());
```
Autosaves automatically save to the next available slot until all available slots are filled, in which case it will roll back around and start saving to the earlier slots. 

The number of slots is configurable in the `SaveManagerSettings.jsonc` in the Resources Folder. 

# Loading

Loading the game works much like saving the game. You can either load a normal save or an autosave. 

```cs
SaveManager.LoadSave(0);
SaveManager.LoadAutoSave(0);
```

# The Save Data
You can easily get the save data by getting the list of saves from the save manager. 
```cs
var saves = SaveManager.GetSaveList();

//The saves each have a list for manual saves and auto saves
var saveLocations = saves.saveLocations;
var autoSaveLocations = saves.autoSaveLocations;
```
These tell you where the files are located, what the files are called, and the date they were saved on, As well as most importantly, the index of the save which is what you use when you load or save to a specific slot.

You can then use these to create buttons that call, load to load the save, or can call save game in order to overwrite an existing save. 