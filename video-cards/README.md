# Video - Kazoomix

Turn a short brief into a finished video: a sequence of animated title cards, each with a headline, a supporting line and an accent, set to motion with shapes, a progress bar and transitions. Vertical, wide or square, saved in your Kazoomix library and returned as `file_url`.

## What it does

- **create_video** takes a title, an aspect ratio (9:16, 16:9 or 1:1), a colour palette and 1 to 8 cards (headline, supporting line, optional accent). It renders a completed short clip from those cards with code, without calling an AI media-generation model.
- **estimate_video_cost** shows the price in credits before you create.
- **get_video** returns the finished clip's file link.
- **get_account** shows your email, plan and credit balance.

The output is the completed clip, not a storyboard or a prompt for a later generation.

## Install

```
/plugin install video-cards --marketplace kazoomix/claude-plugins
```

## Connect

The plugin connects to `https://kazoomix.com/api/claude/video-cards/mcp`. Sign in to Kazoomix, or create an account, the first time Claude uses it.

## Data

The brief and the rendered file are stored in your Kazoomix account. No third-party media model is called by this endpoint.

- Privacy: https://kazoomix.com/legal/privacy
- Terms: https://kazoomix.com/legal/terms
- Support: https://kazoomix.com/support
