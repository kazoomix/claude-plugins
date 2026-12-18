---
name: music-composition
description: "Use when the person wants background music, a backing track, a soundtrack or an instrumental: compose it with Kazoomix and give them the audio."
---

# Music Maker - Kazoomix

Compose the backing track from a fixed progression with oscillators. The output is the finished audio file, not a prompt for another service.

## Tools

`create_track` takes a mood (upbeat, calm, dark, epic), a tempo, a length in bars and a key. It returns the backing track. `estimate_track_cost` shows the price first, `get_track` returns the file, `get_account` shows the plan and balance.

## How to use it

1. Clarify the brief with the person if anything is missing.
2. Prepare the inputs as the tool expects them, using only what the person asked for.
3. Call the create tool and give the person the file. That is the finished result, not a draft or a prompt for another service.

## Examples

- "An upbeat backing track, 100 bpm, 8 bars." → mood upbeat, bpm 100, bars 8.
