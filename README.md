# Virgo Hermes Skin

Virgo — a vim-ember palette for Hermes: near-black background, warm gray
text, burnt orange accents.

## Files

- `virgo.yaml` — user skin definition. The filename must match the `name:`
  field (`virgo`).

## Install

1. Copy `virgo.yaml` into your Hermes skins directory:
   - Windows: `%LOCALAPPDATA%\hermes\skins\virgo.yaml`
2. Activate it: `hermes skin use virgo`
3. Verify: `hermes skin list` should show `* virgo  user ...`

User skins live in the active Hermes home (`%LOCALAPPDATA%\hermes` by default)
and do not shadow built-in skins.
