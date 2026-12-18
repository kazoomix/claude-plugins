# Song Generator - Kazoomix

Compose a short melodic hook loop with code: a seeded sequence of notes on the chosen scale and tempo over a bass root, saved in your Kazoomix library.

## What it does

`create_hook` takes a scale (minor, major, pentatonic), a tempo, a length in bars, a key and a seed word. It returns the hook loop. `estimate_hook_cost` shows the price first, `get_hook` returns the file, `get_account` shows the plan and balance.

The output is the completed file, not a draft or a prompt for a later generation. No third-party media model is called by this endpoint.

## Install

```
/plugin install song-generator --marketplace kazoomix/claude-plugins
```

## Connect

The plugin connects to `https://kazoomix.com/api/claude/song-generator/mcp`. Sign in to Kazoomix, or create an account, the first time Claude uses it.

## Data

The brief and the rendered file are stored in your Kazoomix account. No third-party media model is called by this endpoint.

- Privacy: https://kazoomix.com/legal/privacy
- Terms: https://kazoomix.com/legal/terms
- Support: https://kazoomix.com/support
