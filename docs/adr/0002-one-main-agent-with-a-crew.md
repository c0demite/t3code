# One main agent with a crew, not a simulated company

The user talks to a single main agent that delegates to a flat crew, in the style of firstmate. We build on upstream's delegated tasks, worktree isolation, scheduled tasks and workflows rather than adding a second orchestration engine.

## Considered options

- **A company model (Paperclip)**: org chart, roles, heartbeats. Rejected as too much structure for one user; we take only its budgets and approvals.
- **Bundling firstmate or Paperclip**: rejected because each brings its own state and supervision alongside upstream's event-sourced orchestrator.

## Consequences

The crew may plan, code, test, review and prepare pull requests alone. Merging to `main`, releasing, spending money, sending messages and permanently deleting data are gates. Upstream's Full access mode runs commands without prompts, so gates need enforcement of their own; a prompt instruction is not enough.

Gates are guardrails, not a security boundary: an agent with shell access can disguise a command. Our own tools can be gated for every provider, while shell commands can only be held where the provider offers a hook, so gates are paired with branch protection and withheld credentials.
