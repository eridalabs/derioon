# DERIOON

The `derioon` MCP server searches the DERIOON library (website templates, UI kits, 3D assets, components, cursors)
and exports component code into the project.

- Search first (`search_library`, `search_components`), read a piece's settings (`get_component`), then export
  (`export_component`) in the project's framework: HTML, React or Svelte.
- Searching and reading settings never count; exports use the member's monthly allowance (`get_account` tells how
  many are left).
- The first call opens DERIOON in the browser to sign in. If a call says the sign-in expired, run `/mcp auth derioon`.
