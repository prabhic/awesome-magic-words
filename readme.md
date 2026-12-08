# Awesome Magic Words [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Named concepts that steer AI coding agents toward a specific way of building software.

"You can only ask for what you can imagine." An agent builds the generic version of whatever you ask for. A precise term like *optimistic UI*, *event-sourced* or *strangler pattern* tells it exactly which approach you mean. This list collects those terms, explains what each one makes the agent do, and links to where it came from.

Every entry follows this format: **term**: what it makes the agent do. [Source](link).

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
- [Further Reading](#further-reading)

## Agent Control

- **ultrathink**: In Claude Code, gives the model the largest budget for extended thinking before it answers. [Source](https://www.anthropic.com/engineering/claude-code-best-practices)
- **the work will come to me**: Makes an agent fix neglected operational tasks itself instead of only reporting them. [Source](https://x.com/craigbalding/status/2129627467258167518)

## Scope and Change Discipline

- **low blast radius**: Keeps a change small and limits what it can break. [Source](https://antonioagudo.com/blog/the-magic-words-that-make-ai-code-better/)
- **surgical change**: Edits the existing code at the smallest point that works instead of adding new modules. [Source](https://antonioagudo.com/blog/the-magic-words-that-make-ai-code-better/)
- **change budget**: Sets a hard limit on scope, such as "at most 3 files and about 80 changed lines". [Source](https://antonioagudo.com/blog/the-magic-words-that-make-ai-code-better/)
- **vertical slice, not a reusable framework**: Builds one complete feature path and stops the agent from writing generic infrastructure. [Source](https://antonioagudo.com/blog/the-magic-words-that-make-ai-code-better/)
- **respect existing boundaries and layering**: Stops the agent from taking shortcuts across architectural layers. [Source](https://antonioagudo.com/blog/the-magic-words-that-make-ai-code-better/)

## Complexity and Abstraction

- **YAGNI**: Cuts features that nobody needs yet ("you aren't gonna need it"). [Source](https://antonioagudo.com/blog/the-magic-words-that-make-ai-code-better/)
- **no new abstractions unless unavoidable**: Stops the agent from adding base classes, interfaces and factories with only one use. [Source](https://antonioagudo.com/blog/the-magic-words-that-make-ai-code-better/)
- **minimal public surface area**: Keeps new helpers private instead of exporting them. [Source](https://antonioagudo.com/blog/the-magic-words-that-make-ai-code-better/)
- **keep reasoning local**: Limits how many files a reader has to follow to understand the change. [Source](https://antonioagudo.com/blog/the-magic-words-that-make-ai-code-better/)
- **composable primitives**: Builds small parts that combine with each other instead of one large component that does everything. [Source](https://agihunt.info/en/p/1a23e3a90b78f26dfb9b8db6a6f)

## Testing and Safety

- **characterization tests**: Writes tests that record what legacy code does now, before anything is changed. [Source](https://antonioagudo.com/blog/the-magic-words-that-make-ai-code-better/)
- **no-behavior-change refactor first**: Does the cleanup and the new feature in separate steps. [Source](https://antonioagudo.com/blog/the-magic-words-that-make-ai-code-better/)
- **test seam**: Makes code testable in isolation without rewriting it. [Source](https://antonioagudo.com/blog/the-magic-words-that-make-ai-code-better/)
- **feature flag**: Puts the new behavior behind a switch and keeps the old path as the default, so the rollout can be reversed. [Source](https://antonioagudo.com/blog/the-magic-words-that-make-ai-code-better/)
- **chaos engineering**: Makes the agent think about how the system behaves when its dependencies fail. [Source](https://agihunt.info/en/p/1a23e3a90b78f26dfb9b8db6a6f)

## Backend and Architecture

- **event-sourced**: Stores every state change as an event instead of only the latest state. [Source](https://agihunt.info/en/p/1a23e3a90b78f26dfb9b8db6a6f)
- **explicit state machine**: Writes out every state and transition instead of scattering boolean flags. [Source](https://agihunt.info/en/p/1a23e3a90b78f26dfb9b8db6a6f)
- **local-first**: Keeps data on the device and syncs it, so the app works offline. [Source](https://agihunt.info/en/p/1a23e3a90b78f26dfb9b8db6a6f)
- **control plane vs data plane**: Separates the code that configures the system from the code that serves requests. [Source](https://agihunt.info/en/p/1a23e3a90b78f26dfb9b8db6a6f)
- **workflow orchestration**: Runs multi-step jobs as durable workflows that can be retried. [Source](https://agihunt.info/en/p/1a23e3a90b78f26dfb9b8db6a6f)
- **thin adapter around the external API**: Keeps a vendor SDK's types out of the application code. [Source](https://antonioagudo.com/blog/the-magic-words-that-make-ai-code-better/)
- **strangler pattern**: Replaces a legacy system one piece at a time instead of rewriting it all at once. [Source](https://antonioagudo.com/blog/the-magic-words-that-make-ai-code-better/)
- **keep it in process**: Rules out new services, queues and other new infrastructure. [Source](https://antonioagudo.com/blog/the-magic-words-that-make-ai-code-better/)
- **audit log**: Records who did what and when, in a log that can only be appended to. [Source](https://agihunt.info/en/p/1a23e3a90b78f26dfb9b8db6a6f)
- **linearizability**: Asks for strong consistency, so every read sees the latest write. [Source](https://agihunt.info/en/p/1a23e3a90b78f26dfb9b8db6a6f)

## Data and Performance

- **batching db queries**: Removes N+1 query patterns. [Source](https://agihunt.info/en/p/1a23e3a90b78f26dfb9b8db6a6f)
- **versioning schemas**: Plans how data changes shape over time, with migrations. [Source](https://agihunt.info/en/p/1a23e3a90b78f26dfb9b8db6a6f)
- **I/O bound vs compute bound**: Makes the agent find the real bottleneck before it optimizes anything. [Source](https://agihunt.info/en/p/1a23e3a90b78f26dfb9b8db6a6f)
- **observability**: Adds structured logs, metrics and traces from the start. [Source](https://agihunt.info/en/p/1a23e3a90b78f26dfb9b8db6a6f)

## Security

- **authn vs authz**: Keeps authentication (who you are) separate from authorization (what you may do). [Source](https://agihunt.info/en/p/1a23e3a90b78f26dfb9b8db6a6f)
- **PII/secret redaction**: Removes personal data and secrets from logs and error messages. [Source](https://agihunt.info/en/p/1a23e3a90b78f26dfb9b8db6a6f)

## Frontend and UX

- **optimistic UI**: Updates the screen right away and reconciles with the server in the background. [Source](https://agihunt.info/en/p/1a23e3a90b78f26dfb9b8db6a6f)
- **perceived latency**: Designs for how fast the app feels to the user, with skeletons, prefetching and instant feedback. [Source](https://agihunt.info/en/p/1a23e3a90b78f26dfb9b8db6a6f)
- **progressive disclosure**: Shows the basic options first and reveals advanced ones only when they are needed. [Source](https://agihunt.info/en/p/1a23e3a90b78f26dfb9b8db6a6f)
- **coyote time**: Adds a short grace period to input timing, so the interface forgives slightly late actions. [Source](https://agihunt.info/en/p/1a23e3a90b78f26dfb9b8db6a6f)

## Phrases That Do Not Work

Phrases that are popular but have little or no evidence that they help.

- **make no mistakes**: A vibe-coding meme with no evidence that it helps. State what counts as a mistake and give the agent a way to check, such as tests. [Source](https://blog.andrelademann.de/posts/make-no-mistakes-magic-prompt-phrases/)
- **this is very important to my career**: An emotional appeal (EmotionPrompt). Later tests found no significant effect, and emotional rewording can lower accuracy. [Source](https://blog.andrelademann.de/posts/make-no-mistakes-magic-prompt-phrases/)
- **CRITICAL: You MUST...**: Shouting in capitals makes recent models overreact. Plain instructions work better. [Source](https://blog.andrelademann.de/posts/make-no-mistakes-magic-prompt-phrases/)
- **let's think step by step**: Improved older models, but the gain is small or negative on reasoning models. [Source](https://arxiv.org/abs/2205.11916)

## Tools

- [magic-words](https://github.com/michellemayes/magic-words) - Turns a plain-language problem into the named concept that steers Claude, available as a website and a Claude Code plugin.

## Further Reading

- [The Magic Words That Make AI Code Better](https://antonioagudo.com/blog/the-magic-words-that-make-ai-code-better/) - Phrases for scope, abstraction and safety, each with what it does.
- [Make No Mistakes: What Magic Prompt Phrases Actually Do](https://blog.andrelademann.de/posts/make-no-mistakes-magic-prompt-phrases/) - What the research says about popular prompt phrases.
- [What's the Magic Word? A Control Theory of LLM Prompting](https://github.com/amanb2000/Magic_Words) - Research code that treats prompts as control inputs.

## Contributing

Contributions are welcome. Read the [contribution guidelines](contributing.md) first.
