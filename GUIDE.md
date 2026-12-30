# The ten words, one by one

<p align="center"><img src="media/ten-words.webp" width="100%" alt="The black hole growing from a plain ball with a ring to a film shot, one word at a time"></p>

Copy a prompt, paste it to Claude, look at the picture, then go to the next one. In every picture below, the left half is **before** the word and the right half is **after** it.

**Start here.** Paste this once, before word 1:

```text
Make one HTML file with a full-screen WebGL2 shader, no libraries. Show a
black circle with a flat orange ring around it, in a dark sky above a dark
sea. We will turn it into a film shot in ten steps. Do one step at a time, and
look at a screenshot yourself before you say a step is done.
```

[Install the skill](README.md#install-the-skill) and Claude also gets the exact numbers for each step.

## 1. Accretion Disk

<img src="media/steps/01.jpg" width="100%" alt="Left: before. Right: after Accretion Disk. The flat ring becomes glowing gas">

**What it does.** A black hole gives off no light. What you see is hot gas falling in, spread into a wide, flat, glowing disk.

**Paste this to Claude**

```text
Replace the ring with an accretion disk: a flat sheet of glowing gas from 3 to
11 times the radius of the hole. Brightest at the inner edge, fading softly to
nothing at the outer edge. Tilt it so I see it almost from the side.
```

✅ **Good:** A wide, soft disk with a crisp inner edge. It fades out on the outside with no visible border.

⚠️ **Common mistake:** A thin ring like Saturn, or a disk seen from above. Almost side-on is what makes the next word work.

## 2. Gravitational Lensing

<img src="media/steps/02.jpg" width="100%" alt="Left: before. Right: after Gravitational Lensing. Gravity bends the light over the top">

**What it does.** Gravity bends light. The far side of the disk is hidden behind the hole, but its light curves over the top and under the bottom, so you see it anyway.

**Paste this to Claude**

```text
Add real gravitational lensing. March every ray in small steps and bend it
toward the hole at each step, so the back of the disk appears as an arch over
the hole and a thin ring shows around the shadow. Do not fake it with a second
ring.
```

✅ **Good:** An arch over the top, a thinner arc underneath, and a fine bright line hugging a perfectly black circle.

⚠️ **Common mistake:** Drawing the arch as a separate ring. It looks right in one still and breaks the moment the camera moves.

## 3. Ray-Traced Reflections

<img src="media/steps/03.jpg" width="100%" alt="Left: before. Right: after Ray-Traced Reflections. The sea becomes a mirror">

**What it does.** Rays that hit the water bounce and look at the same sky again, so the black hole appears a second time, upside down.

**Paste this to Claude**

```text
Put a calm black sea under it. For every pixel on the water, bounce the ray
off the surface and trace the same black hole again, so the reflection is real
and not a flipped copy of the picture.
```

✅ **Good:** A clean upside-down black hole in the water that lines up exactly at the horizon.

⚠️ **Common mistake:** Flipping the finished image. It cannot react to waves, so step 7 has nothing to work with.

## 4. Fractal Turbulence

<img src="media/steps/04.jpg" width="100%" alt="Left: before. Right: after Fractal Turbulence. Smooth glow becomes swirling gas">

**What it does.** Noise layered on noise, from big clouds down to fine threads, stretched along the orbit. The inside spins faster than the outside.

**Paste this to Claude**

```text
Break the smooth disk into swirling gas with fractal noise. Stretch the noise
along the orbit so it forms long thin threads, and spin the inner gas faster
than the outer gas.
```

✅ **Good:** Fine threads that follow the curve of the disk, with real dark gaps between them.

⚠️ **Common mistake:** Round, cloudy noise that looks like smoke. If you see blobs, stretch it more along the orbit.

## 5. Blackbody Color

<img src="media/steps/05.jpg" width="100%" alt="Left: before. Right: after Blackbody Color. White hot inside, deep red outside">

**What it does.** Hot things glow in a fixed order: deep red, orange, yellow, white. The gas near the hole is hottest, so it is nearly white.

**Paste this to Claude**

```text
Color the gas by its temperature using real blackbody color. White hot at the
inner edge, gold in the middle, deep red at the outer edge.
```

✅ **Good:** White to gold to dark red, with no hard borders between the colors.

⚠️ **Common mistake:** Picking three nice oranges by hand, or adding purple and cyan. The physics already gives you a film palette.

## 6. Doppler Beaming

<img src="media/steps/06.jpg" width="100%" alt="Left: before. Right: after Doppler Beaming. The side flying at you burns brighter">

**What it does.** The gas moves at a large part of the speed of light. The side coming at you looks brighter and hotter, the side leaving looks dimmer and redder.

**Paste this to Claude**

```text
Add Doppler beaming. The gas orbits at about half the speed of light, so the
side moving toward the camera is much brighter and whiter, and the other side
is dimmer and redder.
```

✅ **Good:** One side clearly brighter, and you can still see threads inside the bright part.

⚠️ **Common mistake:** Turning it up until one half is a white patch. If the threads disappear, lower the brightness, not the effect.

## 7. Wave Simulation

<img src="media/steps/07.jpg" width="100%" alt="Left: before. Right: after Wave Simulation. The mirror becomes an ocean">

**What it does.** Many small waves of different sizes tilt the surface, so the reflection breaks into moving strips of light.

**Paste this to Claude**

```text
Turn the mirror into an ocean. Add about 20 waves of different lengths and
directions, with small ones moving slower than big ones, and let them bend the
reflection into long broken strips of gold.
```

✅ **Good:** A path of gold light toward you, broken into flat strips. The shape of the hole is still readable near the horizon.

⚠️ **Common mistake:** Waves that are too tall, which turn the water into marble or crumpled foil. Low and many beats high and few.

## 8. Procedural Galaxy

<img src="media/steps/08.jpg" width="100%" alt="Left: before. Right: after Procedural Galaxy. The empty sky fills with stars">

**What it does.** Stars and a band of blue gas made from maths, seen through the same bent light, so they stretch around the hole.

**Paste this to Claude**

```text
Fill the empty sky with a procedural galaxy: small stars of different
brightness and color, plus one soft band of deep blue gas with dark dust
lanes. Look it up with the bent ray, so gravity stretches it around the hole.
```

✅ **Good:** Quiet deep blue that makes the gold stand out, with a stretched blue streak right beside the shadow.

⚠️ **Common mistake:** Too many bright stars. The sky is the background; if you look at it first, turn it down.

## 9. Volumetric Haze

<img src="media/steps/09.jpg" width="100%" alt="Left: before. Right: after Volumetric Haze. Mist catches the light">

**What it does.** Thin mist over the water that the light has to travel through. It hides the hard line of the horizon and makes the distance feel huge.

**Paste this to Claude**

```text
Add thin volumetric haze low over the sea. March through it, make it patchy
with slow noise, and let the light of the disk color it: warm under the hole,
cold blue at the sides.
```

✅ **Good:** A soft warm glow where the hole meets the sea. The hole itself is still black.

⚠️ **Common mistake:** Too much. If the black circle turns brown or grey, cut the haze in half.

## 10. Bloom + Film Grade

<img src="media/steps/10.jpg" width="100%" alt="Left: before. Right: after Bloom + Film Grade. Now you're standing there">

**What it does.** Bright light spills softly into the lens, and the final colors are set the way a film lab would do it.

**Paste this to Claude**

```text
Finish it like film: soft bloom in three sizes, a filmic tone curve, cool
shadows and warm highlights, slightly darker corners and a little fine grain.
Keep it subtle.
```

✅ **Good:** It stops looking like a computer drawing. Threads in the bright side are still visible.

⚠️ **Common mistake:** Bloom as decoration. If everything glows, nothing looks bright.

---

## Now make it yours

Ask Claude for one of these. It is what turns a study into your own picture:

- a small boat, a lighthouse or a person in front, so the size hits you
- your name or logo standing in the water
- a slow camera move that starts low over the waves
- ice, desert or a city roof instead of the sea

Made something? Tag [@aiuniqreate](https://instagram.com/aiuniqreate). I would love to see it.

⭐ **[Star the repo](https://github.com/aiuniqreate/black-hole)** if this helped, and **[follow](https://github.com/aiuniqreate)** for the next world.

**[← Back to the front page](README.md)** &nbsp;·&nbsp; **[Start your project →](https://aiuniqreate.github.io/)**
