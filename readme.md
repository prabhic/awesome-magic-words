# Awesome Magic Words [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Named concepts that steer AI coding agents toward a specific way of building software.

"You can only ask for what you can imagine." An agent builds the generic version of whatever you ask for. A precise term like *optimistic UI*, *event-sourced* or *strangler pattern* tells it exactly which approach you mean. This list collects those terms, explains what each one makes the agent do, and links to where it came from.

Each section is a table: the term, what it makes the agent do, and where it came from. Short source names such as swyx are linked once in the Sources section at the end.

## Contents

- [Agent Control](#agent-control)
- [Scope and Change Discipline](#scope-and-change-discipline)
- [Complexity and Abstraction](#complexity-and-abstraction)
- [Testing and Safety](#testing-and-safety)
- [Backend and Architecture](#backend-and-architecture)
- [Data and Performance](#data-and-performance)
- [Security](#security)
- [Frontend and UX](#frontend-and-ux)
- [Phrases That Do Not Work](#phrases-that-do-not-work)
- [Tools](#tools)
- [Sources](#sources)

## Agent Control

| Term                       | What it makes the agent do                                                                  | Source                                                                        |
| -------------------------- | ------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `ultrathink`               | In Claude Code, gives the model the largest budget for extended thinking before it answers. | [Anthropic](https://www.anthropic.com/engineering/claude-code-best-practices) |
| `the work will come to me` | Makes an agent fix neglected operational tasks itself instead of only reporting them.       | [craigbalding](https://x.com/craigbalding/status/2129627467258167518)         |

## Scope and Change Discipline

| Term                                       | What it makes the agent do                                                                | Source |
| ------------------------------------------ | ----------------------------------------------------------------------------------------- | ------ |
| `low blast radius`                         | Keeps a change small and limits what it can break.                                        | Agudo  |
| `surgical change`                          | Edits the existing code at the smallest point that works instead of adding new modules.   | Agudo  |
| `change budget`                            | Sets a hard limit on scope, such as "at most 3 files and about 80 changed lines".         | Agudo  |
| `vertical slice, not a reusable framework` | Builds one complete feature path and stops the agent from writing generic infrastructure. | Agudo  |
| `respect existing boundaries and layering` | Stops the agent from taking shortcuts across architectural layers.                        | Agudo  |

## Complexity and Abstraction

| Term                                     | What it makes the agent do                                                                           | Source |
| ---------------------------------------- | ---------------------------------------------------------------------------------------------------- | ------ |
| `YAGNI`                                  | Cuts features that nobody needs yet ("you aren't gonna need it").                                    | Agudo  |
| `no new abstractions unless unavoidable` | Stops the agent from adding base classes, interfaces and factories with only one use.                | Agudo  |
| `minimal public surface area`            | Keeps new helpers private instead of exporting them.                                                 | Agudo  |
| `keep reasoning local`                   | Limits how many files a reader has to follow to understand the change.                               | Agudo  |
| `composable primitives`                  | Builds small parts that combine with each other instead of one large component that does everything. | swyx   |

## Testing and Safety

| Term                                | What it makes the agent do                                                                                   | Source |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------ | ------ |
| `characterization tests`            | Writes tests that record what legacy code does now, before anything is changed.                              | Agudo  |
| `no-behavior-change refactor first` | Does the cleanup and the new feature in separate steps.                                                      | Agudo  |
| `test seam`                         | Makes code testable in isolation without rewriting it.                                                       | Agudo  |
| `feature flag`                      | Puts the new behavior behind a switch and keeps the old path as the default, so the rollout can be reversed. | Agudo  |
| `chaos engineering`                 | Makes the agent think about how the system behaves when its dependencies fail.                               | swyx   |

## Backend and Architecture

| Term                                   | What it makes the agent do                                                        | Source |
| -------------------------------------- | --------------------------------------------------------------------------------- | ------ |
| `event-sourced`                        | Stores every state change as an event instead of only the latest state.           | swyx   |
| `explicit state machine`               | Writes out every state and transition instead of scattering boolean flags.        | swyx   |
| `local-first`                          | Keeps data on the device and syncs it, so the app works offline.                  | swyx   |
| `control plane vs data plane`          | Separates the code that configures the system from the code that serves requests. | swyx   |
| `workflow orchestration`               | Runs multi-step jobs as durable workflows that can be retried.                    | swyx   |
| `thin adapter around the external API` | Keeps a vendor SDK's types out of the application code.                           | Agudo  |
| `strangler pattern`                    | Replaces a legacy system one piece at a time instead of rewriting it all at once. | Agudo  |
| `keep it in process`                   | Rules out new services, queues and other new infrastructure.                      | Agudo  |
| `audit log`                            | Records who did what and when, in a log that can only be appended to.             | swyx   |
| `linearizability`                      | Asks for strong consistency, so every read sees the latest write.                 | swyx   |

## Data and Performance

| Term                         | What it makes the agent do                                             | Source |
| ---------------------------- | ---------------------------------------------------------------------- | ------ |
| `batching db queries`        | Removes N+1 query patterns.                                            | swyx   |
| `versioning schemas`         | Plans how data changes shape over time, with migrations.               | swyx   |
| `I/O bound vs compute bound` | Makes the agent find the real bottleneck before it optimizes anything. | swyx   |
| `observability`              | Adds structured logs, metrics and traces from the start.               | swyx   |

## Security

| Term                   | What it makes the agent do                                                        | Source |
| ---------------------- | --------------------------------------------------------------------------------- | ------ |
| `authn vs authz`       | Keeps authentication (who you are) separate from authorization (what you may do). | swyx   |
| `PII/secret redaction` | Removes personal data and secrets from logs and error messages.                   | swyx   |

## Frontend and UX

| Term                     | What it makes the agent do                                                                        | Source |
| ------------------------ | ------------------------------------------------------------------------------------------------- | ------ |
| `optimistic UI`          | Updates the screen right away and reconciles with the server in the background.                   | swyx   |
| `perceived latency`      | Designs for how fast the app feels to the user, with skeletons, prefetching and instant feedback. | swyx   |
| `progressive disclosure` | Shows the basic options first and reveals advanced ones only when they are needed.                | swyx   |
| `coyote time`            | Adds a short grace period to input timing, so the interface forgives slightly late actions.       | swyx   |

## Phrases That Do Not Work

Phrases that are popular but have little or no evidence that they help.

| Term                                  | What it makes the agent do                                                                                                          | Source                                            |
| ------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------- |
| `make no mistakes`                    | A vibe-coding meme with no evidence that it helps. State what counts as a mistake and give the agent a way to check, such as tests. | Lademann                                          |
| `this is very important to my career` | An emotional appeal (EmotionPrompt). Later tests found no significant effect, and emotional rewording can lower accuracy.           | Lademann                                          |
| `CRITICAL: You MUST...`               | Shouting in capitals makes recent models overreact. Plain instructions work better.                                                 | Lademann                                          |
| `let's think step by step`            | Improved older models, but the gain is small or negative on reasoning models.                                                       | [Kojima et al.](https://arxiv.org/abs/2205.11916) |

## Tools

- [magic-words](https://github.com/michellemayes/magic-words) - Turns a plain-language problem into the named concept that steers Claude, available as a website and a Claude Code plugin.

## Sources

- [swyx's magic words for backend](https://agihunt.info/en/p/1a23e3a90b78f26dfb9b8db6a6f) - Backend and frontend terms that narrow what an agent builds, quoting poteto's "you can only ask for what you can imagine." Source name: swyx.
- [The Magic Words That Make AI Code Better](https://antonioagudo.com/blog/the-magic-words-that-make-ai-code-better/) - Phrases for scope, abstraction and safety, each with what it does. Source name: Agudo.
- [Make No Mistakes: What Magic Prompt Phrases Actually Do](https://blog.andrelademann.de/posts/make-no-mistakes-magic-prompt-phrases/) - What the research says about popular prompt phrases. Source name: Lademann.
- [What's the Magic Word? A Control Theory of LLM Prompting](https://github.com/amanb2000/Magic_Words) - Research code that treats prompts as control inputs.

## Contributing

Contributions are welcome. Read the [contribution guidelines](contributing.md) first.
