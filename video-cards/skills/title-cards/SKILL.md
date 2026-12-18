---
name: title-cards
description: "Use when the person wants a video, a video clip, an animated text video, a title-card video or a short social video made from a brief: create a finished MP4 with Kazoomix and give them its file link."
---

# Video - Kazoomix

Turn the person's brief into a finished clip of animated title cards. Each card has a headline, a supporting line and an optional accent colour. The tool renders the completed MP4 with animated cards, accent shapes, a progress bar and transitions, with code. It does not ask you to prepare a later generation job.

## Tools

- `create_video` takes `title`, `aspect_ratio` (`9:16`, `16:9`, `1:1`), `palette` (`midnight`, `sunset`, `mint`, `mono`, `paper`) and `scenes` (a JSON array of 1 to 8 objects with `headline`, `body` and optional `accent` as a hex color). It returns `file_url` for the completed clip and saves it in the person's library.
- `estimate_video_cost` shows the price in credits before creating.
- `get_video` returns the finished clip by its job id.
- `get_account` shows the person's email, plan and credit balance when they ask.

## How to use it

1. Ask for the message and where the clip will be used if they are not clear. Choose vertical for reels and stories, landscape for presentations, square for feed posts.
2. Break the message into 1 to 8 short cards. Each card needs a clear headline and a short supporting line, using only the facts the person gave; use an accent only if it fits the brand or subject.
3. Call `create_video` and give the person the `file_url`. That is the finished clip, not a draft or a prompt for another service.

## Examples

- "Make a vertical title-card video for my bakery's new croissant." → three cards: the product, why it is special, where to get it, `aspect_ratio: "9:16"`, `palette: "sunset"`.
- "Turn these three product benefits into a clip." → one card per benefit, with the final card for the call to action.
- "Create a square animated text video for our event." → `aspect_ratio: "1:1"`, short cards with the event, date and booking details.
