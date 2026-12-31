---

name: find-in-derioon
description: Find items in the DERIOON library (website templates, UI kits, components, 3D assets, shaders, textures, mockups, icons, workflows) when someone is building a site or app and wants a ready-made starting point, asks "is there a template for...", or names DERIOON.
---

# Find in DERIOON

The DERIOON MCP server (`derioon`) searches the public library. It is read-only.

1. Turn the request into a few plain words (what it is, the feel, the must-have parts): "katana webshop 3d", "dark saas".
2. Call `search_library` with those words. Add `category` when the kind is clear (`website-templates`, `ui-kits`,
   `components`, `3d-assets`, `shaders`, `textures`, `mockups`, `icons`, `workflows`). Use `list_categories` if unsure.
3. For the two or three best matches, call `get_item` and read the description, formats and what is inside.
4. Answer with a short list: title, one line on why it fits, tier, and the page link. Say which one you would start from.

Rules:

- Only show what the tools return. Never invent items, prices, ratings or features.
- Downloads happen on the DERIOON site with a membership (free items need a free account). Send people to the page
  link; do not promise a file.
- If nothing fits, say so and suggest fewer or other words, or the closest category.
