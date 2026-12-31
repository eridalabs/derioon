---

name: add-derioon-component
description: Add an animated DERIOON component or cursor (buttons, loaders, carousels, text effects, image trails, cards, menus, backgrounds, cursors) to the user's project with the settings they want. Use when the user asks for a UI piece, an effect or a cursor "from DERIOON", or for something DERIOON's studio makes.
---

# Add a DERIOON component

Uses the `derioon` MCP server.

1. Turn the request into a few plain words for what the piece should be or do ("image trail", "liquid button",
   "fold carousel"). Call `search_components` with them; add `kind: "cursors"` for a cursor.
2. If the user asked to compare, show the top three (name, what it does, picture link) and wait for their pick.
   Otherwise take the best match.
3. Call `get_component` with its id. Map what the user said onto the listed settings: colours as `#rrggbb`, numbers
   inside their range, choices from their options, text within its length. Leave everything else at its default.
4. Pick the framework from the project: React or Next.js `react`, Svelte or SvelteKit `svelte`, anything else `html`.
5. Call `export_component` with the id, the framework and the settings. If it answers that the sign-in expired
   or the plan has no code export, tell the user exactly that, with the link it gives; do not rebuild the piece by
   hand.
6. Write the returned files where the project keeps components (React: both the `.tsx` and its `.css` side by
   side), then place the component where the user asked. Mention any notes it returned (clamped values, sample
   pictures to swap).

Searching and inspecting are free and never count; only `export_component` uses the member's plan.
