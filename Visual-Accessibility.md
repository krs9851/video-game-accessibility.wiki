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

### Expanded Steps