# Awesome Magic Words [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Named concepts that steer AI coding agents toward a specific way of building software.

"You can only ask for what you can imagine." An agent builds the generic version of whatever you ask for. A precise term like *optimistic UI*, *event-sourced* or *strangler pattern* tells it exactly which approach you mean. This list collects those terms, explains what each one makes the agent do, and links to where it came from.

Each section is a table: the term, what it means in plain words, what the agent does differently when you use it, and where it came from. Short source names such as poteto and swyx are linked once in the Sources section at the end.

## Contents

- [Agent Control](#agent-control)
- [Frontend and UX](#frontend-and-ux)
- [Backend and Architecture](#backend-and-architecture)
- [Data and Performance](#data-and-performance)
- [Concurrency and Correctness](#concurrency-and-correctness)
- [Security](#security)
- [Testing and Safety](#testing-and-safety)
- [Scope and Change Discipline](#scope-and-change-discipline)
- [Complexity and Abstraction](#complexity-and-abstraction)
- [Phrases That Do Not Work](#phrases-that-do-not-work)
- [Tools](#tools)
- [Sources](#sources)

## Agent Control

| Term                       | What it means                                                                        | What the agent does differently                                                       | Source                                                                        |
| -------------------------- | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `ultrathink`               | A Claude Code keyword that sets the thinking budget to its maximum.                  | Thinks much longer before answering, for hard design or debugging problems.           | [Anthropic](https://www.anthropic.com/engineering/claude-code-best-practices) |
| `the work will come to me` | An operator's stance: handle the chores you notice instead of filing them as to-dos. | Makes an agent fix neglected operational tasks itself instead of only reporting them. | [craigbalding](https://x.com/craigbalding/status/2129627467258167518)         |

## Frontend and UX

| Term                     | What it means                                                                                                      | What the agent does differently                                                  | Source |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------- | ------ |
| `coyote time`            | In games, a jump still counts for a moment after the character has left the ledge. Named after the cartoon coyote. | Builds input handling that forgives slightly late actions.                       | poteto |
| `hitstop`                | A game pauses for a split second when an attack connects, so the hit feels solid.                                  | Adds a brief freeze on impact so actions feel weighty.                           | poteto |
| `impact frame`           | A single stylized frame, such as a flash or inverted colors, shown at the instant of a hit.                        | Adds a one-frame visual punch at the moment of contact.                          | poteto |
| `perceived latency`      | How long a wait feels, which can differ from how long it actually is.                                              | Adds skeletons, prefetching and instant feedback so waits feel shorter.          | poteto |
| `optimistic UI`          | Showing the result before the server confirms it, and undoing it if the server says no.                            | Updates the screen right away and rolls back if the server rejects the change.   | poteto |
| `graceful degradation`   | When one part fails, the rest keeps working with less, instead of everything breaking.                             | Adds fallbacks so a failing part removes a feature instead of crashing the page. | poteto |
| `progressive disclosure` | Showing what most people need and hiding the rest behind a click, like an "Advanced" toggle.                       | Shows basic options first and puts advanced ones behind a toggle.                | poteto |
| `information scent`      | How clearly a link or label signals what you will find behind it.                                                  | Writes labels and link text that say where they lead.                            | poteto |

## Backend and Architecture

| Term                                   | What it means                                                                                                | What the agent does differently                                                                                         | Source |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------- | ------ |
| `event-sourced`                        | The log of everything that happened is the source of truth. Current state is computed from it.               | Stores every state change as an event instead of only the latest state.                                                 | swyx   |
| `explicit state machine`               | A fixed list of states and the allowed moves between them, like an order going draft → paid → shipped.       | Writes out every state and transition instead of scattering boolean flags.                                              | swyx   |
| `local-first`                          | Your data lives on your device first and syncs to the server, not the other way round.                       | Keeps data on the device and syncs it, so the app works offline.                                                        | swyx   |
| `control plane vs data plane`          | The control plane decides (config, routing rules). The data plane does the work (serves each request).       | Separates the code that configures the system from the code that serves requests.                                       | swyx   |
| `workflow orchestration`               | A coordinator runs a multi-step process, remembers how far it got, and retries failed steps.                 | Runs multi-step jobs as durable workflows that can be retried.                                                          | swyx   |
| `effect-ts`                            | A TypeScript library where the errors a function can raise and the services it needs are part of its type.   | Uses the Effect TypeScript library, so errors, dependencies and retries are typed values instead of thrown exceptions.  | swyx   |
| `durable objects`                      | A Cloudflare feature: one small server with its own storage for one thing, such as one chat room.            | Uses Cloudflare Durable Objects to give each entity, such as a room or document, one stateful single-threaded instance. | swyx   |
| `cloudflare`                           | A cloud platform that runs code close to users, with its own storage and queues.                             | Builds on Cloudflare's platform (Workers, KV, R2, D1) instead of generic servers.                                       | swyx   |
| `preemptive pluralization`             | Turning "one" into "many" before it's needed, because changing it later is much harder.                      | Models one-to-many from the start, such as a user with many emails, instead of retrofitting it later.                   | swyx   |
| `thin adapter around the external API` | A small wrapper that translates between your code and an outside API, so the API's details stay in one file. | Keeps a vendor SDK's types out of the application code.                                                                 | Agudo  |
| `strangler pattern`                    | New code grows around an old system and takes over one route at a time until the old one can be deleted.     | Replaces a legacy system one piece at a time instead of rewriting it all at once.                                       | Agudo  |
| `keep it in process`                   | Everything runs inside the one program you already have.                                                     | Rules out new services, queues and other new infrastructure.                                                            | Agudo  |
| `audit log`                            | An append-only record of who did what, and when.                                                             | Records who did what and when, in a log that can only be appended to.                                                   | swyx   |

## Data and Performance

| Term                         | What it means                                                                                        | What the agent does differently                                           | Source |
| ---------------------------- | ---------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------ |
| `batching db queries`        | Fetching many rows in one query instead of one query per row (the N+1 problem).                      | Removes N+1 query patterns.                                               | swyx   |
| `versioning schemas`         | Every change to the shape of stored data gets a version and a migration.                             | Plans how data changes shape over time, with migrations.                  | swyx   |
| `I/O bound vs compute bound` | Is it slow because it waits on disk, network or database, or because it calculates? The fix differs. | Makes the agent find the real bottleneck before it optimizes anything.    | swyx   |
| `observability`              | Being able to tell what a running system is doing from its logs, metrics and traces.                 | Adds structured logs, metrics and traces from the start.                  | swyx   |
| `anomaly detection`          | Noticing automatically when a number drifts out of its normal range.                                 | Adds checks that flag unusual metrics or behavior before users report it. | swyx   |

## Concurrency and Correctness

| Term               | What it means                                                                                                                                    | What the agent does differently                                                | Source |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------ |
| `liveness`         | The guarantee that something good eventually happens, such as every request getting a reply. Its partner, safety, says nothing bad ever happens. | Adds timeouts and retries so every request eventually gets an answer.          | poteto |
| `deadlock freedom` | No two processes can end up waiting on each other forever.                                                                                       | Takes locks in a fixed order and avoids waits that can form a cycle.           | poteto |
| `linearizability`  | However many machines are involved, operations look as if they ran one at a time in a single order.                                              | Picks storage and locking with strong consistency, so no read sees stale data. | poteto |
| `vacuously true`   | True only because there was nothing to check. "All tests passed" is vacuously true when zero tests ran.                                          | Makes checks fail when there was nothing to check, such as zero tests running. | poteto |

## Security

| Term                   | What it means                                                                                                | What the agent does differently                                                   | Source |
| ---------------------- | ------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------- | ------ |
| `authn vs authz`       | Authentication proves who you are. Authorization decides what you are allowed to do.                         | Keeps authentication (who you are) separate from authorization (what you may do). | swyx   |
| `PII/secret redaction` | Masking personal data, such as names and emails, and secrets, such as keys, before they are logged or shown. | Removes personal data and secrets from logs and error messages.                   | swyx   |
| `NSA CNSA Suite 2.0`   | The US NSA's list of approved cryptography, including algorithms meant to resist quantum computers.          | Picks quantum-resistant cryptography from the NSA's CNSA 2.0 algorithm list.      | swyx   |

## Testing and Safety

| Term                                | What it means                                                                                      | What the agent does differently                                                                              | Source |
| ----------------------------------- | -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ | ------ |
| `characterization tests`            | Tests that pin down what code does today, right or wrong, so you notice when it changes.           | Writes tests that record what legacy code does now, before anything is changed.                              | Agudo  |
| `no-behavior-change refactor first` | Restructure the code without changing what it does, prove that with tests, then add the feature.   | Does the cleanup and the new feature in separate steps.                                                      | Agudo  |
| `test seam`                         | A point where a test can swap a dependency for a fake without editing the code under test.         | Makes code testable in isolation without rewriting it.                                                       | Agudo  |
| `feature flag`                      | A runtime switch that turns a code path on or off without a deploy.                                | Puts the new behavior behind a switch and keeps the old path as the default, so the rollout can be reversed. | Agudo  |
| `chaos engineering`                 | Breaking things on purpose, such as killing servers or adding latency, to see if the system copes. | Makes the agent think about how the system behaves when its dependencies fail.                               | swyx   |

## Scope and Change Discipline

| Term                                       | What it means                                                                    | What the agent does differently                                                           | Source |
| ------------------------------------------ | -------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ------ |
| `low blast radius`                         | How much can break if a change turns out to be wrong. Low means very little.     | Keeps a change small and limits what it can break.                                        | Agudo  |
| `surgical change`                          | The smallest edit, made in the place that already owns the behavior.             | Edits the existing code at the smallest point that works instead of adding new modules.   | Agudo  |
| `change budget`                            | A fixed limit on how many files and lines a change may touch.                    | Sets a hard limit on scope, such as "at most 3 files and about 80 changed lines".         | Agudo  |
| `vertical slice, not a reusable framework` | One feature built end to end through every layer, and nothing general beyond it. | Builds one complete feature path and stops the agent from writing generic infrastructure. | Agudo  |
| `respect existing boundaries and layering` | Each layer keeps talking only to the layers it already talks to.                 | Stops the agent from taking shortcuts across architectural layers.                        | Agudo  |

## Complexity and Abstraction

| Term                                     | What it means                                                                                                              | What the agent does differently                                                                      | Source |
| ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ------ |
| `YAGNI`                                  | "You aren't gonna need it." Don't build for needs you only imagine.                                                        | Cuts features that nobody needs yet ("you aren't gonna need it").                                    | Agudo  |
| `no new abstractions unless unavoidable` | An abstraction is a layer that hides details, such as an interface or base class. Add one only when two real uses need it. | Stops the agent from adding base classes, interfaces and factories with only one use.                | Agudo  |
| `minimal public surface area`            | The fewer things a module exports, the fewer things others can come to depend on.                                          | Keeps new helpers private instead of exporting them.                                                 | Agudo  |
| `keep reasoning local`                   | A reader can understand the code by looking in one place.                                                                  | Limits how many files a reader has to follow to understand the change.                               | Agudo  |
| `composable primitives`                  | Small building blocks that each do one thing and snap together, like Unix commands.                                        | Builds small parts that combine with each other instead of one large component that does everything. | swyx   |

## Phrases That Do Not Work

Phrases that are popular but have little or no evidence that they help.

| Phrase                                | Why it does not work                                                                                                                | Source                                            |
| ------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------- |
| `make no mistakes`                    | A vibe-coding meme with no evidence that it helps. State what counts as a mistake and give the agent a way to check, such as tests. | Lademann                                          |
| `this is very important to my career` | An emotional appeal (EmotionPrompt). Later tests found no significant effect, and emotional rewording can lower accuracy.           | Lademann                                          |
| `CRITICAL: You MUST...`               | Shouting in capitals makes recent models overreact. Plain instructions work better.                                                 | Lademann                                          |
| `let's think step by step`            | Improved older models, but the gain is small or negative on reasoning models.                                                       | [Kojima et al.](https://arxiv.org/abs/2205.11916) |

## Tools

- [magic-words](https://github.com/michellemayes/magic-words) - Turns a plain-language problem into the named concept that steers Claude, available as a website and a Claude Code plugin.

## Sources

- [poteto: learn new words](https://x.com/poteto) - Post on X that started the trend: "learn new words. you can only ask for what you can imagine." Frontend, game-feel and concurrency terms. Source name: poteto.
- [swyx: magic words for better backend](https://agihunt.info/en/p/1a23e3a90b78f26dfb9b8db6a6f) - Post on X, 3 Dec 2026, replying to poteto with backend terms. Source name: swyx.
- [The Magic Words That Make AI Code Better](https://antonioagudo.com/blog/the-magic-words-that-make-ai-code-better/) - Phrases for scope, abstraction and safety, each with what it does. Source name: Agudo.
- [Make No Mistakes: What Magic Prompt Phrases Actually Do](https://blog.andrelademann.de/posts/make-no-mistakes-magic-prompt-phrases/) - What the research says about popular prompt phrases. Source name: Lademann.
- [What's the Magic Word? A Control Theory of LLM Prompting](https://github.com/amanb2000/Magic_Words) - Research code that treats prompts as control inputs.

## Contributing

Contributions are welcome. Read the [contribution guidelines](contributing.md) first.
