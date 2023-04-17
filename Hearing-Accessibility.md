# What counts as hearing-related accessibility features?
Hearing accessibility features are any features that deal with sound. I

By following the instructions in this <a href="https://github.com/krs9851/unity-accessibility/tree/main/Hearing%20Accessibility">github repository</a>, you can implement some unity features that improve the hearing accessibility of your game. However, this is not all you will need to do. Some features are game-specific, like multiplayer voice chat. To learn about more hearing accessibility features, we recommend the following resources: 
<ul>
<li><a href="https://caniplaythat.com/2019/07/11/basic-accessibility-options-for-deaf-hoh-players/">Can I Play That?</a></li>
<li><a href="https://gameaccessibilityguidelines.com/">Game Accessibility Guidelines</a></li>
</ul>

## Closed Captions and Volume Control

<a href="https://github.com/krs9851/unity-accessibility/tree/main/Hearing%20Accessibility">For the basic instructions and definitions, click here.</a>

### Definition

Closed captions and volume control are two separate systems, but we find that it is easier to implement both at once. 

Captions are text versions of sound-based information. Try not to describe the sound, instead describe what the sound means. For example, a player snoring would be represented by [person snoring], instead of [sound of rhythmic grumbling]. A player should be able to enable or disable the closed captions, although we recommend having them enabled in the beginning. All sound-based information should be available to the player. That being said, not all sound-based information is equally important. Having critical information in bold, or being able to disable non-critical closed captions, is very important. 

Volume control is the way the player can customize what sounds plays at what volume. Your volume controls should allow the player to change the volume between 0 and 200 percent of its original value. For example, if an audio source usually plays at a volume of 0.5, changing it to 200% would change the volume to 1. If an audio source plays at a volume of 0.4, changing it to 50% would change it to a volume of 0.2. Like closed captions, having different volume controls for critical and non-critical sounds is important. You should have a overarching volume control that changes all volume, and then options to independently control different sound types. 

### Why Do This?

Having closed captions and volume controls are very important for a variety of disabilities. For example, people with sensory overload may benefit from silencing unnecessary sounds and turning on closed captions instead. People who are Deaf or Hard of Hearing may need closed captions to fully experience or understand your game. For people who have low vision or blindness, enhancing the volume of critical sounds and lowering the volume of non-critical sounds may help them interact with the important parts of the game. Remember, there is no correct way to understand and interact with your game's sound-based information. 


### Required Knowledge

Before trying this, you should have a basic understanding of the Unity Editor, C#, and UI game objects.

### Expanded Steps


