# The ten words

For each word: what it does, what to build, what good looks like, and the common mistake. Lengths are in hole radii. Colours are linear light, before the grade.

## 1. Accretion Disk

A black hole gives off no light. What you see is hot gas falling in, spread into a wide, flat, glowing disk.

**Ask:** "Replace the ring with an accretion disk: a flat sheet of glowing gas from 3 to 11 times the radius of the hole. Brightest at the inner edge, fading softly to nothing at the outer edge. Tilt it so I see it almost from the side."

**Build it**

Hole radius = 1. Disk lies in the plane y = 0 of the hole's own space, from r = 3 to r = 11.
- Edge: `smoothstep(3.0, 3.35, r) * pow(1.0 - smoothstep(4.0, 11.0, r), 1.3)`.
- Heat: `heat = pow(3.0 / r, 0.75)`. Brightness: `edge * mix(0.35, 2.4, heat * heat)`, then squash it with `I / (1.0 + 0.5 * I)` so the centre never turns to flat white.
- Colour for now: orange `(1.0, 0.33, 0.06)`. Return an alpha too, about `edge * 0.75`, so the disk hides what is behind it.
- View: the camera is 20 radii away and 0.18 rad above the disk plane. Roll the whole hole by 0.30 rad so the right side of the disk lifts away from the water and the left side dips toward it. A tilted disk has energy, a level one looks like a logo.

**Good:** A wide, soft disk with a crisp inner edge. It fades out on the outside with no visible border.

**Common mistake:** A thin ring like Saturn, or a disk seen from above. Almost side-on is what makes the next word work.

## 2. Gravitational Lensing

Gravity bends light. The far side of the disk is hidden behind the hole, but its light curves over the top and under the bottom, so you see it anyway.

**Ask:** "Add real gravitational lensing. March every ray in small steps and bend it toward the hole at each step, so the back of the disk appears as an arch over the hole and a thin ring shows around the shadow. Do not fake it with a second ring."

**Build it**

This is the one step to copy exactly, because guesses here look wrong.

```glsl
// p = position, d = direction, hole radius = 1. h2 stays the same for the whole ray.
float h2 = dot(cross(p, d), cross(p, d));
// every step:
float r = length(p);
d -= 1.5 * h2 * p / pow(r, 5.0) * st;
p += d * st;
```

- Step size: `st = clamp((r - 0.9) * 0.18, 0.03, 1.6)`, and never more than `max(0.05, abs(p.y) * 0.6 + 0.04)` so the ray cannot jump over the thin disk. 180 steps are enough. Multiply the first step by a random number from 0 to 1 to hide banding.
- When `p.y` changes sign, find the crossing point, add the disk there, and keep going: one ray can cross the disk two or three times. That is where the arch and the thin ring come from.
- `r < 1` means the light is swallowed: add nothing. Stop when the ray is 6 units past the camera distance and moving away.
- Do not normalise `d` inside the loop.

**Good:** An arch over the top, a thinner arc underneath, and a fine bright line hugging a perfectly black circle.

**Common mistake:** Drawing the arch as a separate ring. It looks right in one still and breaks the moment the camera moves.

## 3. Ray-Traced Reflections

Rays that hit the water bounce and look at the same sky again, so the black hole appears a second time, upside down.

**Ask:** "Put a calm black sea under it. For every pixel on the water, bounce the ray off the surface and trace the same black hole again, so the reflection is real and not a flipped copy of the picture."

**Build it**

- Put the bending code in one function, `sky(direction)`. Pixels above the horizon call it with the camera ray. Pixels below call it with `reflect(ray, normal)`. One trace per pixel either way, so the reflection is free.
- Camera 0.6 units above the water. The horizon sits about two thirds of the way down. The hole's centre is 0.25 rad above the horizon, low enough that its glow touches the water.
- Reflection strength: `mix(fresnel, 1.0, 0.5)` with `fresnel = 0.02 + 0.98 * pow(1.0 - cosAngle, 5.0)`. Real water would be darker; a film would light it.
- Add a tiny deep blue `(0.001, 0.005, 0.012)`. Clamp the reflected light to 3 so no pixel sparkles. From word 8 on, leave the stars out of the reflection (keep the blue gas), or each one draws a dotted line down the water.
- Keep `r.y` positive after the bounce.

