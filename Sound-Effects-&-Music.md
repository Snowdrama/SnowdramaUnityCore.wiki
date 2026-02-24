# Sound Effects

Sound effects are done as messages, there are 

In your scene would should have a `MessagedSoundPool` in the scene
before you use this, I suggest using a required scene to set up a global
pool. See the `Scene Controller` section for more about scene management
tools.

Here's an example of a gun class that fires a bullet sound effect when it shoots.

```cs
public class Gun : MonoBehaviour
{
	[SerializeField] private AudioClip gunSound;
	public void Shoot(){
		//...other shoot things...
		//there are also pools for UI sounds: PlaySoundMessage
		//and sounds that play in 2D space: PlaySoundMessage2D
		Messages.GetOnce<PlaySoundMessage3D>().Dispatch(
			//the sound itself
			gunSound,
			//position in 3D space
			this.transform.position,
			//this tells the mixer what to use
			//so in audio there can be voice/sound/music sliders
			"Sounds",
			//the base level loudness, before being altered by
			//the mixer volume 
			1.0f 
		);
	}
}
```
If you're doing this very often or have something that will play more than onece in it's lifespan you should cache the message and not use the `GetOnce()` function every time!
```cs
public class Gun : MonoBehaviour
{
	[SerializeField] private AudioClip gunSound;
	PlaySoundMessage3D playSound;
	
	public void Start(){
		playSound = Messages.Get<PlaySoundMessage3D>();
	}
	
	public void Shoot(){
		//...other shoot things...
		//there are also pools for UI sounds: PlaySoundMessage
		//and sounds that play in 2D space: PlaySoundMessage2D
		playSound.Dispatch(
			//the sound itself
			gunSound,
			//position in 3D space
			this.transform.position,
			//this tells the mixer what to use
			//so in audio there can be voice/sound/music sliders
			"Sounds",
			//the base level loudness, before being altered by
			//the mixer volume 
			1.0f 
		);
	}
}
```

# Music
There's a music helper as well the `MessagedMusicPlayer` that can change songs. 

Unlike the sound effect, we load all the music into the player that goes in the required scene, so instead of passing in the AudioClip we just request it by name.

```cs
//PlayMusicRequestMessage(string songName, float transitionSpeed)
Messages.Get<PlayMusicRequestMessage>().Dispatch("Song Name", 1.0f);
```
