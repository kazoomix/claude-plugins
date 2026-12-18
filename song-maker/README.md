# Song Maker - Kazoomix

Write a songwriter's demo: the lyric and chord sheet, an engraved score of the melody and a sine-tone audio guide to check it by ear, saved in your Kazoomix library. No song-generation model..

## What it does

`create_song_demo` takes a title, the lyrics and a short melody in ABC notation. It returns the lyric sheet, the engraved score and the audio guide. `estimate_song_demo_cost` shows the price first, `get_song_demo` returns the files, `get_account` shows the plan and balance.

The output is the completed file, not a draft or a prompt for a later generation. No third-party media model is called by this endpoint.

## Install

```
/plugin install song-maker --marketplace kazoomix/claude-plugins
```

## Connect

The plugin connects to `https://kazoomix.com/api/claude/song-maker/mcp`. Sign in to Kazoomix, or create an account, the first time Claude uses it.

## Data

The brief and the rendered file are stored in your Kazoomix account. No third-party media model is called by this endpoint.

- Privacy: https://kazoomix.com/legal/privacy
- Terms: https://kazoomix.com/legal/terms
- Support: https://kazoomix.com/support
