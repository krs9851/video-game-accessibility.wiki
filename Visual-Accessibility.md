# What counts as visually-related accessibility features

<p>Visual accessibility features are related to how players can identify and understand visual content in your game.</p> 

<p>People need to be able to understand and identify your content in order to interact with it. For example, if red text signifies something and green text signifies the opposite, how would someone with color-blindness identify the difference in content? If there is an important chunk of text that you need to read quickly, how would someone with dyslexia be able to understand that content? If there is a small icon at the bottom of the screen that identifies an enemy is approaching turns on, how would someone who cannot see small detail identify that change?</p>

<p>By following the instructions in this <a href="https://github.com/krs9851/video-game-accessibility/tree/main/Visual%20Accessibility">github repository</a>, you can implement some unity features that improve the visual accessibility of your game. However, this is not all you will need to do. Some features are game-specific, like important animations, dialogue voice-overs, and UI layouts. To learn about more visual accessibility features, we recommend the following resources:</p>

<ul>
<li><a href="https://caniplaythat.com/2020/01/18/basic-accessibility-options-for-blind-and-low-vision-players/">Can I Play That?</a></li>
<li><a href="https://gameaccessibilityguidelines.com/">Game Accessibility Guidelines</a></li>
</ul>

<p>Something important to remember is that blindness and low vision include a variety of conditions and abilities. <a href="https://www.afb.org/blindness-and-low-vision/eye-conditions/low-vision-and-legal-blindness-terms-and-descriptions">Out of all documented people with "eye disorders", only 15% are totally blind and have no residual vision.</a> Your game does not have to be audio-only to be accessible to some people with low vision and blindness. That being said, the more work you put in, the more people can play and enjoy your game.</p>

## Font Adjustments

<p><a href="https://github.com/krs9851/video-game-accessibility/tree/main/Visual%20Accessibility">For basic instructions and definitions, click here.</a></p>

### Definition

<p>Font is the style of your text. There is no right or wrong font to choose for your game. However, only having single font is not accessible. Reading very stylized fonts can be very difficult for players, especially players with disabilities.</p> 

<p>We recommend having at least three options: the original font, a simple sans-serif font, and a dyslexia-friendly font. The more diverse options you add the more accessible it is. For example, adding a font specifically for people with low vision or a serif font. There are a number of fonts designed specifically for people with low-vision, including <a href="https://brailleinstitute.org/freefont">Atkinson Hyperlegible</a>. For dyslexia-friendly fonts, we recommend <a href="https://opendyslexic.org/">Open Dyslexic</a>.</p>

### Why Do This?

<p>Having changeable font is important to a variety of disabilities, including low vision, blindness, dyslexia, and other reading-based disabilities. If your font is hyper-stylized, it can even be difficult for people without disabilities to read it.</p>

<p>No matter your game's type, you will have to spend a lot of time on your game's written content. If a player cannot read that content, then they cannot appreciate the time and effort you put in. Changing font is a limited amount of work, for a big reward.</p>

### Required Knowledge

<p>Before trying this, you should have a basic understanding of the Unity Editor, C#, and UI game objects.</p>

### Expanded Steps

<p>Steps:</p>

<ol>
<li>Decide what your original, sans-serif, and dyselxia friendly fonts will be
<ul>
<li>You are not limited to three different fonts</li>
<li>Import those fonts into your project and, optionally, <a href="https://docs.unity3d.com/Packages/com.unity.textmeshpro@4.0/manual/FontAssetsCreator.html">make TextMeshPro versions of the .otf files</a>
<ul>
<li>If you only use Text components, you do not need to make a TextMeshPro font asset. Otherwise, you need a TextMeshPro font asset for each of the different fonts</li> 
</ul>
</li>
</ul>
</li>

<br />

<li>Import the <a href="https://github.com/krs9851/video-game-accessibility/blob/main/Visual%20Accessibility/changingfontpackage.unitypackage">changingfontpackage.unitypackage</a> or download the <a href="https://github.com/krs9851/video-game-accessibility/blob/main/Visual%20Accessibility/ChangingFont/Assets/_Scripts/FontManager.cs">FontManager.cs</a> script into your own project
<ul>
<li>The FontManager.cs script manages font changes for all of the gameObjects in the current scenes</li>
<li>The FontManager.cs script should always exist to change fonts as scenes change</li>
<li>All canvases must be able to call the Register function when they spawn. You can use <a href="http://www.unitygeek.com/unity_c_singleton/">Singleton functionality</a> to do this</li>
<li>When a scene is loaded or unloaded, the SceneChange function must be called</li>
</ul>
</li>

<br />

<li>Make an empty gameObject and attach the FontManager.cs script. Give it the fonts you chose in the proper order
<ul>
<li>Your original font should be the top font of FontsPro and Fonts in the editor. All other fonts can be in any order, but must stay consistent</li>
<li>The order of fonts in the FontsPro and Fonts serialized variables must stay consistent between them. For example, FontsPro would be original, sans-serif, dyslexia friendly and Fonts would be original, sans-serif, dyslexia friendly</li>
</ul>
</li>

<br />

<li>Use the <a href="https://github.com/krs9851/video-game-accessibility/blob/main/Visual%20Accessibility/ChangingFont/Assets/Prefabs/Dropdown.prefab">Dropdown prefab</a> as an example for how to set up the dropdown that changes font options
<ul>
<li>You will need a dropdown that contains font names or categories in the same order as FontsPro and Fonts in the FontManager.cs editor</li>
<li>Do not have the scipt FontManager.cs attached to your dropdown, unless you have skipped step 3</li>
<li>When OnValueChanged is called for the dropdown, it should call the ChangeFont function of FontManager.cs
<ul>
<li>The value of the dropdown will correspond to the index of FontsPro and Fonts</li>
</ul>
</li>
</ul>
</li>

<br />

<li>Call the SceneChange function of FontManager.cs every time the scene changes
<ul>
<li>Every time a scene is loaded or unloaded, the text that exists changes, and therefore the fonts must be changed</li>
<li>The font will change even for text objects that are inactive</li>
</ul>
</li>

<br />

<li>Call the Register function of FontManager.cs every time a canvas or text (including TextMeshPro) gameObject is spawned in the scene, and pass in the canvas or text gameObject
<ul>
<li>If you spawn in a gameObject that contains or is a text gameObject object (ex. canvas, button, TextMeshPro element), it must call Register</li>
<li>Spawning a gameObject means calling the Spawn function, not just setting a gameObject to active. All gameObjects originally in the scenes loaded, active or inactive, have their font changed</li>
</ul>
</li>

</ol>
    
        

    
    Make an empty gameObject and attach the FontManager script. Give it the fonts you chose in the proper order
        Make sure that the order for Fonts Pro and Fonts are the same
    Use the [Dropdown prefab](https://github.com/krs9851/video-game-accessibility/blob/main/Visual%20Accessibility/ChangingFont/Assets/Prefabs/Dropdown.prefab) as an example for how to set up the dropdown that changes font options
        We do not recommend having the scipt FontManager.cs attached to your dropdown, that was just to showcase how to format the script
        The dropdown options should correspond to the font types you chose and imported. (ex. pixel font, sans-serif, dyslexia friendly, etc)
        Make sure the order in the dropdown matches the order for Fonts Pro and Fonts in FontManager.cs
        When OnValueChanged is called for the dropdown, it should call the ChangeFont function of FontManager.cs
    Call the SceneChange function of FontManager.cs every time the scene changes
    Call the Register function of FontManager.cs every time a canvas gameObject is spawned in the scene, and pass in the canvas