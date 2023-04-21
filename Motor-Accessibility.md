# What counts as motor-related accessibility features?
Motor accessibility features are any features that deal with the way users give input. If your game uses only click and point functionality to play, how do users click and point? With a mouse? With a joystick? With a custom controller? There is no right or wrong way to interact with your game, what matters is the experience.   

By following the instructions in this github repository, you can implement some unity features that improve the motor accessibility of your game. However, this is not all you will need to do. Some features are game-specific, like key smashing or keyboard-only modes. To learn about more motor accessibility features, we recommend the following resources: 
<ul>
<li><a href="https://caniplaythat.com/2019/07/04/basic-accessibility-options-for-mobility/">Can I Play That?</a></li>
<li><a href="https://gameaccessibilityguidelines.com/">Game Accessibility Guidelines</a></li>
</ul>

If you have more motor accessibility features (or accessibility features in general) that you want to make open source, feel free to make a pull request from a repository fork and we will happily review and add it! You can also use github discussions to ask any questions or suggest additions. 

## Key Rebinding/Remapping
[For the basic instructions and definitions, click here.](https://github.com/krs9851/unity-accessibility/tree/main/Motor%20Accessibility)

### Definition
Key rebinding, also known as key remapping, allows users to choose what actions they use to interact with your game. For example, if pressing "A" makes your character jump, key rebinding would allow the player to change the input so "Spacebar" makes the character jump. All keys should have the option to be rebound, including UI keys. For example, if the "Enter" key presses a UI button, players should be able to change that to another key. 

### Why Do This?
There are many players that benefit from key rebinding. Many of those players benefit for reasons unrelated to accessibility or disability. For example, some players simply prefer using the W, A, S, and D keys to move instead of the arrow keys. But for players with certain disabilities, key rebinding can make the difference between being able to play your game or not. 

For players with chronic pain, not having to stretch their fingers across a game controller or keyboard could help reduce the pain associated with playing your game. For players with limb differences, being able change the keys to be accessible with only one hand or certain fingers could allow for more accuracy and speed when playing. For players with tremors, having keys farther apart could help prevent mistyping and performing unintended actions.  


### Required Knowledge
Before trying this, you should have a basic understanding of the Unity Editor, C#, UI game objects, and Unity's new Input System.


### Expanded Steps
<ol>

<li>Install the new <a href="https://docs.unity3d.com/Packages/com.unity.inputsystem@1.5/manual/index.html">Input System</a>
<ul>
<li>The Input System is the newer version of the built-in Input Manager</li>
<li>Key rebinding is not possible using this tutorial without the new Input System</li>
<li>You should install and start using the new input system as soon as possible, if you decide to follow this tutorial</li>
</ul>
</li>

<br />

<li>Create your Control Schemes
<ul>
<li>If you want to have multiple play styles or possible controllers, you'll want Control Schemes.
<ul>
<li>If you only want to use one specific type of input (ex. an x-box controller) and no other types, you can skip this step</li>
</ul>
</li>
<li>Some examples of control schemes are:
<ul>
<li>Keyboard and mouse</li>
<li>Mouse only</li>
<li>Keyboard only</li>
<li>Joystick and keyboard</li>
<li>Generic / any controller</li>
<li>X-Box controller</li>
<li>Switch controller</li>
<li>Etc</li>
</ul>
<li>This step is important if you have control schemes that overlap in the input type (ex. keyboard only overlaps with keyboard and mouse)</li>
</ul>
</li>

<br />

<li>Create your Input Actions and initial keybinds
<ul>
<li><a href="https://docs.unity3d.com/Packages/com.unity.inputsystem@1.0/manual/ActionAssets.html">Create your Input Actions and open the editor by following the instructions here</a></li>
<li>Any type of input you want from the user must be added to the Input Actions editor
<ul>
<li>For example, "Spacebar" to jump, "E" to interact, or arrow keys to move. One action, like "E" to interact, can trigger multiple things</li>
</ul>
</li>
<li>If you want duplicate controls for different actions **in the same Control Scheme**, comment out lines 64-71 in <a href="https://github.com/krs9851/unity-accessibility/blob/main/Motor%20Accessibility/UnityMotorAccessibility/Assets/_Scripts/ControlRebinding.cs">ControlRebinding.cs</a>. However, users can now change all actions to be the same input</li>
</ul>
</li>

<br />

<li>Create a gameobject that contains the <a href="https://docs.unity3d.com/Packages/com.unity.inputsystem@1.0/manual/Components.html#playerinput-component">Player Input component</a>
<ul>
<li>Make sure the Player Input component has the correct Input Actions in the Actions variable</li>
</ul>
</li>

<br />

<li>Either import the KeyrebindingPackage.unitypackage or recreate the scripts and gameobjects. At minimum you need: the <a href="https://github.com/krs9851/unity-accessibility/blob/main/Motor%20Accessibility/UnityMotorAccessibility/Assets/Prefabs/Rebind.prefab">prefab Rebind</a>, which contains the UI elements present in rebinding, and the <a href="https://github.com/krs9851/unity-accessibility/blob/main/Motor%20Accessibility/UnityMotorAccessibility/Assets/_Scripts/ControlRebinding.cs">ControlRebinding.cs script</a>
<ul>
<li>If you decide to use the <a href="https://github.com/krs9851/unity-accessibility/blob/main/Motor%20Accessibility/KeyrebindingPackage.unitypackage">KeyrebindingPackage.unitypackage</a>, you do not need to download the rest of the project. Instead, <a href="https://docs.unity3d.com/560/Documentation/Manual/AssetPackages.html">install the package</a></li>
<li>If you do not use the KeyrebindingPackage.unitypackage, you will need to copy and paste the scripts and recreate the prefabs. You will need to download all of <a href="https://github.com/krs9851/unity-accessibility/tree/main/Motor%20Accessibility/UnityMotorAccessibility">UnityMotorAccessibility</a> to see how the prefabs are made</li>
</ul>
</li>

<br />

<li>Create a Rebind prefab for each of your different keys by changing the serialized variables Input Action and Binding 
<ul>
<li>If you have three different <a href="https://docs.unity3d.com/Packages/com.unity.inputsystem@1.0/manual/ActionAssets.html#editing-bindings">bindings</a>, you will need three different Rebind prefabs
<ul>
<li>To have the prefabs visible, they must be children of a <a href="https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/UICanvas.html">canvas game object</a></li>
</ul>
</li>
<li>Each Rebind prefab will need to have the Input Action and Binding variables changed</li>
<li>Input Action corresponds to the action name (ex. movement) and binding corresponds to the index of the input (ex. up arrow key)</li>
<li>Binding indexes start at 0, and include the composite section headers</li>
</ul>
</li>

<br />

<li>Optional: Create a Rebinding Parent for different control schemes, using the <a href="https://github.com/krs9851/unity-accessibility/blob/main/Motor%20Accessibility/UnityMotorAccessibility/Assets/Prefabs/Rebinding%20Parent.prefab">Rebind Parent prefab</a> as an example.
<ul>
<li>The Rebinding Parent controls which control scheme is active and what Rebind game objects will be shown to the user. This is only necessary if control schemes overlap</li>
<li>If control schemes do not overlap, you should use <a href="https://docs.unity3d.com/Packages/com.unity.inputsystem@1.1/api/UnityEngine.InputSystem.PlayerInput.html#UnityEngine_InputSystem_PlayerInput_currentControlScheme">which control input is active</a> to determine which Rebind game objects are shown</li>
<li>You will already have the scripts and prefabs you need, if you have downloaded and imported the KeyrebindingPackage.unitypackage</li>
<ul>
<li>Otherwise you will need the <a href="https://github.com/krs9851/unity-accessibility/blob/main/Motor%20Accessibility/UnityMotorAccessibility/Assets/_Scripts/ControlSceneChange.cs">ControlSceneChange.cs script</a></li>
</ul>
</ul>
</li>
</ol>
 