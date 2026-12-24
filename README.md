# Editorial Recension

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)

## At a Glance

An agent plugin built for editing prose down to the knowledge level of the reader by deploying two agents that work in sequence, the Editor and the Evaluator, on a loop of your text until the Evaluator confirms all tests pass (or until each has taken 5 turns, whichever comes first).

_Important Caveat: this was built as a Claude Code plugin and includes the deployment of isolated subagents; however, if your agent does not have subagent deployment as a capability (or does not ingest subagent files from Agent Plugins 1.0.0 standard repos natively) then this plugin will not work as intended. After install, be sure to verify that the subagent files were received and deployable. If they weren't, ask your agent to build the subagents based on the SKILL.md which contains all of the relevant information your subagent needs to function._

## Purpose

Edit prose down to the reader's actual knowledge level, measured — not vibes-edited.

## Mechanism

A three-question intake (target reader; what they can do or understand after; what text) that refuses vague answers — the agent will push back if you say "general audience." Then two subagents run sequentially:

| Agent | What it does |
|---|---|
| Editor | Runs five "schemata" in phases over the text, editing as it goes |
| Evaluator | Scores the edits against measurable features before reading the editor's explanation of what it did. That's blind evaluation, and it's the whole point: it makes the verifier independent of the maker's self-report |

Then back to the Editor. They loop until all tests pass, or 5 turns each. Two circuit breakers:

- After 3 turns with no reduction in failures, it stops and asks you.
- At 5 turns, it presents the best output and the fail points.

## Agent Value-Add

A concrete, working example of the maker/checker split with a measurable termination condition — rare even in agent-framework circles, where the loop usually ends "when the model says it looks good." The blind evaluation step is the transferable technique, not the prose domain.

## Use it for

**Use it for**

- Essays, guides, docs, cross-domain explainers

**Not for**

- Code comments, commit messages, or first drafts

## Install

The plugin is the [`plugin/`](https://github.com/AlastairZeved/Editorial-Recension/blob/main/plugin) folder — `plugin.json` plus `skills/`, `agents/` and `schemata/` — and nothing else in the repository is installed. Every client gets a small manifest that points at that folder, so no plugin content is duplicated anywhere. The folder stands alone because plugin directories accept only Markdown, JSON and small images; the documentation media, tests and tooling stay outside it.

| Client | Install | Manifest it reads |
|---|---|---|
| Claude Code | `/plugin marketplace add AlastairZeved/Editorial-Recension` then `/plugin install editorial-recension@editorial-recension` | `.claude-plugin/marketplace.json` |
| Codex CLI | `codex plugin marketplace add AlastairZeved/Editorial-Recension`, then install Editorial Recension from the Plugins Directory | `.agents/plugins/marketplace.json` |
| GitHub Copilot CLI | `copilot plugin marketplace add AlastairZeved/Editorial-Recension` then `copilot plugin install editorial-recension@editorial-recension` | `.github/plugin/marketplace.json` |
| VS Code | Command Palette → *Chat: Install Plugin From Source* → the repository URL, or register the repository in `chat.plugins.marketplaces` and install from `@agentPlugins` in the Extensions view | `.claude-plugin/marketplace.json` |
| Cursor | Clone, then *Customize* in the sidebar → Editorial Recension → *Install*. For development, symlink the clone's `plugin/` folder into `~/.cursor/plugins/local/` as `editorial-recension`. Cursor loads Agent Plugins packages unchanged, so no Cursor manifest ships here | `plugin/plugin.json` |
| Hermes Agent | `hermes plugins install AlastairZeved/Editorial-Recension/plugin --enable` (repeat with `hermes --profile <name> … --enable` per profile) | `plugin/plugin.json` |
| Anything else | Clone the repository and copy or link its `plugin/` folder into the agent's skill/plugin directory; anything that reads `SKILL.md` picks up `skills/editorial-recension/SKILL.md` inside it | `plugin/plugin.json` |

Route verification: all routes were checked against vendor docs on 2026-09-14 (issue #17) and Hermes Agent additionally on 2026-09-18, but after the 2026-12-22 move into `plugin/` only the Claude Code route was re-run; the Codex, Cursor and Hermes paths are documented but unexercised on their clients.

## How to Use

1. Invoke the skill and a 3-question intake begins: who the target reader is, what the reader should be able to do or understand after reading, and what text is being edited. If the answers you provide are too vague, the agent will not accept it and try to help refine the scope.
2. After answering the intake questions, two agents will be deployed sequentially: The Editor and the Evaluator.
   1. The Editor runs five schemata in phases over your text, editing the text as it runs. Once complete, it passes over the edits to the evaluator agent.
   2. The Evaluator scores the edits themselves before it reads the editor's explanation of what it did, then confirms or rejects the editor's claim that the editing is complete.
3. One after the other they loop until all tests pass (or until five turns are spent) and the edited text is presented to the user.

- If each agent takes three turns and there is no reduction in test failures, the agent will alert the user and ask before continuing.
- If each agent takes five turns and the text still fails, the best output and the fail points are presented.

The plugin is Markdown and JSON instructions only: no code, no hooks, no servers, no analytics, no network calls; it collects and saves nothing. See [PRIVACY.md](./PRIVACY.md).

## License

MIT. See [LICENSE](./LICENSE).
