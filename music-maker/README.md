# Music Maker - Kazoomix

Compose an original backing track with code: a chord progression, bass and percussion in the chosen key, tempo and mood, synthesised with oscillators and mixed down, saved in your Kazoomix library.

## What it does

`create_track` takes a mood (upbeat, calm, dark, epic), a tempo, a length in bars and a key. It returns the backing track. `estimate_track_cost` shows the price first, `get_track` returns the file, `get_account` shows the plan and balance.

The output is the completed file, not a draft or a prompt for a later generation. No third-party media model is called by this endpoint.

## Install

```
/plugin install music-maker --marketplace kazoomix/claude-plugins
```

## Connect

The plugin connects to `https://kazoomix.com/api/claude/music-maker/mcp`. Sign in to Kazoomix, or create an account, the first time Claude uses it.

## Data

The brief and the rendered file are stored in your Kazoomix account. No third-party media model is called by this endpoint.

- Privacy: https://kazoomix.com/legal/privacy
- Terms: https://kazoomix.com/legal/terms
- Support: https://kazoomix.com/support
