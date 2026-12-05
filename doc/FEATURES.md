# Reqall plugin feature canon

Canon version: 1 (draft)

This is the list of things a Reqall plugin does. Every harness plugin implements
from this list. No plugin is the reference for another: when you build or update
a plugin, read this document and your harness's own documentation, not a sibling
plugin's source.

Each entry states an outcome and the rules that must hold. It does not say how to
get there, because harnesses differ. Use the strongest mechanism your harness
offers (see [Using what the harness offers](#using-what-the-harness-offers)).

## What belongs in this document

This repository is public. An entry describes what a plugin does as seen by the
user and the agent, and nothing else.

Do not add:

- how the Reqall server ranks, classifies, deduplicates, redacts, consolidates,
  stores or schedules anything;
- thresholds, limits or timings that are not already part of a tool's advertised
  schema or a published plugin README;
- internal issue numbers, record ids, migration names, hostnames or
  infrastructure details;
- one harness's hook names, tool names or file layout as a requirement on others.

Where a plugin depends on server behavior, it depends on the tool schema the
server advertises at run time and on the results the tools return. Say that, and
stop there.

## Terms

- **Harness**: the agent host a plugin runs in.
- **Session**: one conversation in the harness, across resume and compaction.
- **Bound project**: the Reqall project a session reads from and writes to.
- **Intent**: one `spec` or `arch` record describing what a piece of work is
  meant to produce, agreed before the work starts.
- **Outcome**: a record of what was done or found (`work`, `todo`, `issue`,
  `test`, `info`, or a resolved `arch`).
- **Owed**: meaningful work has happened that no outcome record covers yet, or an
  intent has no outcome linked to it.

## Levels and conformance

Each entry has a level:

- **Contract**: must be identical in every plugin. Two plugins on the same
  account and project must agree, or memory forks.
- **Core**: every plugin provides it. A harness that cannot provide it in full
  declares a degraded form and says what the user must do by hand.
- **Optional**: provide it when the harness can do it well. Do not fake it.

A plugin declares, per entry, one of `implemented`, `degraded` or `n/a`, with the
mechanism it uses. The declaration lives in the plugin's own repository. Its file
format and the script that builds the cross-plugin matrix are not defined yet.

## Using what the harness offers

For each feature, pick the strongest mechanism available, in this order:

1. **Enforced**: the harness lets the plugin hold or redirect the agent until the
   outcome is reached (for example, holding the end of a turn).
2. **Automatic**: the plugin runs code at the right moment and injects an
   instruction or does the step itself.
3. **Standing guidance**: always-loaded rules or agent instructions tell the
   agent to do the step.
4. **On request**: a command or skill the user or agent invokes.

Capabilities worth checking in your harness: running code at session start, at
each user prompt, before and after tool calls, at turn end, before compaction and
at session end; holding a turn open; background or delegated agents; local state
that survives across turns; a native MCP client with OAuth; a settings surface;
commands and skills.

If the harness has a capability that serves a feature better than any plugin does
today, use it. If it enables something this list does not have, build it as an
[extension](#extensions).

## Contracts

### C-PROJECT: project identity

A plugin resolves the bound project exactly as [PROJECT_NAMING.md](PROJECT_NAMING.md)
specifies and reuses that one identity for recall, work, persistence and
verification. It does not re-derive the name mid-session, repair an explicit
name, or rename or migrate existing projects as a side effect.

### C-ROUTING: reserved projects

Account-wide preferences and conventions go to the reserved user project.
Machine-specific configuration and fixes go to the reserved machine project.
Repository work goes to the bound project. Names are defined in
[PROJECT_NAMING.md](PROJECT_NAMING.md).

### C-ENV: shared settings names

Settings that mean the same thing use the same environment variable name in
every plugin: `REQALL_API_KEY`, `REQALL_URL`, `REQALL_PROJECT_NAME`,
`REQALL_MACHINE_NAME`, `REQALL_WORKSPACE_ROOT`. A plugin may add its own, with
the `REQALL_` prefix.

### C-AUTH: authentication

- Prefer the harness's own MCP OAuth sign-in to the Reqall server. The harness
  holds and refreshes the token; the plugin does not.
- An API key from the environment is the fallback for headless use. It is never
  written to plugin configuration, never asked for in chat, and never logged.
- A plugin never reads another harness's stored credentials.

### C-ATTRIB: write attribution

- Each session has one label, `<harness>:<session identifier>`, stable across
  resume and compaction and inherited by agents the session delegates to.
- Every write call whose advertised schema accepts a session label carries it.
  When the schema does not accept one, the plugin omits it.
- The label is correlation only. It is not a credential, grants nothing, and is
  not the subscription subscriber name. It contains no credentials or file paths.
- A plugin never invents a label or substitutes a project name for one.

### C-KINDS: record kinds, statuses and titles

Plugins classify work the same way:

| Work | Kind | Status |
|---|---|---|
| Bug fixed | `issue` | `resolved` |
| Bug found, not fixed | `issue` | `open` |
| Discrete task completed | `todo` | `resolved` |
| Task identified, not done | `todo` | `open` |
| Structural decision made | `arch` | `resolved` |
| Structural decision agreed, not yet realized | `arch` | `open` |
| New or changed behavior agreed | `spec` | `open` |
| Test scenario | `test` | `open` |
| Progress on a larger task | `work` | `active` |
| Durable reference note | `info` | `active` |
| Trivial, read-only or bookkeeping | none | skip |

Title prefixes: `BUG:`, `TASK:`, `BLOCKER:` for issues and tasks; `SPEC:`,
`ARCH:`, `API:`, `AUTH:`, `DATA:`, `UI:` for intent; `FEAT:`, `REFACTOR:` for
features; `WORK:` for work logs; `TEST:` for tests.

Records are written to be found later by meaning, by someone with no knowledge
of the session that wrote them.

### C-LINKS: relationships and reconciliation

Relationships are `implements`, `blocks`, `tests`, `parent` and `related`.

- Fulfilled intent: an outcome record `implements` the intent.
- Unfulfilled intent: an open `todo` describing the gap `blocks` the intent.
- A test record `tests` what it covers.
- A record that was only read for background is not a commitment and needs no
  link.

### C-WRITE: handling write results

- Search before creating. Update an existing record by id instead of writing a
  second one.
- Pass links on the same call that creates the record when the schema allows it.
  That call is not all-or-nothing: check each link result, and repair a failed
  link between the two existing records. Never recreate a saved record because a
  link failed.
- A create may come back as an existing record, or be refused as a likely
  duplicate with candidates listed. Treat the first as already saved. For the
  second, decide: update the candidate by id, or resend marked as a deliberate
  duplicate when it is a different item. Never use that marker just to get past
  the refusal.
- A saved record may contain placeholders where the server removed a
  sensitive-looking value. That is expected. Do not resend to get the value
  stored.

### C-COMPAT: schema gating

A plugin sends only the arguments, kinds and operations the connected server
advertises. When something is missing, it falls back to what is supported and
says nothing to the user unless a requested feature cannot run. Detection
happens once per session, not on every call.

### C-SAFETY: destructive and sensitive operations

- Deleting records or projects, merging projects, and sharing run only on an
  explicit user request. Memory compression ([F-SLEEP](#f-sleep-compress-memory))
  is the one case where a user's request authorizes deletes in bulk.
- A plugin never persists credentials or private data unrelated to the work.
- Local plugin state holds identifiers and timestamps, not prompts, record
  bodies or secrets, and is removed when the session ends.

### C-HONESTY: no false guarantees

- A plugin failure never blocks the agent and never reports that persistence
  happened. Fail open.
- A request to the agent is not proof. A plugin treats work as persisted only
  when it has seen the write succeed or has read the record back.
- Each plugin's README states which features are enforced, which are automatic,
  and which are guidance the agent is expected to follow.

## Features

### F-CONNECT: connection to Reqall

Level: core.

Installing the plugin gives the agent the Reqall tools with no manual wiring.
The server origin is configurable for self-hosting.

### F-CONTEXT: context before work

Level: core.

Before the first piece of work in a session, the agent has: resolved the bound
project, searched memory for records relevant to the task, and seen the
project's open records.

- For a plain question, the search alone is enough.
- An empty result is reported and work proceeds.
- Context is re-established after compaction or resume, without repeating work
  the session already did.
- A harness that can enforce may keep changes from being made until context is
  loaded, provided the agent can still reach the Reqall read tools.

### F-RECALL: recall at the point of change

Level: optional.

Just before a specific file or component is changed, records about it are
surfaced. If the harness cannot deliver this before the change, leave it out:
recall that arrives after the edit is worse than none.

### F-INTENT: intent before work

Level: core.

Once scope is agreed and before the first change, exactly one intent record
exists for the work and is linked to related records.

- Scope is agreed when the user accepts a plan, confirms an approach, or asks
  for a specific non-trivial change. Use the harness's plan-acceptance signal
  when it has one.
- Chores, questions, typos and single-file fixes get no intent record.
- Reuse an existing intent that already describes the work. Create at most one
  per task; sub-scopes go in the body.
- The body states what will exist, why, the agreed approach, acceptance criteria
  and non-goals.
- The session remembers which intents it wrote or selected, including across
  compaction, so persistence can reconcile against them.

### F-DOCUMENT: documentation during work

Level: optional.

Meaningful work is recorded while the session is still running, without
interrupting the user or the main line of work.

- Most activity is progress on a larger task: update the session's one `work`
  record instead of writing a record per action.
- Skip what [F-ACTIVITY](#f-activity-knowing-what-counts-as-work) does not count.
- Prompts to document are throttled, and the interval is configurable.
- Use a background or delegated agent when the harness has one.

### F-PERSIST: persistence and reconciliation

Level: core.

When a piece of work ends, everything meaningful from it is in Reqall and every
intent of the session is reconciled.

- One outcome record per meaningful item, classified per
  [C-KINDS](#c-kinds-record-kinds-statuses-and-titles).
- Each intent gets an `implements` link from an outcome, or a gap `todo` that
  `blocks` it.
- Decisions made in conversation count, not only file changes.
- The agent tells the user what was recorded. When nothing merits a record, it
  says so and writes nothing.

### F-OWED: knowing what is owed

Level: core. Often degraded.

The plugin tracks whether work is owed and brings it up at the end of a turn or
session.

- Enforced form: the turn does not end while work is owed. The hold is bounded:
  ask once, check once, then let the turn end and carry what is still owed
  forward. Never loop.
- Work is cleared by evidence per [C-HONESTY](#c-honesty-no-false-guarantees),
  not by having asked.
- Work done after a record was written is not covered by that record.
- Conversation-only sessions do not trigger a hold unless the user opts in.
- Degraded form: standing guidance to persist before finishing, plus an
  on-request command. Declare it as degraded.

### F-ACTIVITY: knowing what counts as work

Level: core where the plugin observes tool calls.

- Reads, searches and listings are not work.
- Successful version-control bookkeeping (staging, committing, pushing, pulling,
  opening or merging a pull request) is not work worth a record.
- A failed or blocked action is not completed work, but it may be a finding
  worth recording.
- When a command cannot be classified with confidence, count it.

### F-HANDOFF: surviving context loss

Level: optional.

Before the harness discards context, unrecorded decisions and work are
persisted, and the session's intent records remain known afterwards. Where the
harness gives no chance to act before context is lost, save intent and progress
incrementally instead.

### F-DELEGATE: delegated agents

Level: core where the harness has delegated agents.

- A delegated agent works under the session's bound project and attribution
  label.
- Findings and plans produced by delegated agents are not lost: they count as
  activity for [F-OWED](#f-owed-knowing-what-is-owed).
- The plugin defines who owns final persistence, and a delegated agent's report
  of saved records is checked before it clears anything.
- A handoff does not produce a second record for the same work.

### F-SUBSCRIBE: updates from elsewhere

Level: optional.

The agent learns when records in the bound project change because of another
session, a teammate or memory compression.

- Subscribe once per session, with a cursor of the session's own. A new
  subscription starts at the present; nothing is replayed.
- Deliver updates at the start of a turn. A quiet poll adds nothing to context.
- Drop an update only when it is this account's own write and carries this
  session's attribution label. Keep everything else, including another session's
  edit to a record this session wrote.
- Updates are background. Read the record before relying on one.
- Scope polls to the bound project, and rebind when the project changes.
- Release the subscription at session end when the harness allows it.
- Polling is throttled by a configurable interval.

### F-TRIAGE: triage an incoming issue

Level: core. On request.

The user describes a problem; the agent classifies it, asks for the details that
category needs, checks for an existing record, sets a priority, and writes one
linked record.

### F-REVIEW: review open records

Level: core. On request.

The agent walks the user through the bound project's open records, optionally
filtered by kind, and applies what the user decides to each: resolve, archive,
update, link or leave.

### F-SLEEP: compress memory

Level: core. On request only.

The user asks for a project's memory to be compressed. The agent fetches the
candidates the server offers, decides what to do with each using the operations
the server advertises, applies them in one batch, and reports counts.

- Never started by the agent on its own.
- The user's request authorizes the rewrites and deletes in that batch. No
  per-item confirmation.
- Knowledge is kept; wording is not. When a candidate is unclear, leave it for a
  later pass.
- Inspect every result. Do not resend a whole batch after an ambiguous response.
- If the server declines because a pass ran recently, report when the next one
  can run and stop.

### F-OUTAGE: working when Reqall is unreachable

Level: optional.

When Reqall cannot be reached or sign-in has failed, work continues, nothing is
held, and the agent's final message says that context and persistence did not
run. An ordinary tool error is not an outage. The next turn tries again.

### F-STATUS: status on request

Level: optional.

The user can ask the plugin what it is bound to: sign-in state, bound project,
session label and whether work is owed. The answer contains no secrets.

### F-TUNING: cadence controls

Level: core where the plugin prompts or holds automatically.

Every automatic prompt or hold has an interval the user can change, and a way to
turn the throttle off. Defaults keep a normal session quiet.

## Extensions

An extension is a feature one plugin has because its harness makes it possible.
Extensions are encouraged.

- An extension obeys every contract above.
- The plugin lists its extensions in its conformance declaration, with one line
  on what each does for the user.
- When an extension has proved useful and at least one other harness could
  support it, propose it here as an optional feature, described as an outcome.

## Changing this list

- Changes are made here first, then in plugins.
- Adding an optional feature or clarifying wording is a minor change. Adding a
  core feature, or changing a contract, raises the canon version.
- A plugin states the canon version it conforms to.
- Before merging a change, check it against
  [What belongs in this document](#what-belongs-in-this-document).