**Good:** A clean upside-down black hole in the water that lines up exactly at the horizon.

**Common mistake:** Flipping the finished image. It cannot react to waves, so step 7 has nothing to work with.

## 4. Fractal Turbulence

Noise layered on noise, from big clouds down to fine threads, stretched along the orbit. The inside spins faster than the outside.

**Ask:** "Break the smooth disk into swirling gas with fractal noise. Stretch the noise along the orbit so it forms long thin threads, and spin the inner gas faster than the outer gas."

**Build it**

- Sample 5-octave noise at `(cos(w) * 1.6, sin(w) * 1.6, r * 1.6)` for the clouds and `(cos(w) * 1.1, sin(w) * 1.1, r * 9.0)` for the threads, half of each. The high number on `r` is what makes threads.
- Twist and spin: `w = angle - time * 3.2 / pow(r, 1.5) + 2.6 * log(r)`.
- Contrast: `smoothstep(0.30, 0.72, noise)`, then `pow(x, 1.6)`, then `mix(0.03, 1.3, x)`. The gaps must go nearly black.
- For a live page the spin winds the threads tighter forever. Use two copies whose time restarts every 16 seconds, half a cycle apart, and fade between them so each one is invisible when it restarts.

**Good:** Fine threads that follow the curve of the disk, with real dark gaps between them.

**Common mistake:** Round, cloudy noise that looks like smoke. If you see blobs, stretch it more along the orbit.

## 5. Blackbody Color

Hot things glow in a fixed order: deep red, orange, yellow, white. The gas near the hole is hottest, so it is nearly white.

**Ask:** "Color the gas by its temperature using real blackbody color. White hot at the inner edge, gold in the middle, deep red at the outer edge."

**Build it**

```glsl
vec3 blackbody(float kelvin) {              // Planck's law at red, green and blue
  vec3 l = vec3(0.610, 0.550, 0.465);       // wavelengths in micrometres
  vec3 c = pow(l, vec3(-5.0)) / (exp(14388.0 / (l * kelvin)) - 1.0);
  return c / max(c.r, max(c.g, c.b));
}
```

Use `3400.0 * heat` and never go under 900. A real disk is far hotter and would look plain blue-white; 3400 is the film choice.

**Good:** White to gold to dark red, with no hard borders between the colors.

**Common mistake:** Picking three nice oranges by hand, or adding purple and cyan. The physics already gives you a film palette.

## 6. Doppler Beaming

The gas moves at a large part of the speed of light. The side coming at you looks brighter and hotter, the side leaving looks dimmer and redder.

**Ask:** "Add Doppler beaming. The gas orbits at about half the speed of light, so the side moving toward the camera is much brighter and whiter, and the other side is dimmer and redder."

**Build it**

```glsl
float speed = 0.6 * sqrt(3.0 / r);                    // part of the speed of light
vec3  move  = normalize(vec3(-p.z, 0.0, p.x));        // direction of the orbit
float D = sqrt(1.0 - speed * speed) / (1.0 + speed * dot(move, d));   // d = normalised ray, camera outward
```

Multiply brightness by `D * D * D` **before** the squash from word 1, and temperature by `sqrt(D)`.

**Good:** One side clearly brighter, and you can still see threads inside the bright part.

**Common mistake:** Turning it up until one half is a white patch. If the threads disappear, lower the brightness, not the effect.

## 7. Wave Simulation

Many small waves of different sizes tilt the surface, so the reflection breaks into moving strips of light.

**Ask:** "Turn the mirror into an ocean. Add about 20 waves of different lengths and directions, with small ones moving slower than big ones, and let them bend the reflection into long broken strips of gold."

**Build it**

