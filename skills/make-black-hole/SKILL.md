---
name: make-black-hole
description: Build a cinematic black hole over a dark sea in one HTML file, one graphics word at a time - accretion disk, gravitational lensing, ray-traced reflections, fractal turbulence, blackbody color, Doppler beaming, waves, galaxy, haze, bloom and film grade - with a picture to check after every word. Use when the user asks for a black hole, a space scene, gravitational lensing, a realistic galaxy or sci-fi background, or wants a flat space animation to look like a film.
license: MIT
---

# Make a black hole

You are building a real picture, not a drawing of one. Every ray of light is bent by gravity in a shader, and the film look follows from that. The user types ten words; after each one something visible changes.

## Before you start
Ask at most one question, and only if it is not clear: is this a **still**, a **loop** or a **live page**? If nobody says, make a live page that can also save a still.

Then read `references/ten-words.md` completely. It has the numbers. They are tested together: use them as they are first, change them only when the user wants a different look.

## Set up
1. One `index.html`. Plain WebGL2, one full-screen shader, no libraries, no images, no downloads.
2. One whole number, `WORD`, from 1 to 10. Every effect is switched on by `WORD >= n`. The `[` and `]` keys and `?word=7` change it. The user can now see each step, and you can find which step broke.
3. Two passes: the scene goes into a half-float texture, the grade goes to the screen.
4. Noise: a hash on whole numbers (`uvec3`), smooth 3D noise on top, 5 octaves. Hashes made from `sin()` show lines on some graphics cards.
5. Still mode, `?still=32`: average 32 frames, each moved by less than a pixel with new random numbers, then set `document.title = 'READY'`. This is what makes edges and water look filmed.
6. Live mode: blend each new frame 25% over the last one. It removes the sparkle on the water. Draw at one pixel per screen point, not at retina size.
7. Aim: focal length about 1.05 times the picture height for a wide picture. In a tall picture, widen it until the whole disk fits.

## Then, for each word from 1 to 10
1. Say the word and, in one plain sentence, what it will change.
2. Build only that word.
3. Take a still and **look at it**. Compare it with "Good" and "Common mistake".
4. Wrong? Fix it now. A mistake in word 2 cannot be hidden by word 10.
5. Show the user the picture, then go on.

If the user wants it all at once, still build in this order and still look at every step yourself.

## Last check, before you say it is done
| Look at | It should be | If not |
|---|---|---|
| The circle in the middle | Black, with one fine bright line around it | Less haze, less bloom |
| The arch over the top | Joined to the disk on both sides | Smaller steps near the disk |
| The bright side | Threads still visible | Lower the disk brightness |
| The water near you | Long flat strips of light | Lower waves, more of them |
| The horizon | Soft and warm under the hole | More haze, low down only |
| The colors | Gold and white on deep blue | Remove any purple or cyan |
| A phone | The whole disk fits | Widen the view |

Take one still at 1600 x 800 and one at 430 x 860. Then watch it move for ten seconds.

## Make it theirs
This is where it becomes the user's own picture. Offer one, do not add them unasked:
- something small in front for scale: a boat, a lighthouse, a person
- their own name or logo standing in the water
- a slow camera move: start low over the water and rise
- a different place: ice, desert, clouds, a city roof

## Be honest about
- The bending, color and beaming follow real physics, simplified: the hole does not spin, and the heat and speed are toned down so it looks good.
- It runs live on a recent laptop. Older phones may be slow: lower the size of the picture first, then the number of steps.
- Inspired by real physics and by no single film. Do not copy a film's shot.
