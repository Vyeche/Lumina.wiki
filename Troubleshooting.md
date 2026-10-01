# Troubleshooting

## The plugin does not appear in the plugin manager

Krita caches its plugin list at startup. Closing the window is not enough — you
need a full restart.

```bash
flatpak run --kill org.kde.krita    # only if it is running
flatpak run org.kde.krita
```

Also check the file layout. `Lumina.desktop` must be a **sibling** of the
`Lumina/` directory, not inside it:

```
pykrita/
├── Lumina/            <- package
└── Lumina.desktop     <- service registration, top level
```

## It appears twice

You have both the old `LightingSphere` and the new `Lumina` installed. Remove
the old one:

```bash
DEPLOY="$HOME/.var/app/org.kde.krita/data/krita/pykrita"
rm -rf "$DEPLOY/LightingSphere" "$DEPLOY/LightingSphere.desktop"
```

Your saved settings carry over automatically — the plugin reads the old file
and copies it into the new one the first time it runs.

## Edits do not show up after redeploying

Stale bytecode. Clear **both** the source and deployed caches:

```bash
rm -rf src/Lumina/__pycache__
rm -rf ~/.var/app/org.kde.krita/data/krita/pykrita/Lumina/__pycache__
```

Then restart Krita. Use `rsync --delete` when deploying, or files you removed
will linger in the deploy directory.

## Clicking the sphere does not change the sphere

This is intended. Dragging across the orb reads a value and sends it to your
brush; it does not set the sphere's colours. To change the sphere, use the
Hue / Saturation / Light sliders, click a target dot, or use the eyedropper.

See [the one rule](Home#the-one-rule-worth-knowing).

## My colours did not stick

Settings save on every change, not just when you press Save, so a crash should
not lose work. If the panel opens with defaults:

- Check the settings file exists and is writable. It is an INI file under your
  config directory — `~/.var/app/org.kde.krita/config/Lumina/Lumina.ini` in the
  flatpak. It is plain text, so you can read and edit it with Krita closed.
- Note the filename changed with the plugin rename. If you are migrating from
  LightingSphere, the first launch copies the old file across automatically.

## The colours do not match what I sampled

The eyedropper reads a pixel, but what reaches your brush is pushed through
Krita's colour management, so a value in a document with a non-sRGB profile
will not round-trip exactly. This is expected and is not a bug.

If you want an exact value, take it from the swatch — the two swatches at the
top of the panel show the current shadow and light as hex.

## It is slow while dragging a slider

Expected, and it is handled. Dragging a slider re-renders the whole orb in pure
Python, which costs real time at high quality settings. The plugin drops to a
lower internal resolution while the slider is held and re-renders at full
quality when you let go.

If it is still rough, drop **Quality** in the gear panel. 128 is smooth;
288 is the default; anything above that will feel heavy.

## The log

The plugin writes `lumina_log.txt` into its own directory. It is the fastest
way to see what actually happened, and it is where the real crash tracebacks
land when Krita swallows them.

```bash
tail -f ~/.var/app/org.kde.krita/data/krita/pykrita/Lumina/lumina_log.txt
```

## Still stuck

Open an issue at https://github.com/Vyeche/Lumina/issues with:

- your Krita version (**Help → About Krita**)
- your OS and, if relevant, whether you are on the flatpak or a native install
- what you expected and what happened instead
- the relevant lines from `lumina_log.txt` if there are any

A screenshot of the panel is worth more than a description of it.
