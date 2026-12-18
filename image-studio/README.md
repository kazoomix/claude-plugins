# Image - Kazoomix

Compose a designed graphic with code: a poster, a quote card or a patterned background, geometric shapes in a colour theme with the headline in clean type, exported as a PNG, saved in your Kazoomix library.

## What it does

`create_image` takes a kind (poster, quote, pattern), a headline and an optional subline, an aspect ratio and a colour theme. It returns the finished PNG. `estimate_image_cost` shows the price first, `get_image` returns the file, `get_account` shows the plan and balance.

The output is the completed file, not a draft or a prompt for a later generation. No third-party media model is called by this endpoint.

## Install

```
/plugin install image-studio --marketplace kazoomix/claude-plugins
```

## Connect

The plugin connects to `https://kazoomix.com/api/claude/image-studio/mcp`. Sign in to Kazoomix, or create an account, the first time Claude uses it.

## Data

The brief and the rendered file are stored in your Kazoomix account. No third-party media model is called by this endpoint.

- Privacy: https://kazoomix.com/legal/privacy
- Terms: https://kazoomix.com/legal/terms
- Support: https://kazoomix.com/support
