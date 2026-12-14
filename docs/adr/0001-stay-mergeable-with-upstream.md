# Stay mergeable with upstream T3 Code

We keep pulling changes from `pingdotgg/t3code` instead of cutting the fork loose, because upstream maintains the provider adapters, remote access and orchestration we build on. Fork features therefore live in their own packages and touch upstream files only at small seams, even where editing upstream code directly would be quicker.

## Consequences

The visual redesign has to touch upstream UI files, so it will be the main source of merge conflicts. Prefer changing shared UI primitives over individual screens.

Upstream numbers database migrations in one sequence and refuses to start on a history it does not recognise. Fork tables must never join that sequence; they need storage with its own migration history.
