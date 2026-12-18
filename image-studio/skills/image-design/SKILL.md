---
name: image-design
description: "Use when the person wants a poster, a quote card, a patterned background or a designed graphic: compose it with Kazoomix and give them the PNG."
---

# Image - Kazoomix

Compose the graphic from the brief: shapes in a colour theme, the headline in clean type. The output is the finished PNG, not a prompt for another service.

## Tools

`create_image` takes a kind (poster, quote, pattern), a headline and an optional subline, an aspect ratio and a colour theme. It returns the finished PNG. `estimate_image_cost` shows the price first, `get_image` returns the file, `get_account` shows the plan and balance.

## How to use it

1. Clarify the brief with the person if anything is missing.
2. Prepare the inputs as the tool expects them, using only what the person asked for.
3. Call the create tool and give the person the file. That is the finished result, not a draft or a prompt for another service.

## Examples

- "A square poster that says Launch Week, purple, with a subline." → kind poster, headline Launch Week, palette royal, aspect_ratio 1:1.
