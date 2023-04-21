# What counts as mental health-related accessibility features
Mental health is health, and needs to be treated seriously when designing your game. 

People need to be able to safely interact with your game's content, or be able to make the informed choice to avoid it. For example, if your game is about government surveillance, it may not be safe for someone with delusions to interact with it. Just like flashing light warnings show before a user plays a video game, content warnings should be shown too. We recommend putting it in a content warnings sub-menu. That way it still is a surprise to the general audience, but accessible to those who need it. 

If certain potentially damaging themes exist in your game, but can be suppressed without changing the overarching game play, you may want to consider using <a href="https://assetstore.unity.com/packages/tools/integration/ink-unity-integration-60055">Ink</a> and the <a href="https://github.com/krs9851/unity-accessibility/tree/main/Mental%20Health%20Accessibility">content suppression / summarization system found in this GitHub repository</a>. However, this only suppresses or summarizes text-based content. For visual or auditory content, you will need game-specific solutions.

Themes that need content warnings:
<ul>
<li>Unreality (the idea that real things are not in fact real)</li>
<li>Surveillance</li>
<li>Violence</li>
<li>Sexual content</li>
<li>Abuse</li>
<li>Death</li>
<li>Bigotry</li>
<li>Medical content</li>
</ul>

## Content Supression / Summarization
[For the basic instructions and definitions, click here.](https://github.com/krs9851/unity-accessibility/tree/main/Mental%20Health%20Accessibility)

### Definition

While content warnings tell a player what will be shown, a content suppression system actually changes the content shown to make it safer to consume. There are three different options that the player can see: the original sensitive content, the summation of the original sensitive content, and no sensitive content at all. You will have to write the original content and summation, but the functions to change the content has already been written. 

All of this is controlled in Ink, a narrative scripting language that connects to Unity. Of course, as long as you use Ink, you do not have to integrate with Unity at all. You will be able to decide what sensitive content categories are applicable to your game, and make variables representing that. 

### Why Do This?

Not only does this helps players with mental illnesses like PTSD and OCD, it also gives your game more flexibility. For example, a trans person may want to play a game about the trans experience, but does not want to read about transphobia. This content suppression system will allow that, without compromising your original game experience. In addition, if you turn the content suppression on, it can also allow you to showcase your game in more kid-friendly spaces. 

However, even if this only helps a small percentage of your players, it is still important. Not all games can be safe for everyone, but it should be safe for those who want to consume the overarching content of your game. 

### Required Knowledge

This tutorial is not meant to teach you Ink. [To learn Ink, click here.](https://github.com/inkle/ink/blob/master/Documentation/WritingWithInk.md) It is also not meant to teach you how to use Ink in Unity. [To learn how to integrate Ink with Unity, click here.](https://videlais.com/2019/07/08/unity-ink-part-1-importing-and-testing/) 

Once you understand the basics of Ink and Unity integration, you are ready to learn how to create a content suppression system. 

### Expanded Steps

#### Version 1: Advanced.ink
<ol>

<li>Make a list of all content modifiers: "LIST contentWarnings = ..."
<ul>
<li><a href="https://github.com/inkle/ink/blob/master/Documentation/WritingWithInk.md#1-basic-lists">To learn about Ink lists, click here</a></li>
<li>Each content modifier should be separated with a comma. (ex. "LIST contentWarnings = violence, medical, bigotry"</li>
<li>You can edit this list at any time to add more content modifiers</li>
<li>An example can be found in Advanced.ink</li>
</ul>
</li>

<br />

<li>Make a variable called summary: "VAR summary = false"
<ul>
<li><a href="https://github.com/inkle/ink/blob/master/Documentation/WritingWithInk.md#part-3-variables-and-logic">To learn more about Ink variables, click here</a></li>
<li>This variable can be copy and pasted from Advanced.ink</li>
<li>The summary variable determines if modified content is totally removed or instead summarized</li> 
<li>
</ul>
</li>

<br />

<li>Copy and paste all of the functions in the Advanced.ink file
<ul>
<li><a href="https://github.com/inkle/ink/blob/master/Documentation/WritingWithInk.md#5-functions">TO learn more about Ink functions, click here</a></li>
<li>The three functions are: showContent(warning, content, summaryContent), changeWarning(warning), and changeSummary(value)
<ul>
<li><a href="https://github.com/krs9851/unity-accessibility/blob/main/Mental%20Health%20Accessibility/InkExamplesCW/Advanced.ink">The functions are lines 50 to 70 of this file</a></li>
</ul>
</li>
</ul>
</li>

<br />

<li>Make choices that call changeWarning and changeSummary to allow the user to customize what they see
<ul>
<li><a href="https://github.com/krs9851/unity-accessibility/blob/main/Mental%20Health%20Accessibility/InkExamplesCW/Advanced.ink">In Advanced.ink, this would be lines 10-42</a></li>
<li>You will need to customize the knot determine (=== determine ===) to reflect your chosen content modifiers</li>
<li>Each content modifiers (determined by the list contentWarnings) should have an option to be turned on and off</li>
<li>This code should be accessible from a player choice in the beginning of the story, and if possible, throughout the game</li>
</ul>
</li>

<br />

<li>Show sensitive content with showContent
<ul>
<li>Call the function showContent whenever sensitive content is being given to the user</li>
<li>To call the function, surround it wit {} and give the type of contentWarnings, the original content, and the summarized content</li>
<li>The original content and summarized content should be in quotes</li>
<li>If you do not call showContent and pass in the sensitive content, then the content suppression system will not work</li>
</ul>
</li>


</ol>

#### Version 1: Beginning.ink

<ol>

<li> Make a variable for each of the content modifiers and set it to false
<ul>
<li><a href="https://github.com/inkle/ink/blob/master/Documentation/WritingWithInk.md#part-3-variables-and-logic">To learn more about Ink variables, click here</a></li>
<li>If you want content modification to be the default, set each of the content warnings to true</li>
<li><a href="https://github.com/krs9851/unity-accessibility/blob/main/Mental%20Health%20Accessibility/InkExamplesCW/Beginner.ink">An example of content modifier variables can be found from lines 2-4</a></li>
</ul>
</li>

<br />

<li>Make a variable called summary: "VAR summary = false"
<ul>
<li>This variable can be copy and pasted from Beginner.ink</li>
<li>The summary variable determines if modified content is totally removed or instead summarized</li> 
</ul>
</li>

<br />

<li>Copy and paste all of the functions in the Beginner.ink file
<ul>
<li><a href="https://github.com/inkle/ink/blob/master/Documentation/WritingWithInk.md#5-functions">TO learn more about Ink functions, click here</a></li>
<li>The three functions are: showContent(warning, content, summaryContent), changeWarning(warning), and changeSummary()
<ul>
<li><a href="https://github.com/krs9851/unity-accessibility/blob/main/Mental%20Health%20Accessibility/InkExamplesCW/Beginner.ink">The functions are lines 48 to 61 of this file</a></li>
</ul>
</li>

<br />

<li>Make choices that call changeWarning and changeSummary to allow the user to customize what they see
<ul>
<li><a href="https://github.com/krs9851/unity-accessibility/blob/main/Mental%20Health%20Accessibility/InkExamplesCW/Beginner.ink">In Advanced.ink, this would be lines 12-39</a></li>
<li>You will need to customize the knot determine (=== determine ===) to reflect your chosen content modifiers</li>
<li>Each content modifiers (determined by the variables made in step 1) should have an option to be turned on and off</li>
<li>This code should be accessible from a player choice in the beginning of the story, and if possible, throughout the game</li>
</ul>
</li>

<br />

<li>Show sensitive content with showContent
<ul>
<li>Call the function showContent whenever sensitive content is being given to the user</li>
<li>To call the function, surround it wit {} and give the type of contentWarnings, the original content, and the summarized content</li>
<li>The original content and summarized content should be in quotes</li>
<li>If you do not call showContent and pass in the sensitive content, then the content suppression system will not work</li>
</ul>
</li>

</ol>


   


    
    


