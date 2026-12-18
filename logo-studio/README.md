# Logo Maker - Kazoomix

Design a vector logo from a short brief: a geometric mark in the brand's colours with the brand name in clean type, exported as an SVG and a high-resolution PNG, saved in your Kazoomix library.

## What it does

`create_logo` takes the brand name, a mark family (orbit, shield, peak, bolt, leaf, wave, hex, spark), an optional tagline and a colour theme. It returns an SVG and a PNG of the finished logo. `estimate_logo_cost` shows the price first, `get_logo` returns the files, `get_account` shows the plan and balance.

The output is the completed file, not a draft or a prompt for a later generation. No third-party media model is called by this endpoint.

## Install

```
/plugin install logo-studio --marketplace kazoomix/claude-plugins
```

## Connect

The plugin connects to `https://kazoomix.com/api/claude/logo-studio/mcp`. Sign in to Kazoomix, or create an account, the first time Claude uses it.

## Data

The brief and the rendered file are stored in your Kazoomix account. No third-party media model is called by this endpoint.

- Privacy: https://kazoomix.com/legal/privacy
- Terms: https://kazoomix.com/legal/terms
- Support: https://kazoomix.com/support
