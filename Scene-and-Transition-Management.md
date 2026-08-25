# Basic concepts

The scene management tool breaks things down into 3 types of scenes

* Required Scenes
* Wrapper Scenes
* Main Scenes

There can only ever be 1 Main scene at a time, and switching to a different main scene will always replace the current main scene

Required scenes live in global space for the duration of the application, these are good places to put things like EventSystem, a Camera if you use Cinemachine, or global game management controller. For this all to work we need at least 1 Required scene, and this is where our SceneController and TransitionManager will live.

Wrapper scenes are useful for scenes that "wrap" a subset of scenes, useful for having a scene that has an object to store data that gets carried between scenes. These scenes only get unloaded if a main scene isn't wrapped by a scene, for example if a Wrapper Scene named `WrapperA` wraps both Main Scenes named `MainX` and `MainY` but not `MainZ` switching from `MainX` to `MainZ` will unload `WrapperA` and switching back from `MainZ` to `MainY` will automatically load `WrapperA` 

<img width="562" height="188" alt="image" src="https://github.com/user-attachments/assets/a45bea6c-b687-472f-91d9-8f93bff84810" />

# Getting Started

First let's create the Scene Controller JSON file which is where you define the layout of your project

You can find that in the right click menu under `Create -> Snowdrama -> Transitions -> Create Scene Controller JSON`

# The Sample JSON

If we examine the created json you can see it's broken into the 3 parts, as well as having a console message toggle.

## Required Scenes
Required scenes are easy and straightforward, by default we put a `RequiredScene` in just because we will need a place to put our `SceneController` and `TransitionController` We'll set this up later
```json
"RequiredScenes": [
    "RequiredScene"
]
```
## Wrapper Scenes
For wrapper scenes we have a few settings:
```json
{
    "Name": "SaveGameManager",
    "ReloadIfSceneExists": false,
    "Dependencies": []
},
{
    "Name": "GameDataManager",
    "ReloadIfSceneExists": false,
    "Dependencies": [
        "SaveGameManager"
    ]
}
```
* The name is the name of the scene this MUST be the same as the scene name and MUST be added to the build profile before it will work
* `ReloadIfSceneExists` just tells us when transferring from one main scene to another, should the wrapper also get reloaded, usually this is false but the option is there in case it's required for some use case I didn't think of. 
* Finally we have dependencies, which just define if the wrapper need a wrapper, in the example my `GameDataScene` relies on my `SaveGameManager` this is just an example but if you want to understand why you can later check out my [Save game system](./Save-Game-Tool)
```
## Main Scenes
This is where the meat of your game will live. 
```json
{
    "Name": "MainMenuScene",
    "ReloadIfSceneExists": true,
    "Dependencies": [
        "SaveGameManager"
    ],
    "AllowedTransitions": [
        "SwirlTransition"
    ]
},
{
    "Name": "Level1",
    "ReloadIfSceneExists": true,
    "Dependencies": [
        "GameDataManager"
    ],
    "AllowedTransitions": [
        "CheckerboardTransition"
    ]
},
```
Here's a quick rundown of the options:

* The name is just the name of the scene, again like wrapper scenes this MUST be the same as the scene name and MUST be added to the build profile before it will work
* `ReloadIfSceneExists` just tells us if we try loading the same scene should it unload and then load it again(like calling `GoToScene("Level1")` to restart a level) this is usually true for main scenes.
* Dependencies is here to define what scenes should be loaded for this scene. In the example you can see the main menu has a dependency on the `SaveGameManager`(so the main menu can load save games) and then the level relies on `GameDataManager` and `SaveGameManager`, `GameDataManager` is the dependency in my case of all levels, since that's where things like how many lives you have, or your score lives. 
* Allowed Transitions is used for the Transition Manager which we'll get to later, but these names let you do things like have `"BattleTransition"` that will only show when entering a battle!

# Requried Scene Setup

I traditionally set up my Required Scene like this, though I also often add a CinemachineCamera to the scene as well as an EventSystem not shown here.

<img width="266" height="177" alt="image" src="https://github.com/user-attachments/assets/281a2e68-ebaf-4980-97f1-fc4a1c3c92f5" />

The SceneController and TransitionDriver GameObject's just have the script of the same name. The Canvas is just a normal canvas, with the sort order cranked all the way to max(32767) And then the objects inside the canvas are Images with various materials using a Transition Script. I have some built in variants like ImageFade, Pixelate, Checkerboard, and Swirl you can check out in the package folder under TransitionAssets.

On the TransitionDriver be sure to assign the Canvas, and CurrentTransition once you have a transition set up.

IMPORTANT: leave the the Message Hub Name as "TransitionDriver" for this, it needs to be named that for the SceneController to talk to it. This is here as the transition tool can also be used locally in a scene for things like local transitions, but this tutorial won't cover this use case, for now ensure you DON'T Change the hub name. 

<img width="500" height="137" alt="image" src="https://github.com/user-attachments/assets/7916af4a-001b-4c67-9a8a-cc76a022075b" />

The SceneController doesn't need config here since it's all in the SceneControllerJSON.json file!

# Using the SceneController

There's a few ways, and a few helpers to help you along The first is just using it in code

## Going to a scene in Code
```cs
public class Player : MonoBehaviour
{
    int health = 100;

    public void Update()
    {
        if(health <= 0)
        {
            SceneController.GoToScene("GameOver");    
        }
    }
}
```
Using the static `SceneController.GoToScene()` function will let you go to any scene defined as a main scene in the SceneControllerJSON 


## Using a UI Button
Sometimes you want a button in your UI to take you to a scene like in the main menu!

To do that we have a very simple ScriptableObject called the `SceneController_TransitionKeyObject` which lets you define the SceneName in a ScriptableObject and then use that Object reference to trigger going to the scene with `GoToScene()`

The ScriptableObject is very simple: 

<img width="489" height="144" alt="image" src="https://github.com/user-attachments/assets/fefc6235-9526-4ee9-b7f4-31bb710285d3" />

Once Made Just bind the `GoToScene()` function to the on click of a button in the UI:

<img width="475" height="106" alt="image" src="https://github.com/user-attachments/assets/68fafe7f-b5f4-434d-891e-554140c224c5" />


You can also use this in a script like this:

<img width="492" height="155" alt="image" src="https://github.com/user-attachments/assets/05668bd3-cb16-40fc-9393-cfb9566cca9a" />

```cs
public class Player : MonoBehaviour
{
    [SerializeField] SceneController_TransitionKeyObject GoToGameOver;
    int health = 100;

    public void Update()
    {
        if(health <= 0)
        {
            GoToGameOver.GoToScene();    
        }
    }
}
```
This can sometimes be preferable, as you then don't need to hard-code the scene name, and multiple places in your game can reference the same ScriptableObject making refactoring easier if the scene name changes. 

# Known Issues
Currently there's one known issue, unfortunately the "ReloadIfExists" setting currently doesn't work properly for wrapper scenes and should always be false, If set to true, due to some stuff with Unity and it's Async Load/Unload logic, it will cancel the unload of a scene if a Load of the same scene is triggered before completion. Leading to 2 copies of the wrapper scene. 

This setting should remain true on for normal scenes, though this may be an issue there, and I haven't tested for it. 

Unfortunately fixing it will require a major overhaul to add async/await to the system to ensure the unloads are complete before starting the scene loading. But I don't want to break anything right now as It's not a high priority fix. 