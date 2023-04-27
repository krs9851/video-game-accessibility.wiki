# What counts as hearing-related accessibility features?
Hearing accessibility features are any features that deal with sound.

By following the instructions in this <a href="https://github.com/krs9851/unity-accessibility/tree/main/Hearing%20Accessibility">github repository</a>, you can implement some unity features that improve the hearing accessibility of your game. However, this is not all you will need to do. Some features are game-specific, like multiplayer voice chat. To learn about more hearing accessibility features, we recommend the following resources: 
<ul>
<li><a href="https://caniplaythat.com/2019/07/11/basic-accessibility-options-for-deaf-hoh-players/">Can I Play That?</a></li>
<li><a href="https://gameaccessibilityguidelines.com/">Game Accessibility Guidelines</a></li>
</ul>

## Closed Captions and Volume Control

<a href="https://github.com/krs9851/unity-accessibility/tree/main/Hearing%20Accessibility">For the basic instructions and definitions, click here.</a>

### Definition

Closed captions and volume control are two separate systems, but we find that it is easier to implement both at once. 

Captions are text versions of sound-based information. Try not to describe the sound, instead describe what the sound means. For example, a player snoring would be represented by [person snoring], instead of [sound of rhythmic grumbling]. A player should be able to enable or disable the closed captions, although we recommend having them enabled in the beginning. 

All sound-based information should be available to the player. That being said, not all sound-based information is equally important. Having critical information in bold, or being able to disable non-critical closed captions, is very important. 

Volume control is the way the player can customize what sounds plays at what volume. Your volume controls should allow the player to change the volume between 0 and 200 percent of its original value. For example, if an audio source usually plays at a volume of 0.5, changing it to 200% would change the volume to 1. If an audio source plays at a volume of 0.4, changing it to 50% would change it to a volume of 0.2. 

Like closed captions, having different volume controls for critical and non-critical sounds is important. You should have a overarching volume control that changes all volume, and then options to independently control different sound types. 

### Why Do This?

<p>Having closed captions and volume controls are very important for a variety of disabilities.</p> 

<p>For example, people with sensory overload may benefit from silencing unnecessary sounds and turning on closed captions instead. People who are Deaf or Hard of Hearing may need closed captions to fully experience or understand your game. For people who have low vision or blindness, enhancing the volume of critical sounds and lowering the volume of non-critical sounds may help them interact with the important parts of the game.</p> 

<p>Remember, there is no correct way to understand and interact with your game's sound-based information.</p>


### Required Knowledge

Before trying this, you should have a basic understanding of the Unity Editor, C#, <a href="https://gamedevbeginner.com/scriptable-objects-in-unity/">Scriptable Objects</a>, Enums, <a href="http://www.unitygeek.com/unity_c_singleton/">Singleton</a>, and UI game objects.

### Expanded Steps
<ol>
<li>Decide what categories of sounds will exist in your game
<ul>
<li>At minimum, there should be two categories: music and sound effects</li>
<li>For the example I give, there are four categories: critical music, critical sound effects, ambient music, ambient sound effects</li>
</ul>
</li>

<br />

<li>Import the HearingPackage.unitypackage or copy the following scripts into your own project: SoundInfo.cs, SO_SoundInfo.cs, SoundManager.cs, ButtonManagerSound.cs
<ul>
<li>The SoundInfo script is a component of the SO_SoundInfo script, and is used to store sound-related information</li>
<li>The SO_SoundInfo script is the base for a scriptable object asset, and will be how you input and retrieve sound-related information</li>
<li>The SoundManager script is what manages the volume and captions for the game</li>
<li>The ButtonManagerSound script is attached to the ClosedCaption prefab and alerts the SoundManager of changes to the player chosen volume and captions</li>
</ul>
</li>

<br />

<li>Change the Singleton functionality in SoundManager.cs to your own version
<ul>
<li>Remove lines 27-28 and 32-33</li>
<li><a href="http://www.unitygeek.com/unity_c_singleton/">Add in a your own Singleton script and make SoundManager inherent from it</a></li>
</ul>
</li>

<br />

<li>Change the SoundType enum to fit your sound categories
<ul>
<li>The SoundType enum is found in the SoundManager script</li>
<li>The SoundType enum should include allSound and then the sound categories that you picked</li>
</ul>
</li>

<br />

<li>Create the so_SoundInfo scriptable object and insert different sounds
<ul>
<li>Right click the project editor and then go to Create > ScriptableObjects > Sound > Info to create the so_SoundInfo asset</li>
<li>To edit the fields in the so_SoundInfo scriptable object asset, change the SoundInfo script</li>
<li>The closed caption field should have the string that will be shown up to the user if closed caption are enabled</li>
<li>The audio clip field should correspond to the audio clip sent to SoundManager. Do not have audio clips with the same name</li>
<li>The initial volume is the value that that the clip should play at 100% volume</li>
<li>The music type field should have the type of sound that the clip falls under. The value should not be allSound</li>
<li>The is music field should be checked if the audio clip is music</li>
</ul>
</li>

<br />

<li>Either add the "Volume & CC" and "ClosedCaptions" prefabs to your scene or recreate them. 
<ul>
<li>All UI elements should be in a persistent scene and not destroyed when the scenes change</li>
<li>The "ClosedCaptions" prefab shows the caption versions of the currently activated sounds</li>
<li>The "Volume & CC" prefab allows the user to change what captions are enabled and the volume of certain sounds</li>
<li>The "Control" and "ClosedCaption" prefabs are children of the "Volume & CC" and "ClosedCaptions" prefabs
<ul>
<li>If you need more volume and closed caption controls, add more "Control" prefabs as the children of "Volume & CC"</li>
<li>If you need more closed caption levels (ie. more than four sound types), add more "ClosedCaption" prefabs as the children of "ClosedCaptions"</li>
</ul>
</li>
</ul>
</li>

<br />

<li>Create the gameObject SoundManager and give it the SoundManager.cs script and a audio source 
<ul>
<li>The SoundManager should exist in a persistent scene, meaning it is not destroyed at any point in the game</li>
<li>Make sure all serialized variables have their corresponding values before trying to play the game</li> 
<li>The so_SoundInfo field needs to be given the scriptable object asset</li>
<li>The audioSource field needs the audio source for music</li>
<li>The closedCaptions field needs the "ClosedCaption" game objects from top to bottom</li>
</ul>
</li>

<br />

<li>Call the PlayMusic and PlaySound functions to play sounds
<ul>
<li>SoundManager.Instance.PlaySound(selectedAudioClip) returns the volume an individual game object should play the selected audio clip at and creates the closed captions</li>
<li>SoundManager.Instance.PlayMusic(selectedAudioClip) plays the selected audio clip as music on a loop and creates the closed captions</li>
</ul>
</li>

</ol>