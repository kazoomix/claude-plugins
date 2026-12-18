---
name: melody-hooks
description: "Use when the person wants a melody, a hook, a riff or a loop to start a song: compose it with Kazoomix and give them the audio."
---

# Song Generator - Kazoomix

Compose the hook from a seeded note sequence on the chosen scale. The output is the finished loop, not a prompt for another service.

## Tools

`create_hook` takes a scale (minor, major, pentatonic), a tempo, a length in bars, a key and a seed word. It returns the hook loop. `estimate_hook_cost` shows the price first, `get_hook` returns the file, `get_account` shows the plan and balance.

## How to use it

1. Clarify the brief with the person if anything is missing.
2. Prepare the inputs as the tool expects them, using only what the person asked for.
3. Call the create tool and give the person the file. That is the finished result, not a draft or a prompt for another service.

## Examples

- "A minor hook, 105 bpm, 4 bars." → scale minor, bpm 105, bars 4.
