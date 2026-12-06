---
name: kazoomix-background-remover
description: Create the person's background remover in their Kazoomix account: show the models and the price, create only when they asked, and follow the job until it is done.
---

# Background Eraser

This plugin creates a background remover in the person's Kazoomix account from the brief you agree on in chat.

1. Call `list_cutout_models` to show the models and their starting price.
2. Call `estimate_cutout_cost` with the agreed details and tell the person the price before anything runs.
3. Call `create_cutout` only when the person asked for it, then poll `get_cutout` until it is done. Failed runs are refunded automatically.
4. Call `get_account` when they ask about their plan or remaining credits.
