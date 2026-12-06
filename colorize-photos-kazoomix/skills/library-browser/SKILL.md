---
name: kazoomix-colorize-photos
description: Create the person's colorize photos in their Kazoomix account: show the models and the price, create only when they asked, and follow the job until it is done.
---

# Photo Colorizer

This plugin creates a colorize photos in the person's Kazoomix account from the brief you agree on in chat.

1. Call `list_colorized_photo_models` to show the models and their starting price.
2. Call `estimate_colorized_photo_cost` with the agreed details and tell the person the price before anything runs.
3. Call `create_colorized_photo` only when the person asked for it, then poll `get_colorized_photo` until it is done. Failed runs are refunded automatically.
4. Call `get_account` when they ask about their plan or remaining credits.
