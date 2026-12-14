# The second brain is Markdown in its own Git repository

Notes are plain Markdown in a local Git repository outside project checkouts, with a rebuildable SQLite full-text index, served to every provider through the MCP server we already host. Keeping notes inside a project would let worktrees split them and checkpoint restores roll them back.

Project facts are saved at once, with a source and an undo. Rules and decisions that change agent behaviour wait for the user. Notes stay within their project, apart from a small shared set of user preferences. The only automatic capture is a short summary when a task ends.

## Considered options

- **basic-memory**: the closest fit, rejected for AGPL-3.0, a Python runtime and a second writer.
- **Graph or vector memory (Graphiti, Cognee, Mem0)**: rejected for now as extra services whose model-made entries are hard to correct by hand.
