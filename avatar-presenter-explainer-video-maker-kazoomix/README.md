# Avatar Presenter Video Maker

A Claude plugin that shows the person their Kazoomix account and what they already keep in their library.

## What it does
- `list_my_media`: lists their media files, newest first, each with its id and a link
- `get_account`: shows their account, plan and remaining credits

## How to use it
Connect the plugin and Claude signs you in to your Kazoomix account (OAuth; you can create an account on the same page and come straight back to the chat). Then ask in chat: "what is in my library?" or "what is on my account?". Each file comes back with its own link, which you can open or download on Kazoomix. The plugin reads only data and files that already exist in the account.

## Setup
No setup beyond connecting: the plugin talks to the Kazoomix MCP server at `https://kazoomix.com/api/claude/avatar-presenter-explainer-video-maker/mcp` (Streamable HTTP). There are no hooks, commands or local scripts.

The plugin only reads what already exists. Creating new media happens on Kazoomix itself, outside this plugin.