- Only tilt the normal, do not move the surface. Add up the slope of 20 waves.
- Wave number starts at 0.7 and grows by 1.36 each time. Each wave adds a slope of about 0.013 (half of that for the first five). Speed: `0.5 * sqrt(9.8 * k)`.
- Direction: `-1.5 + 1.2 * sin(i * 2.4)` rad, so most waves roll toward the camera and none line up.
- Shift each wave's phase with slow noise, about 3 rad, or you will see a repeating pattern.
- Against the marble look: add a small random tilt per pixel and per frame, about 0.012 across and 0.022 toward the camera. Averaged over frames it becomes thousands of tiny ripples.

**Good:** A path of gold light toward you, broken into flat strips. The shape of the hole is still readable near the horizon.

**Common mistake:** Waves that are too tall, which turn the water into marble or crumpled foil. Low and many beats high and few.

## 8. Procedural Galaxy

Stars and a band of blue gas made from maths, seen through the same bent light, so they stretch around the hole.

**Ask:** "Fill the empty sky with a procedural galaxy: small stars of different brightness and color, plus one soft band of deep blue gas with dark dust lanes. Look it up with the bent ray, so gravity stretches it around the hole."

**Build it**

- Use the ray direction **after** it was bent. That one choice puts the galaxy inside the arch.
- Stars: three layers of cells at scales 90, 170 and 250. About 2.5% of cells hold a star, brightness `0.15 + 5 * pow(random, 8)`, so a few are bright and most are faint. Tint from warm white to pale blue.
- Band: `exp(-12 * b * b)`, where `b` is the distance from a tilted plane, bent a little by noise. Gas: `(0.035, 0.085, 0.20) * smoothstep(0.3, 0.75, fbm(dir * 4))`. Dust lanes: `smoothstep(0.45, 0.65, fbm(dir * 8))` removes up to 85% of the light where `exp(-45 * b * b)` is high.
- Empty sky is `(0.002, 0.006, 0.016)`, never pure black. Only the hole is black.

**Good:** Quiet deep blue that makes the gold stand out, with a stretched blue streak right beside the shadow.

**Common mistake:** Too many bright stars. The sky is the background; if you look at it first, turn it down.

## 9. Volumetric Haze

Thin mist over the water that the light has to travel through. It hides the hard line of the horizon and makes the distance feel huge.

**Ask:** "Add thin volumetric haze low over the sea. March through it, make it patchy with slow noise, and let the light of the disk color it: warm under the hole, cold blue at the sides."

**Build it**

- 12 steps from 5 to 300 units, spaced so each is a fixed multiple of the last, with a random offset per pixel.
- Density: `0.006 * noise * exp(-height / 5.0)`, where noise is `0.15 + smoothstep(0.35, 0.7, fbm)`. Stretch the noise sideways.
- Light: mix cold `(0.006, 0.016, 0.036)` and warm `(0.42, 0.23, 0.10)` by `exp(-2.5 * abs(x / z))`.
- The horizon should be the brightest part of the haze. Check the black circle afterwards.

**Good:** A soft warm glow where the hole meets the sea. The hole itself is still black.

**Common mistake:** Too much. If the black circle turns brown or grey, cut the haze in half.

## 10. Bloom + Film Grade

Bright light spills softly into the lens, and the final colors are set the way a film lab would do it.

**Ask:** "Finish it like film: soft bloom in three sizes, a filmic tone curve, cool shadows and warm highlights, slightly darker corners and a little fine grain. Keep it subtle."

**Build it**

- Draw words 1 to 9 into a half-float texture first (needs `EXT_color_buffer_float`). Grade in a second pass.
- Bloom: make mipmaps of that texture, blur levels 2, 4 and 6 with a small 5x5 kernel, average them, mix 16% into the picture. Shift the levels by `log2(height / 1080)` so it looks the same at every size.
- Order: bloom, corners `1 - 0.7 * dist^2`, exposure 1.15, filmic curve, gamma 1/2.2, 35% of a soft S-curve, tint, grain 0.02.
- Tint: shadows `(0.88, 0.97, 1.12)`, highlights `(1.04, 1.0, 0.94)`.

**Good:** It stops looking like a computer drawing. Threads in the bright side are still visible.

**Common mistake:** Bloom as decoration. If everything glows, nothing looks bright.
