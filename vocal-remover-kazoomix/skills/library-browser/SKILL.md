---
name: kazoomix-vocal-remover
description: Create the person's vocal remover in their Kazoomix account: show the models and the price, create only when they asked, and follow the job until it is done.
---

# Vocal Splitter

This plugin creates a vocal remover in the person's Kazoomix account from the brief you agree on in chat.

1. Call `list_vocal_split_models` to show the models and their starting price.
2. Call `estimate_vocal_split_cost` with the agreed details and tell the person the price before anything runs.
3. Call `create_vocal_split` only when the person asked for it, then poll `get_vocal_split` until it is done. Failed runs are refunded automatically.
4. Call `get_account` when they ask about their plan or remaining credits.
