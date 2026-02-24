This will eventually go over save games but right now I haven't had time to flesh this out. 

For now the short version is, make a `SaveGameManager` scene and add a `SaveManager` to it. Then create a `GameDataManager` scene and add a `GameData` component there. This setup is kind of explained in the [Scene Management](./Scene-and-Transition-Management) section. These scenes should be Wrapers, `SaveGameManager` wraps around `GameDataManager`and every scene should be wrapped by `GameDataManager`

During gameplay you can write anything that needs to get serialized using `GameData.SetFloat(string, float)` or one of the other Set functions to store the data, this lives in the `GameDataManager` scene as long as you don't quit the game.

Then you can call `SaveManager.SaveGame()` to write the current GameData to a save game.

When GameData is loaded it will automatically read from `SaveManager` any loaded save data.

To load data call `SaveManager.LoadGame(int saveSlot)` to load a specific save slot, and that will get stored so `GameData` can pick it up when `GameDataManager` loads. 

There will be more documentation later when I have time to really write it all down.