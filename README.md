# DERIOON for AI tools

Connect Claude Code, Gemini CLI and other AI tools to [DERIOON](https://www.derioon.com): search website templates,
UI kits, 3D assets, components and cursors, and add components to your project with their settings baked in.

The tools talk to the DERIOON MCP server at `https://www.derioon.com/api/mcp`. The first time, your tool opens
DERIOON in the browser to sign in. Your DERIOON plan decides what it can use; code export needs a membership.
Disconnect a tool any time in **Account → AI agents** on derioon.com.

## Claude Code

```
/plugin marketplace add eridalabs/derioon
/plugin install derioon@derioon
```

The plugin adds the server and three skills: `find-in-derioon` (search the library), `derioon-studio` (pick the
right studio tool) and `add-derioon-component` (search, tune and export a component or cursor into the project).

## Gemini CLI

```
gemini extensions install https://github.com/eridalabs/derioon
```

Then type `/mcp auth derioon` to sign in.

## Other tools

Codex, Cursor, VS Code, Windsurf, ChatGPT and the Claude apps: the exact setup for each is on
[derioon.com/mcp](https://www.derioon.com/mcp).

## Layout

- `.claude-plugin/marketplace.json`: the Claude Code marketplace
- `plugins/derioon/`: the Claude Code plugin (manifest, server, skills, icon)
- `gemini-extension.json`, `GEMINI.md`: the Gemini CLI extension

Privacy: https://www.derioon.com/legal/privacy · License: MIT (this repository only; DERIOON's library and
studio pieces are covered by the DERIOON licence).
