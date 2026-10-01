# Getting Started

Five minutes from download to a first lighting set.

## 1. Install

Download `Lumina-2.0.0.zip` from the
[releases page](https://github.com/Vyeche/Lumina/releases) and unzip it into
your Krita plugin folder:

```bash
DEPLOY="$HOME/.var/app/org.kde.krita/data/krita/pykrita"
unzip Lumina-2.0.0.zip -d "$DEPLOY"
```

You should end up with:

```
pykrita/
├── Lumina/            <- the plugin package
└── Lumina.desktop     <- the service registration
```

The `.desktop` file must be at the top level. If it ends up inside `Lumina/`,
Krita will not register the plugin and nothing will appear in the manager.

> Coming from the old **LightingSphere**? Remove it once, or Krita will list
> the plugin twice. Your saved settings carry over by themselves.
> ```bash
> rm -rf "$DEPLOY/LightingSphere" "$DEPLOY/LightingSphere.desktop"
> ```

## 2. Enable it

**Settings → Configure Krita → Python Plugin Manager**, tick **Lumina**, then
restart Krita. It caches the plugin list at startup, so a window close is not
enough:

```bash
flatpak run --kill org.kde.krita    # only if running
flatpak run org.kde.krita
```

## 3. Open the panel

**Settings → Dockers → Lumina**. On some builds it is under
**View → Dock Widgets**.

The panel is one narrow column, meant for the right edge:

| Row | What it is |
|---|---|
| Two swatches | The current **shadow** and **light** |
| The orb | The shaded preview — drag across it to sample |
| Round glyphs | **Shadow**, **Light**, **Base** target selectors |
| Hue / Saturation / Light | Edits whichever target is active |
| Contrast | Light falloff across the sphere |
| Advanced | Remaining lighting sliders and settings |
| Presets | Six one-click looks |

## 4. Make your first lighting set

1. Click the **Base** target — the middle glyph, or the large swatch.
2. Move **Hue** until you like the colour. The orb follows live.
3. Nudge **Saturation** and **Light** until the sphere reads as a lit object
   rather than a coloured ball.
4. Click the **shadow** glyph and check it is darker and usually cooler. If it
   is not, set it — a neutral grey shadow is the single most common thing that
   makes lighting look wrong.
5. Click the **light** glyph and check the highlight carries the key's tint.

You now have a three-colour lighting set.

## 5. Use it

**Drag across the orb.** Krita's foreground (brush) colour updates live, so you
can paint with the value you just read. The sampler ring on the pointer shows
the value before you commit to it.

The **gear** gives you light direction, render quality, the sampler toggle, and
an explicit save. Settings are saved as you work and restored next launch.

## Where next

- [Lighting Recipes](Lighting-Recipes) — setups for overcast, golden hour,
  night interiors, and building a palette off a reference image
- [Troubleshooting](Troubleshooting) — the things that go wrong
- [The full manual](https://github.com/Vyeche/Lumina/blob/main/src/Lumina/MANUAL.md),
  also in Krita under **Help → Plugin Help**
