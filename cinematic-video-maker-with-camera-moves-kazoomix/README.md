# Cinematic Camera Video Maker

A Claude plugin that shows the person their Kazoomix account.

## What it does
- `get_account`: shows their account, plan and remaining credits

## How to use it
Connect the plugin and Claude signs you in to your Kazoomix account (OAuth; you can create an account on the same page and come straight back to the chat). Then ask in chat: "what is on my account?". The plugin reads only data and files that already exist in the account.

## Setup
No setup beyond connecting: the plugin talks to the Kazoomix MCP server at `https://kazoomix.com/api/claude/cinematic-video-maker-with-camera-moves/mcp` (Streamable HTTP). There are no hooks, commands or local scripts.

The plugin only reads what already exists. Creating new media happens on Kazoomix itself, outside this plugin.
