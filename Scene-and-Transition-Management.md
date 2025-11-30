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