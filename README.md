# Editorial Recension SKILL.md

[![Standard Readme](https://img.shields.io/badge/standard--readme-fde047.svg)](https://github.com/RichardLitt/standard-readme)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)

## At a Glance

An agent plugin built for editing prose down to the knowledge level of the reader by deploying two agents that work in sequentially, the Editor and the Evaluator, on a loop of your text until the Evaluator confirms all tests pass (or until each has taken 5 turns, whichever comes first).

***Important Caveat:*** _this was built as a Claude Code plugin and includes the deployment of isolated subagents; however, if your agent does not have subagent deployment as a capability (or does not ingest subagent files from Agent Plugins 1.0.0 standard repos natively) then this plugin will not work as intended. After install, be sure to verify that the subagent files were received and deployable. If they weren't, ask your agent to build the subagents based on the SKILL.md which contains all of the relevant information your subagent needs to function._

---

## Install

The plugin is the [`plugin/`](./plugin) folder — `plugin.json` plus `skills/`, `agents/` and `schemata/` — and nothing else in the repository is installed. Every client gets a small manifest that points at that folder, so no plugin content is duplicated anywhere. The folder stands alone because plugin directories accept only Markdown, JSON and small images; the documentation media, tests and tooling stay outside it.

| Client | Install | Manifest it reads |
|---|---|---|
| **Claude Code** | `/plugin marketplace add AlastairZeved/Editorial-Recension` then `/plugin install editorial-recension@editorial-recension` | `.claude-plugin/marketplace.json` |
| **Codex CLI** | `codex plugin marketplace add AlastairZeved/Editorial-Recension`, then install Editorial Recension from the Plugins Directory | `.agents/plugins/marketplace.json` |
| **GitHub Copilot CLI** | `copilot plugin marketplace add AlastairZeved/Editorial-Recension` then `copilot plugin install editorial-recension@editorial-recension` | `.github/plugin/marketplace.json` |
| **VS Code** | Command Palette → *Chat: Install Plugin From Source* → the repository URL, or register the repository in `chat.plugins.marketplaces` and install from `@agentPlugins` in the Extensions view | `.claude-plugin/marketplace.json` |
| **Cursor** | Clone, then *Customize* in the sidebar → Editorial Recension → *Install*. For development, symlink the clone's `plugin/` folder into `~/.cursor/plugins/local/` as `editorial-recension`. Cursor loads Agent Plugins packages unchanged, so no Cursor manifest ships here | `plugin/plugin.json` |
| **Hermes Agent** | `hermes plugins install AlastairZeved/Editorial-Recension/plugin --enable` (repeat with `hermes --profile <name> … --enable` per profile) | `plugin/plugin.json` |
| **Anything else** | Clone the repository and copy or link its `plugin/` folder into the agent's skill/plugin directory; anything that reads `SKILL.md` picks up `skills/editorial-recension/SKILL.md` inside it | `plugin/plugin.json` |

Each route was checked against that vendor's own documentation on 2026-09-14 (the verification table lives in issue #17). Google Antigravity is not a supported route: its workspace wrapper depended on a symlink to `skills/` that zip archives and plugin uploaders either reject or follow into a duplicate skill, so the wrapper was removed. Hermes Agent was additionally checked on 2026-09-18, against its docs and a live end-to-end run: the CLI ingests `plugin.json` as a portable Agent Plugins package and registers the skill as `agent-plugin-editorial-recension-0d1aeec2:editorial-recension`; it does not ingest `agents/` natively, so the skill dispatches the editor and evaluator itself as isolated subagents using the agent files as their definitions (the fallback path described in the caveat above). The plugin moved from the repository root into `plugin/` on 2026-12-22; after that move only the Claude Code route was re-run. The Hermes command above follows the `owner/repo/subfolder` form in Hermes's own installer source, and the Cursor and Codex routes follow from the manifests now pointing at `./plugin`; none of the three was exercised on its client.

### Keeping the manifests in sync

`plugin/plugin.json` is the single source of truth for name, version, description, author, repository and license. Every client manifest is generated from it:

```sh
python3 scripts/sync_manifests.py --write   # rewrite the client manifests from plugin.json
python3 scripts/sync_manifests.py           # drift check + structural validation, no writes
```

Bump the version in `plugin/plugin.json` only. CI runs the same script on every push and pull request — tree surface, drift and per-harness fields — re-runs `--write` and fails if that changes anything, tracked or untracked, and runs `claude plugin validate . --strict`. The same script holds `plugin/` to a plugin directory's submission limits: Markdown, JSON and PNG only, no file over 256 KiB, no symlinks.

---

## How to Use

Invoke the skill and a 3 question intake begins: who the target reader is, what the reader should be able to do or understand after reading, and what text is being edited. If the answers you provide are too vague, the agent will not accept it and try to help refine the scope. 

After answering the intake questions, two agents will be deployed sequentially: The Editor and the Evaluator. 

The **Editor** loops five questions and runs them in phases over your text, editing the text as it runs. Once complete, it passes over the edits to the evaluator agent.

The **Evaluator** scores the edits themselves *before* it reads the editor's explanation of what it did, then confirms or rejects the editor's claim that the editing is complete. 

<img src="docs/media/agent-cards.svg" alt="Two slate plates side by side, matching the film's title cards: EDITOR in ember, rewrites the text through five schemata, in phases; EVALUATOR in verdict green, scores the result against measurable features, blind. Beneath them the line: they loop until the evaluator confirms the termination condition." width="100%">

One after the other they loop until all tests pass (or until five turns are spent) and the edited text is presented to the user. 

***If each agent takes three turns and there is no reduction in test failures, the agent will alert the user and ask before continuing.***

***If each agent takes five turns and the text still fails, the best output and the fail points are presented.***


## When to Use

- Editing prose, essays, guides, documentation, or any writing with a reasoning chain
- Writing that bridges domains (explaining one field's concepts using another field's language)
- Any time writing must be followable by someone without the author's domain expertise
- When you need a text to "tighten up" or need a little help to "make this land"

## When Not to Use

- Code comments, commit messages, quick responses
- Writing where the audience shares the author's domain expertise and jargon is appropriate
- First drafts that haven't been written yet (this is an editing loop, not a generation tool)

---

## Privacy

The plugin is Markdown and JSON instructions only: no code, no hooks, no servers, no analytics, no network calls.

| Question | Answer |
|---|---|
| What does the plugin collect or send to the maintainer? | Nothing |
| What does the plugin save? | Nothing. It writes no files; the edited text is shown in the conversation |
| Where does your text go? | To the agent you run it in, and to the editor and evaluator subagents that agent starts on the same service |
| Who governs how it is processed and retained? | Your agent application and its model provider, under their own terms |

Your agent may keep conversation history that includes the text you supplied; that is the application's behaviour, not the plugin's. The full policy is in [PRIVACY.md](./PRIVACY.md).

## Terms

The plugin is free to use under the [MIT License](./LICENSE), and the terms add no restriction to it. Check the edited text before you rely on it: a PASS verdict covers readability, not factual accuracy. The full terms are in [TERMS.md](./TERMS.md).
