# A curated marketplace, and no Claude Code mods

The marketplace installs from our own catalogue in Claude's `marketplace.json` format. Each add-on is pinned to a commit and file hashes, and the user consents to its capabilities at install and again at every update. Installing from any other address is an advanced option with a warning. Skills and MCP servers come first; add-ons that run their own code come later.

Claude Code mods are not a way to extend our interface: run through the Agent SDK their hooks fire but nothing they draw appears. Panes such as the live map are therefore built into the app.
