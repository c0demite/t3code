# Todly Code vocabulary

Terms Todly Code, an unofficial fork of T3 Code, adds on top of the upstream [glossary](./docs/internals/00_glossary.md). Upstream terms (thread, turn, provider, worktree) keep their upstream meaning.

## Language

**Main agent**:
The one agent the user talks to. It turns a goal into tasks, hands them to the crew, and reports outcomes.
_Avoid_: First mate, CEO, orchestrator (upstream's name for the service that serializes commands)

**Crew**:
All agents working for a main agent at a given moment, whatever provider runs them.
_Avoid_: Company, team, swarm

**Crew member**:
One agent working on one task in its own thread, reporting only to the main agent.
_Avoid_: Employee, worker

**Gate**:
An action that always waits for the user's decision, however autonomous the crew is.
_Avoid_: Approval (upstream's per-command permission prompt)

**Live map**:
The view that shows the main agent, the crew, and what each of them is doing right now.
_Avoid_: Lot map, dashboard

**Mission**:
What the user asks the main agent to achieve. It owns the tasks, the usage limit and the outcome report.
_Avoid_: Goal (upstream's per-thread `/goal` command), project (upstream's workspace record), epic

**Council**:
Several models answering the same question independently, returned as one recommendation and the points they disagree on.
_Avoid_: Vote, debate

**Second brain**:
The notes agents and the user keep about a project and about the user's preferences.
_Avoid_: Memory (providers' own memory features), knowledge graph

**Catalogue**:
The reviewed list of add-ons the marketplace installs from.
_Avoid_: Registry (upstream's ACP provider registry)
