# ADS maker - Kazoomix

Lay out a promotional creative from your product picture and copy: the headline, an offer line and a call-to-action button on a brand-colour template, exported as a PNG ready for a social ad, saved in your Kazoomix library.

## What it does

`create_creative` takes the headline, an optional offer line and button text, an optional product asset_id, an aspect ratio and a colour theme. It returns the finished creative PNG. `estimate_creative_cost` shows the price first, `get_creative` returns the file, `get_account` shows the plan and balance.

The output is the completed file, not a draft or a prompt for a later generation. No third-party media model is called by this endpoint.

## Install

```
/plugin install ads-maker --marketplace kazoomix/claude-plugins
```

## Connect

The plugin connects to `https://kazoomix.com/api/claude/ads-maker/mcp`. Sign in to Kazoomix, or create an account, the first time Claude uses it.

## Data

The brief and the rendered file are stored in your Kazoomix account. No third-party media model is called by this endpoint.

- Privacy: https://kazoomix.com/legal/privacy
- Terms: https://kazoomix.com/legal/terms
- Support: https://kazoomix.com/support
