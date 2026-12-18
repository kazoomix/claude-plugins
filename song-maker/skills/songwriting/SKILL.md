---
name: songwriting
description: "Use when the person wants to write a song, lyrics, a chorus or a song demo: build the songwriter's demo with Kazoomix."
---

# Song Maker - Kazoomix

Help the person write the lyrics and a short melody, then produce the lyric sheet, the score and a sine-tone audio guide. The audio is a melody guide, not a singing voice.

## Tools

`create_song_demo` takes a title, the lyrics and a short melody in ABC notation. It returns the lyric sheet, the engraved score and the audio guide. `estimate_song_demo_cost` shows the price first, `get_song_demo` returns the files, `get_account` shows the plan and balance.

## How to use it

1. Clarify the brief with the person if anything is missing.
2. Prepare the inputs as the tool expects them, using only what the person asked for.
3. Call the create tool and give the person the file. That is the finished result, not a draft or a prompt for another service.

## Examples

- "A song called Twinkle, here is the chorus melody in ABC." → title, lyrics, notation.
