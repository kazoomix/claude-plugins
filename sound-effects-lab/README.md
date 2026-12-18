# Sound Effects - Kazoomix

Synthesise a sound effect with code: filtered noise, pitch sweeps and envelopes from a fixed catalogue — whoosh, pop, click, riser, impact, rainfall, rumble, chime — returned as an audio file, saved in your Kazoomix library.

## What it does

`create_sound` takes an effect type (whoosh, pop, click, riser, impact, rainfall, rumble, chime) and a length in seconds. It returns the audio file. `estimate_sound_cost` shows the price first, `get_sound` returns the file, `get_account` shows the plan and balance.

The output is the completed file, not a draft or a prompt for a later generation. No third-party media model is called by this endpoint.

## Install

```
/plugin install sound-effects-lab --marketplace kazoomix/claude-plugins
```

## Connect

The plugin connects to `https://kazoomix.com/api/claude/sound-effects-lab/mcp`. Sign in to Kazoomix, or create an account, the first time Claude uses it.

## Data

The brief and the rendered file are stored in your Kazoomix account. No third-party media model is called by this endpoint.

- Privacy: https://kazoomix.com/legal/privacy
- Terms: https://kazoomix.com/legal/terms
- Support: https://kazoomix.com/support
