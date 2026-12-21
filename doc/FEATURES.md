# Reqall plugin feature list

Version: 5 (draft)

This is the list of what a Reqall plugin does. It has two uses:

- **Audit.** Compare an existing plugin against the list and say, feature by
  feature, whether it conforms or what it lacks.
- **Build.** Point a new harness at the list and say "implement this".

Each feature is described by what the user and the agent experience. How a
plugin gets there is its own business: harnesses differ, and each plugin uses
whatever its harness offers. No plugin is the reference for another.

## How to read it

Every feature has a level:

- **Required**: every plugin provides it.
- **Where possible**: provide it when the harness has what it takes. If it does
  not, leave the feature out and say so.

A plugin's answer for each feature is one of:

- **Yes**: the plugin does it without the user or agent having to remember.
- **Partly**: the plugin only instructs the agent to do it, or covers some cases.
  The plugin says what is missing.
- **No**: not provided.

Prefer the strongest form the harness allows: the plugin doing or enforcing the
step itself, then the plugin prompting the agent at the right moment, then
standing instructions the agent is expected to follow, then a command the user
runs. If a harness can do something better than this list describes, do that.

## Rules for every plugin

These hold for every feature below. A plugin that breaks one does not conform,
whatever else it does.

| ID | Rule |
|---|---|
| R1 | **Same project, same name.** The plugin decides which Reqall project a session belongs to exactly as [PROJECT_NAMING.md](PROJECT_NAMING.md) says, and uses that one project for reading and writing throughout a piece of work, unless the user names a different project for a single operation. It never renames or moves existing projects on its own. |
| R2 | **Right place for the right memory.** Repository work goes to the session's project. Account-wide preferences go to the user project, and machine-specific setup goes to the machine project, both named in [PROJECT_NAMING.md](PROJECT_NAMING.md). |
| R3 | **Same vocabulary.** Records use the kinds, statuses, title prefixes and relationships in [Record vocabulary](#record-vocabulary), so memory written by one plugin reads correctly in another. |
| R4 | **Writes are labelled.** Every write carries a label naming the harness and the session, `<harness>:<session>`, when the server accepts one. The label only identifies where a write came from. It is not a credential and contains nothing secret. |
| R5 | **Search before writing.** The plugin looks for an existing record and updates it instead of creating a second one, and it respects the server's answer when a new record looks like a duplicate. |
| R6 | **Sign-in belongs to the harness.** The plugin prefers the harness's own sign-in to Reqall. An API key from the environment is the fallback for unattended use. The plugin never stores a credential in its configuration, asks for one in chat, or reads another harness's credentials. |
| R7 | **Nothing destructive without being asked.** Deleting, merging and sharing happen only when the user asks. Secrets and unrelated private data are never written to memory. |
| R8 | **No false claims.** The plugin says work was saved only when it has evidence that it was. A request to the agent is not evidence. The plugin's README says which features it enforces and which it only asks the agent to do. |
| R9 | **Never in the way.** If the plugin itself fails, the agent keeps working. If Reqall cannot be reached, the agent keeps working and tells the user that memory was not used. |
| R10 | **Works with the server it finds.** The plugin uses only what the connected server offers — preferring higher-level intent tools when available and falling back quietly to lower-level primitives when something newer is missing. |
| R11 | **Quiet by default.** Automatic prompts are bounded so an ordinary session is not interrupted repeatedly, and the user can adjust or turn off the ones that repeat. |
| R12 | **Small local footprint.** Anything the plugin keeps on the machine is minimal, holds no secrets, and is cleaned up when it is no longer needed. |
| R13 | **Shared setting names.** A setting that exists in more than one plugin has the same name and meaning in each. The common ones are `REQALL_API_KEY`, `REQALL_URL`, `REQALL_PROJECT_NAME`, `REQALL_MACHINE_NAME` and `REQALL_WORKSPACE_ROOT`. |

## Features

### Setup

| ID | Feature | Level | What it means |
|---|---|---|---|
| F1 | **Install and connect** | Required | Installing the plugin gives the agent the Reqall tools and the plugin's workflows, with no manual wiring. The server address can be changed for self-hosting. |
| F2 | **Sign in** | Required | The user signs in once, through the harness where it supports that, or with an API key for unattended use (R6). |
| F3 | **Status** | Where possible | The user can ask the plugin what it is doing: whether it is signed in, which project the session belongs to, and whether work is waiting to be saved. |

### Memory while working

| ID | Feature | Level | What it means |
|---|---|---|---|
| F4 | **Context before work** | Required | Before starting a task, the agent knows which project it is in, has recalled memory relevant to the task (using bounded body reads in one call, skipping superseded and cancelled records unless asked, and proceeding without forced extra lookups when nothing is relevant), has seen the project's unfinished work in priority order (blockers, blocked items, open items, work in progress, and link gaps; falling back to open records on older servers, R10), and has seen the project's procedures (see [Procedures](#procedures)) so that it follows the one that covers the task. This is restored after the harness compacts or resumes a conversation. |
| F5 | **Recall before a change** | Required | Before changing a particular file or component, the agent looks for records about it using literal search (with bounded bodies when offered) so file paths and exact identifiers are not dropped as weak semantic matches, and checks what depends on and governs a record before changing what it describes — following directional links (`implements`, `tests`, `blocks`, `parent`) while showing loosely `related` records only one hop away without chaining through them. |
| F6 | **Intent before work** | Required | Once the user has agreed to a piece of work that adds behavior or makes a structural decision, one record saying what is to be built is found or created and linked inline to related records in one step where supported (verifying every link result), before the work starts. Chores, questions and routine fixes get none. |
| F7 | **Notes during work** | Where possible | Meaningful progress is recorded while the session is still going, without interrupting the user. |
| F8 | **Save at the end** | Required | When a piece of work ends, what was done, decided and discovered is in memory (written with inline links in one step where supported, repairing any failed link rather than recreating the record), and the user is told what was recorded. A procedure the work established is saved as one, and a procedure the work showed to be wrong is corrected. When nothing is worth recording, nothing is written. |
| F9 | **Reconcile against intent** | Required | Each intent from F6 ends the session either linked to the work that fulfilled it or to an open task describing what is still missing. Where the server offers single-pass reconciliation, the agent applies missing links and status updates and verifies project link rules in one call, falling back to separate calls on older servers (R10). |
| F10 | **Know what is unsaved** | Required | The plugin keeps track of whether meaningful work has happened that memory does not yet cover, and raises it before the session moves on. It asks a bounded number of times and never traps the agent in a loop. |
| F11 | **Tell work from noise** | Required | Reading, searching and routine version-control steps do not count as work to record. Changes, decisions and findings do, including what a failed attempt revealed. |
| F12 | **Survive context loss** | Where possible | Before the harness discards conversation history, unsaved work is recorded, and the session still knows its intents afterwards. |
| F13 | **Delegated agents** | Where possible | Agents the session hands work to use the same project and label, and what they produce is not lost. Their report that something was saved is checked, not taken on trust. |
| F14 | **Updates from elsewhere** | Where possible | The agent is told when records in its project are changed by another session, a teammate or memory compression. It is not told about its own writes, and a turn with no changes adds nothing. |

### Workflows the user starts

| ID | Feature | Level | What it means |
|---|---|---|---|
| F15 | **Triage** | Required | The user describes a problem. The agent classifies it, asks for the details that matter, checks whether it is already recorded, sets a priority and records it. |
| F16 | **Review** | Required | The agent walks the user through the project's open records and applies what the user decides for each: resolve, archive, update, link or leave. |
| F17 | **Sleep** | Required | The user asks for a project's memory to be tidied. The agent takes the candidates the server offers, shortens, merges, splits and links them, folds temporary work logs into lasting records or drops them, reviews speculative dream records (promoting actionable ones, keeping promising ones active, or discarding stale ones; where the server offers no dream review, Sleep skips it), and reports what changed. This runs only on the user's request, and that request covers the rewrites and deletions it involves, except promoting a dream to `spec` or `arch`, which requires confirmation. Knowledge is kept; wording is not, and dreams are not yet knowledge. |
| F18 | **Check** | Required | The user asks whether the project's specs, work and tests are connected. The agent runs the server's check, looks into each gap it reports, and proposes what the evidence supports: a missing link, a corrected kind or status, or an open task that records a real gap. It asks before writing, never adds a link only to clear a finding, applies approved links and status updates and re-checks in one pass when the server offers it (falling back to separate writes and re-check on older servers, R10), and reports the result before and after. Where the server does not offer the check, the agent says so and stops (R10). |
| F19 | **Dream** | Required | The user asks the agent to dream on a project, with an optional seed topic or focus. The agent draws a diverse sample from the server and generates a small batch (3–6) of practical improvements or counterfactual end-states (`DREAM:`) alongside speculative leaps (`WILD:`). When the user can write to the project, the agent saves them as `dream` records linked `related` to the sampled records that sparked them, skipping duplicates and never editing existing non-dream records; on read-only projects it shows the ideas without writing. This runs only on the user's request. Where the server does not offer dreaming, the agent says so and stops (R10). |

## Record vocabulary

| What happened | Kind | Status |
|---|---|---|
| Bug fixed | `issue` | `resolved` |
| Bug found, not fixed | `issue` | `open` |
| Task completed | `todo` | `resolved` |
| Task identified, not done | `todo` | `open` |
| Structural decision made | `arch` | `resolved` |
| Structural decision agreed, not yet carried out | `arch` | `open` |
| New or changed behavior agreed | `spec` | `open` |
| Test scenario | `test` | `open` |
| Progress on a larger task (a temporary log, see F17) | `work` | `active`, then `resolved` when the task is done |
| How a recurring action is done (see [Procedures](#procedures)) | `proc` | `active`, then `inactive` when it no longer applies |
| Lasting reference note that is not a procedure | `info` | `active` |
| Practical improvement, counterfactual, or speculative leap generated by Dream (see [Dreams](#dreams)) | `dream` | `open`, then `active` when kept in Sleep |

Title prefixes: `BUG:`, `TASK:`, `BLOCKER:`, `FEAT:`, `REFACTOR:`, `SPEC:`,
`ARCH:`, `API:`, `AUTH:`, `DATA:`, `UI:`, `TEST:`, `PROC:`, `WORK:`,
`DREAM:`, `WILD:`.

Relationships:

- `implements`: this work fulfils that intent.
- `blocks`: this open task is what still stands between that intent and done.
- `tests`: this test covers that record.
- `parent`: this record contains that one.
- `related`: worth finding together.

Where the connected server accepts semantic or inverse labels (`implemented_by`,
`blocked_by`, `tested_by`, `contains`, `part_of`), a plugin may use them
directly and fall back to the five canonical labels above on older servers
(R10).

Records are written so that someone with no knowledge of the session can find
them by meaning and understand them.

### Procedures

A procedure (`proc`) is how a recurring action is done in a project: releasing,
running a migration, adding a dependency. It is written as numbered steps or
pseudocode, one action per record, so an agent can carry it out.

- **Not a task.** A task is done once and closed. A procedure is followed every
  time the action comes up.
- **Not a spec.** A spec says what should exist. A procedure says how to do
  something.
- **Not a rule for every session.** What must hold in every session belongs in
  the harness's own standing instructions. A procedure is looked up when its
  action comes up.
- **Found by kind, not by status.** The agent lists the project's procedures
  whatever their status and passes over the ones that are `inactive` or
  `archived`, because a new record may not have been given `active`.
- **Kept true.** A wrong procedure is worse than none, since agents follow it.
  When work shows a step is wrong or missing, the agent corrects the procedure
  before the session ends. One that no longer applies is set `inactive`.
- **One per action.** The agent searches for an existing procedure and updates
  it instead of writing a second one (R5).
- **Older servers.** Where the connected server does not offer the `proc` kind,
  the plugin skips the procedure lookup and saves such a note as `info` (R10).

### Dreams

A dream (`dream`) is a speculative proposal generated from a diverse sample of a
project's memory: a practical improvement, a counterfactual end-state, or a wild
leap.

- **Separate from agreed memory.** The plugin does not request dreams anywhere
  outside Dream and Sleep (not in F4/F5 context, Review, Triage, or Check), so
  unvetted ideas do not crowd out decisions in force.
- **Additive and `related`-only.** Dreaming never edits existing non-dream
  records and links only with `related`, never as `implements`, `tests`,
  `blocks`, or `parent`.
- **Verify before contradicting.** The agent reads the full record before
  claiming a contradiction or citing details from a shortened excerpt.
- **No cross-project bleed into shared projects.** Cross-project sampling is
  off by default and is never used when the target project is shared or public,
  so private material from other projects cannot leak into shared memory
  (R1, R7).
- **Two tiers by prefix.** Practical improvements and counterfactuals use
  `DREAM:`; speculative leaps use `WILD:`. When Sleep promotes a dream into a
  lasting record, those prefixes are stripped and replaced with the target
  kind's prefix, and the promoted record takes the not-yet-done status for its
  target kind (`open`, or `active` for `info`/`proc`) from
  [Record vocabulary](#record-vocabulary).
- **Reviewed in Sleep.** Sleep surfaces unreviewed dreams, where actionable
  ideas are promoted to lasting kinds (never to `spec` or `arch` without
  confirmation), promising ones are kept as `active` so they leave the review
  queue, and stale or moot ones are discarded. Where the connected server offers
  no dream review, Sleep skips it (R10).
- **Older servers.** Where the connected server does not offer dreaming, the
  plugin says so and stops (R10).

## Beyond the list

A plugin may do more than this list when its harness makes something possible.
Such an addition follows the rules above and is named in the plugin's README.
When it has proved useful and another harness could do it too, propose it here
as a "where possible" feature.

## Keeping this list

- A change in what plugins should do is made here first, then in the plugins.
- Adding a required feature or changing a rule raises the version. A plugin says
  which version it conforms to. Version 2 added procedures: the `proc` kind, the
  procedure lookup in F4 and saving procedures in F8.
  Version 3 added Check (F18).
  Version 4 added Dream (F19), the `dream` kind, and dream review in Sleep (F17).
  Version 5 added intent-level tool preference with older-server fallback (R10): bounded-body context recall and prioritized unfinished work in F4, literal file/identifier lookups and directional dependency checks without chaining through `related` in F5, single-step inline writes/links with semantic/inverse labels in F6/F8, and single-pass reconciliation in F9/F18.
- This repository is public. The list describes what a plugin does for the user
  and the agent. It does not describe how the Reqall server works inside, and it
  contains no internal identifiers or infrastructure details. Keep it that way.
- Keep entries general. Details of how one harness does something belong in that
  plugin's own documentation.
