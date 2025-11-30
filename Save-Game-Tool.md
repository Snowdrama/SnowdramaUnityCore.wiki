This will eventually go over save games but right now It's empty

Someone donate me breakfast and I'll prioritize spending that day writing how it works lol

For now the short version is, make a `SaveGameManager` scene and add a `SaveManager` to it. Then create a `GameDataManager` scene and add a GameData component there. 

During gameplay you can write anything that needs to get serialized using `GameData.SetFloat(string, float)` or one of the other Set functions to store the data, this lives in the `GameDataManager` scene as long as you don't quit the game. Then

Then you can call `SaveManager.SaveGame()` to write the current GameData to a save game.

When GameData is loaded it will automatically read from `SaveManager` any loaded save data.

To load data call `SaveManager.LoadGame(int saveSlot)` to load a specific save slot, and that will get stored so `GameData` can pick it up when `GameDataManager` loads. 

There will be more documentation later when I have time to really write it all down