# Lumina

**A lighting study tool for Krita.** Shade a sphere from three colours you
control — shadow, base and light — read how a key light, an ambient bounce and
an object's local colour interact, then sample the result into your brush.

The useful question it answers is never *"what is the local colour"* but *"what
does this surface look like under this light"*. That is why it is worth having
whether you paint flat, cel-shade, or render in 3D.

## Start here

| Page | What it covers |
|---|---|
| [**Getting Started**](Getting-Started) | Install, enable, and a first lighting set in five minutes |
| [**Lighting Recipes**](Lighting-Recipes) | Practical setups — overcast, golden hour, night interiors, and how to build a palette off a reference |
| [**Troubleshooting**](Troubleshooting) | The things that go wrong, and what they actually mean |

For the full reference, the source, and the manual Krita shows under
**Help → Plugin Help**, see the
[repository on GitHub](https://github.com/Vyeche/Lumina).

## Install

Download `Lumina-2.0.0.zip` from the
[releases page](https://github.com/Vyeche/Lumina/releases) and unzip it into:

```
~/.var/app/org.kde.krita/data/krita/pykrita/
```

You should end up with `Lumina/` and `Lumina.desktop` side by side. The
`.desktop` file **must** be at the top level, not inside `Lumina/`, or Krita
will not register the plugin.

Restart Krita afterwards — closing the window is not enough, it caches the
plugin list at startup. Then enable it under
**Settings → Configure Krita → Python Plugin Manager**, and open the docker
from **Settings → Dockers → Lumina**.

## The one rule worth knowing

> The sphere's colours change **only** from the Hue / Saturation / Light
> sliders, the three target dots, or the eyedropper. Clicking the sphere does
> not change the sphere — it only chooses a colour to draw with.

This trips up almost everyone at first. Dragging across the orb is how you
*read* a value, not how you set one.

## Contributing

Bug reports, fixes, presets, translations — and especially accounts from people
who paint, saying what was awkward. That last kind has changed this plugin
more than any code change.

See [Contributing](https://github.com/Vyeche/Lumina#contributing) in the
repository.

## Support

Lumina is free and MIT licensed, and it will stay that way. If it earns its
keep, you can [sponsor it on GitHub](https://github.com/sponsors/Vyeche) — it
is genuinely optional and the plugin gates nothing behind it.
