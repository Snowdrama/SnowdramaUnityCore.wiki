# Basic concepts

The scene management tool breaks things down into 3 types of scenes

* Required Scenes
* Wrapper Scenes
* Main Scenes

There can only ever be 1 Main scene at a time, and switching to a different main scene will always replace the current main scene

Required scenes live in global space for the duration of the application, these are good places to put things like EventSystem, a Camera if you use Cinemachine, or global game management controller. For this all to work we need at least 1 Required scene, and this is where our SceneController and TransitionManager will live.

Wrapper scenes are useful for scenes that "wrap" a subset of scenes, useful for having a scene that has an object to store data that gets carried between scenes. These scenes only get unloaded if a main scene isn't wrapped by a scene, for example if a Wrapper Scene named `WrapperA` wraps both Main Scenes named `MainX` and `MainY` but not `MainZ` switching from `MainX` to `MainZ` will unload `WrapperA` and switching back from `MainZ` to `MainY` will automatically load `WrapperA` 

//TODO: Need to add a diagram

# Getting Started

First let's create the Scene Controller JSON file which is where you define the layout of your project

You can find that in the right click menu under `Create -> Snowdrama -> Transitions -> Create Scene Controller JSON`

# The Sample JSON

If we examine the created json you can see it's broken into the 3 parts, as well as having a console message toggle.

### Required Scenes
Required scenes are easy and straightforward, by default we put a `RequiredScene` in just because we will need a place to put our `SceneController` and `TransitionController` We'll set this up later
```
"RequiredScenes": [
    "RequiredScene"
]
```
### Wrapper Scenes
For wrapper scenes we have a few settings:
```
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
* The name is the name of the scene this MUST be the same as the scene name and MUST be added to the build profile before it will work
* `ReloadIfSceneExists` just tells us when transferring from one main scene to another, should the wrapper also get reloaded, usually this is false but the option is there in case it's required for some use case I didn't think of. 
* Finally we have dependencies, which just define if the wrapper need a wrapper, in the example my `GameDataScene` relies on my `SaveGameManager` this is just an example but if you want to understand why you can later check out my [Save game system](./Save-game)
```
### Main Scenes
This is where the meat of your game will live. 
```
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
```
