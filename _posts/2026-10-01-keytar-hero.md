---
title: 20. <s>Guitar</s> Keytar Hero - The rhythm game for pianists 🎹
description: For the people who think *Through the Fire and Flames* is too easy
published: true
image: 'keytar_hero/thumbnail.png'
math: false
---

## [](#prologue)Prologue
I have played the piano most of my life, but I have always preferred listening more energetic rock music, which rarely includes piano. Learning to play the guitar would probably have been more fitting - but I just really loved *playing* the piano. I guess playing and listening are not the same. The closest thing I ever got to playing guitar was to play a ton of Guitar Hero - a game I really adore. I recently realized that I could combine my love for playing piano with my love for energetic music and Guitar Hero.

My solution was to create ***Keytar Hero***...

{% include youtube.html id="7co7Q5bLZAE" %}


## [](#custom-charts)Custom Charts
With the inclusion of the left hand for the chords, we obviously need a system to determine what those chords should be. There are plenty of models that extract chords, and then I map them to the most relevant major or minor triad chord. These chords have a fixed mapping; all major chords are mapped to some 2-note combination, and the minor chords are mapped to some 3-note combination.

But why stop there?! There are plenty of uncharted songs, but I don't want to make those charts myself. Since there are already plenty of songs accompanied by charts, it becomes easy to train a machine learning model for generating tracks. I have had to apply one restraint though - quick strumming on the same note is close to impossible on the keyboard, meaning that the same keys can't be pressed to quickly in succession. The ML-generated tracks even exist in all 4 difficulties.