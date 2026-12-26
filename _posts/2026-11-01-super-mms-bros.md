---
title: 21. The newest edition of Smash Bros looks very odd 🤔
description: Turning people from middle school into playable characters that beat up each other 👊
published: true
image: 'mms-bros/thumbnail.png'
math: false
---

[Github repo here](https://github.com/Marcrulo/SuperMMSBros)

[Play online]('https://marcrulo.github.io/SuperMMSBros/')

[Play locally]('https://github.com/Marcrulo/SuperMMSBros/releases')


## [](#prologue)Prologue
As you can tell from last month's project, I'm in the mood for making games, hence I'll do that again! I have always wanted to create a game similar to Super Smash Bros, but it takes forever to build anything remotely playable, if you were to create it from scratch. But with AI, I can get my vision into the world. The vision for this game was to make it a tribute to the existing game, while also being a shitpost, with a bunch of inside jokes. The characters are meant to be recognizable to my friends from middle school, and is meant for fun. It was super fun to make, and will hopefully be more fun to share with them.

Anyway, here's the trailer (parody of Super Smash Bros Brawl trailer):

{% include youtube.html id="iEig5C2j_QA" %}


## [](#components)Components

I used the [Godot](https://godotengine.org/) game engine, as every component is code-based, meaning that I don't ever have to interact with the editor. The obvious upside is that I can vibe-code a game this way. 

### [](#stage)Stage
I started by recreating the iconic Smash Bros battlefield stage format, which consists of a main platform, and 3 smaller platforms above it. It is rendered in a way that adds some depth to the stage, while still keeping everything 2D. The backgrounds are pixelated versions of images from locations in Hillerød, the place I grew up and where "Marie Mørks Skole" (MMS) is located. The music was picked loosely based on the location. The main stage used a remix of the MMS classic, "I østen stiger solen op".

### [](#player)Player
I'd love to go into details about the inside-jokes surrounding these characters, but let's try to stay out of trouble - this is publicly available on the internet after all. The pixel-art was based on what images I could find on the internet, or simply recreated from memory. Movement is mostly shared beteween characters, and is meant to feel similar to Smash Bros. Same goes for the movesets, although these are tailored to each character. Most characters have both "neutral" moves and "special" moves that make each character unique. They can all shield, dodge, and ledge grab.

### [](#menus)Menu and CPUs
The game also contains a character + stage selection screen, that tries to be very exciting and lively, with options for CPU players as well. CPU players are actually surprisingly good, and are trained using reinforcement learning. 
