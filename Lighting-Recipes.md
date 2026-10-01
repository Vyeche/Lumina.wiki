# Lighting Recipes

Practical setups, and how to think about the three targets. These are starting
points, not presets to obey — the point of Lumina is that you dial the values
your scene actually needs.

## How the three targets relate

You set **base** directly. **Light** and **shadow** are derived from it, so the
three stay a coherent set instead of drifting into three unrelated colours.
That is deliberate: it is very hard to make a bad palette by accident, and very
hard to make a good one on purpose by nudging three sliders independently.

If you want to break that relationship — say, force a cool shadow against a warm
base, which is a real and useful thing to do — switch to the shadow or light
target and change it. The link only sets the *starting* value when you switch.

## Reading a light setup

A key light plus an ambient bounce produces three things worth naming:

- **Base** — the colour of the object where light falls on it most directly
- **Light** — the highlight, carrying the light's own tint. A warm key makes it
  warmer and more saturated; a cool key makes it colder.
- **Shadow** — the colour where the key does not reach, lit only by ambient. It
  is a *colour*, not black, and getting that right is most of what separates
  believable lighting from a grey blob.

The single most common mistake in lighting is a neutral grey shadow. Almost
never right. Shadows take their colour from whatever is bouncing light onto
them — sky, ground, a wall — and in practice that means shadows are usually
cooler and *less* saturated than the base, or they pick up a warm bounce from
the ground.

## Recipes

### Overcast daylight

Soft, wrapped, low contrast. The shadow is barely darker than the base and is
cool, because it is lit by the sky.

- Ambient high (around 60–70), intensity near 100, contrast low (85–95)
- Shadow: base shifted slightly cool and only a little darker
- Preset: **Real**, or Nocturne with the ambient raised

### Golden hour

Low warm key, long soft shadows, a lot of orange bounce off the ground.

- Intensity high, specular low — the sun is big and soft-edged, not a point
- Shadow: warm, noticeably darker, and *less* saturated than the base
- A little glow helps sell the haze
- Preset: **Artistic** or **Neon**, with the glow pulled right down

### Night interior, lamp-lit

One hard warm source, everything else falls away fast.

- Ambient low (10–20), contrast high (130+), specular high with a tight knee
- Shadow: very dark and warm, not black — the lamp's own spill
- Preset: **Nocturne**, with the highlight warmed up

### Sci-fi / cyberpunk

Two coloured sources fighting. The useful trick is that Lumina can only hold
one key at a time, so pick the dominant one and push the *other* colour into
the shadow target.

- Base: the cool side
- Shadow: a saturated warm or magenta, clearly not derived from the base
- Neon preset, glow high, contrast high

### Flat / cel-shaded

You want the falloff to land in steps, not a gradient.

- Raise contrast hard, lower the specular knee so the highlight terminates
- Pick colours that already separate cleanly at two or three values
- The [Nocturne](https://github.com/Vyeche/Lumina/blob/main/images/Lumina_preset_nocturne.png),
  [Gloss](https://github.com/Vyeche/Lumina/blob/main/images/Lumina_preset_gloss.png) and
  [Neon](https://github.com/Vyeche/Lumina/blob/main/images/Lumina_preset_neon.png)
  orb shots show what each reads like

## Building a palette off a reference

This is what the eyedropper is for, and it is the workflow the plugin was built
around:

1. Find a reference image with lighting you like.
2. Sample a **mid-tone** from the lit area of an object in it. That becomes your
   base.
3. Sample a **highlight** from the same object. Compare it to the base — that
   difference is your key light's colour and intensity.
4. Sample a **shadow**. That difference is your ambient.

Three samples, and you have reconstructed that lighting setup as three colours
you can use anywhere. The demo artwork in the
[README](https://github.com/Vyeche/Lumina) does exactly this with a sunset
beach — sunset orange, sea teal, sand cream.

Note that the eyedropper **distributes** a sampled colour across all three
targets rather than only setting the base. That is usually what you want, and
it is why one click gets you a usable lighting set instead of a single colour.

## Presets are starting points

All six — Artistic, Real, Nocturne, Gloss, Matte, Neon — fully define the look,
so switching never leaves the previous one's glow behind. But they are designed
to be moved off. Take one as close to your scene as it goes, then adjust the
three targets and the two lighting sliders that are wrong for it.
