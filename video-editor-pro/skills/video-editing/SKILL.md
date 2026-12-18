---
name: video-editing
description: "Use when the person wants to edit, trim, cut, reframe, speed up or turn a video into a GIF: edit their video with Kazoomix and give them the file and the editor link."
---

# Video Editor - Kazoomix

Edit the person's video with plain tools. The result is the edited file, saved in their library, with a link to open it in the editor.

## Tools

`create_edited_video` takes the video's asset_id and editing operations (trim, reframe, speed, GIF). It returns the edited file and a link to open it in the editor. `estimate_edited_video_cost` shows the price first, `get_edited_video` returns the finished file, `get_account` shows the plan and balance.

## How to use it

1. Clarify the brief with the person if anything is missing.
2. Prepare the inputs as the tool expects them, using only what the person asked for.
3. Call the create tool and give the person the file. That is the finished result, not a draft or a prompt for another service.

## Examples

- "Trim my clip to the first 10 seconds and make it vertical." → start_sec 0, end_sec 10, aspect_ratio 9:16.
