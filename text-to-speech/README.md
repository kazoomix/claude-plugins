# Text to Speech - Kazoomix

Read a script aloud with classic rule-based formant voices: vowels from formant resonators, consonants from shaped noise, flat pitch — a robotic, clearly synthetic reading, not a neural voice model. Saved in your Kazoomix library..

## What it does

`create_speech` takes the text to read and a speed. It returns the audio file. `estimate_speech_cost` shows the price first, `get_speech` returns the file, `get_account` shows the plan and balance.

The output is the completed file, not a draft or a prompt for a later generation. No third-party media model is called by this endpoint.

## Install

```
/plugin install text-to-speech --marketplace kazoomix/claude-plugins
```

## Connect

The plugin connects to `https://kazoomix.com/api/claude/text-to-speech/mcp`. Sign in to Kazoomix, or create an account, the first time Claude uses it.

## Data

The brief and the rendered file are stored in your Kazoomix account. No third-party media model is called by this endpoint.

- Privacy: https://kazoomix.com/legal/privacy
- Terms: https://kazoomix.com/legal/terms
- Support: https://kazoomix.com/support
