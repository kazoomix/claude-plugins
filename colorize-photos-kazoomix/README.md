# Photo Colorizer

A Claude plugin that shows the person their Kazoomix account and what they already keep in their library.

## What it does
- `list_colorized_photo_models`
- `estimate_colorized_photo_cost`
- `create_colorized_photo`
- `get_colorized_photo`
- `list_my_images`
- `get_account`

## How to use it
Connect the plugin and Claude signs you in to your Kazoomix account (OAuth; you can create an account on the same page and come straight back to the chat). Then ask in chat: "what is in my library?" or "what is on my account?". Each file comes back with its own link, which you can open or download on Kazoomix. The plugin reads only data and files that already exist in the account.

## Setup
No setup beyond connecting: the plugin talks to the Kazoomix MCP server at `https://kazoomix.com/api/claude/colorize-photos/mcp` (Streamable HTTP). There are no hooks, commands or local scripts.

Creating runs in the person's Kazoomix account: the price is shown before each run and failed runs are refunded automatically.
