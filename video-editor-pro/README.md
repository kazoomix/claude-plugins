# Video Editor - Kazoomix

Edit a video from your library: trim the start and end, reframe to vertical, square or wide, change the speed, mute it, or turn it into a GIF, saved in your Kazoomix library with a link to open it in the editor.

## What it does

`create_edited_video` takes the video's asset_id and editing operations (trim, reframe, speed, GIF). It returns the edited file and a link to open it in the editor. `estimate_edited_video_cost` shows the price first, `get_edited_video` returns the finished file, `get_account` shows the plan and balance.

The output is the completed file, not a draft or a prompt for a later generation. No third-party media model is called by this endpoint.

## Install

```
/plugin install video-editor-pro --marketplace kazoomix/claude-plugins
```

## Connect

The plugin connects to `https://kazoomix.com/api/claude/video-editor-pro/mcp`. Sign in to Kazoomix, or create an account, the first time Claude uses it.

## Data

The brief and the rendered file are stored in your Kazoomix account. No third-party media model is called by this endpoint.

- Privacy: https://kazoomix.com/legal/privacy
- Terms: https://kazoomix.com/legal/terms
- Support: https://kazoomix.com/support
