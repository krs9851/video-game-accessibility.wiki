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