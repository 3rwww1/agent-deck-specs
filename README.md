# agent-deck specs

Design specifications for features proposed to [agent-deck][agent-deck], written with [Spec Kit][spec-kit].

- **`CONTEXT.md`** is the glossary: the domain terms every specification uses, with the words to avoid.
- **`decisions.md`** records the design decisions taken before the first specification, one row per question.
- **`specs/`** holds one directory per feature, created by Spec Kit.

The first feature is session-to-session messaging: a Task-based core that delivers Messages through each tool's own input channel, followed by a full Agent2Agent (A2A) protocol server.

[agent-deck]: https://github.com/asheshgoplani/agent-deck
[spec-kit]: https://github.com/github/spec-kit
