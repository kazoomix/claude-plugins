---
name: library-browser
description: Show the person the pictures already stored in their Kazoomix library, with links, and their account, plan and credit balance. This plugin only lists images that already exist in the library; it cannot create, generate or edit any file.
---

# Image to Video

This plugin shows the person what they already keep in their Kazoomix library. It works only with files that already exist.

1. Call `list_my_images` to list their images, newest first, each with its id and a link.
2. Share the link of any image they ask about; they can view or download it on Kazoomix.
3. Call `get_account` when they ask about their plan or remaining credits.
