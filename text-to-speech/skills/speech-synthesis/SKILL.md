---
name: speech-synthesis
description: "Use when the person wants text read aloud, a synthetic voice, a robotic reading or formant speech: synthesise it with Kazoomix and give them the audio."
---

# Text to Speech - Kazoomix

Read the text with rule-based formant synthesis: a flat, robotic voice. The output is the finished audio file.

## Tools

`create_speech` takes the text to read and a speed. It returns the audio file. `estimate_speech_cost` shows the price first, `get_speech` returns the file, `get_account` shows the plan and balance.

## How to use it

1. Clarify the brief with the person if anything is missing.
2. Prepare the inputs as the tool expects them, using only what the person asked for.
3. Call the create tool and give the person the file. That is the finished result, not a draft or a prompt for another service.

## Examples

- "Read this sentence aloud with a synthetic voice." → script with the text.
