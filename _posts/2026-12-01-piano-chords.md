---
title: 22. Piano chords app for minimal hand movement 🖐️🎹
description: Apparently I'm just too lazy to move my hands
published: true
image: 'piano-chords/thumbnail.png'
math: false
---

[Github repo](https://github.com/Marcrulo/PianoChordsApp)

[App download](https://github.com/Marcrulo/PianoChordsApp/releases/latest/download/PianoChords.apk)


## [](#prologue)Prologue
I'm gonna be honest - I had more ambitious plans for this month, but it has been a surprisingly busy December this year. To stay on schedule, I built an app I have wanted for some time now. You see, I like playing songs on piano - not those classical pieces. SONGS! But I need chords for those. The best website for displaying chords alongside is [Ultimate Guitar](https://www.ultimate-guitar.com/), a website meant for guitar chords that include piano as well. It is qutie annoying to use on the phone, especially since its filled with ads. So now I created a super simple ad free version. Not only that, but I also added a feature for ***inverting chords*** to optimize for minimal hand movement. This basically means that instead of playing all chords in the root position, the entire chord is *moved* left or right, moving the left- or rightmost key up an octave. 

![chords]({{ site.baseurl }}/assets/images/piano-chords/chords.png "chords")


## [](#chord-inversion)Chord Inversion
Not convinced yet? Okay, fair. Consider above picture. It should which fingers to use for different keys, for chords played in the order: Em, C, D, Asus4, Am. Keys marked in green are *moved finger to this new position*, yellow means *switch finger*, red means *finger moved from key*, and grey means *finger same as before*.  

It optimizes for lowest number of finger changes across an entire song, and uses the number of half-step differences as a tie-breaker.

Notice how elegently we go from D-major to Asus4. If you were to play these in their "root form", you'd have to move your hands way more:

![chords-orig]({{ site.baseurl }}/assets/images/piano-chords/chords-orig.png "chords-orig")

This is something that will hopefully make me better at spotting these inversions, so I can focus more on movement in my right hand during play. 


## [](#app)App(?)
The rest of the app is trivial and can be found in the [appendix](https://github.com/Marcrulo/PianoChordsApp)

Okay, this was a very anticlimactic ending to the year, but like... did you see previous months project? It's a full game! With a trailer!

Anyway, I wish you (whoever you might be) a Merry Christmas and a Happy New Year! :-)
