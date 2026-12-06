---
name: library-browser
description: Show the person the files already stored in their Kazoomix library, with links, and their account, plan and credit balance. This plugin only reads what already exists; it cannot create, generate or edit any file.
---

# Avatar Presenter Video Maker

This plugin shows the person their Kazoomix account and what they already keep in their library. It works only with files and data that already exist.

1. Call `list_my_media` to list their files, newest first, each with its id and a link.
2. Share the link of any item they ask about; they can view or download it on Kazoomix.
3. Call `get_account` when they ask about their plan or remaining credits.
