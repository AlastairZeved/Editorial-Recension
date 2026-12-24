# Editorial Recension _(Editorial-Recension)_

[![Standard Readme](https://img.shields.io/badge/standard--readme-fde047.svg)](https://github.com/RichardLitt/standard-readme)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)
[![Agent Plugins 1.0.0](https://img.shields.io/badge/Agent%20Plugins-1.0.0-059669.svg)](https://github.com/agentplugins/agent-plugins-spec)
[![Showcase](https://img.shields.io/badge/showcase-2%3A21-d96c3f.svg)](https://github.com/AlastairZeved/Editorial-Recension/releases/tag/v6-showcase)

A two-agent editing loop that rewrites prose until readers without the author's expertise can follow it.

<p align="center">
<video src="https://github.com/user-attachments/assets/5faf8217-02eb-473a-bcc3-64ab35563ca7" controls preload="metadata"></video>
</p>

<p align="center"><sub>2:21 — the two agents, the loop, and a full recension pass &nbsp;&middot;&nbsp; press play (GitHub starts the player muted — unmute for the narration)</sub></p>

---

## Table of Contents

- [At a Glance](#at-a-glance)
- [Verdicts](#verdicts)
- [Purpose](#purpose)
- [Mechanism](#mechanism)
  - [The five schemata](#the-five-schemata)
  - [Circuit breakers](#circuit-breakers)
- [Notes of Interest](#notes-of-interest)
- [AI-agent value-add](#ai-agent-value-add)
- [Use it for](#use-it-for)
- [Install](#install)
  - [Keeping the manifests in sync](#keeping-the-manifests-in-sync)
- [How to Use](#how-to-use)
- [Privacy](#privacy)
- [Maintainers](#maintainers)
- [Contributing](#contributing)
- [License](#license)

---

<img src="docs/media/band-slate.svg" alt="" width="100%">

<p><img src="docs/icons/icon-intake.svg" width="18" height="18" alt=""> <sub>00 &middot; AT A GLANCE</sub></p>

## At a Glance

An agent plugin built for editing prose down to the knowledge level of the reader by deploying two agents that work in sequence, the Editor and the Evaluator, on a loop of your text until the Evaluator confirms all tests pass (or until each has taken 5 turns, whichever comes first).

> [!IMPORTANT]
> **Important Caveat:** This was built as a Claude Code plugin and includes the deployment of isolated subagents. If your agent does not have subagent deployment as a capability (or does not ingest subagent files from Agent Plugins 1.0.0 standard repos natively), the plugin will not work as intended. After install, verify that the subagent files were received and are deployable. If they weren't, ask your agent to build the subagents from `SKILL.md`, which contains all the relevant information they need to function.

<img src="docs/media/agent-cards.svg" alt="Two slate plates side by side, matching the film's title cards: EDITOR in ember, rewrites the text through five schemata, in phases; EVALUATOR in verdict green, scores the result against measurable features, blind. Beneath them the line: they loop until the evaluator confirms the termination condition." width="100%">

---

<p><img src="docs/icons/icon-pass.svg" width="18" height="18" alt=""> <sub>01 &middot; VERDICTS</sub></p>

## Verdicts

Three verdicts, one meaning each:

| Verdict | Mark | What it means |
|---|---|---|
| **PASS** | <img src="docs/icons/icon-pass.svg" width="30" height="30" alt=""> &nbsp; green `#2e9e6b` | Every feature meets its target, no trace discrepancies, and the termination condition survives an independent clean read. Only the Evaluator can say it. |
| **FAIL** | <img src="docs/icons/icon-fail.svg" width="30" height="30" alt=""> &nbsp; red `#c4453a` | One or more features are below target, or the Editor's trace does not match what the text shows. Named, located, not softened; the loop continues. |
| **Needs Revision** | <img src="docs/icons/icon-needs-revision.svg" width="30" height="30" alt=""> &nbsp; gold `#e8b84b` | The FAIL state as the Editor receives it — located feedback, re-enter at the failing phase — and the best-effort output after five cycles, where remaining failures are named and left open. |

---

<p><img src="docs/icons/icon-loop.svg" width="18" height="18" alt=""> <sub>02 &middot; PURPOSE</sub></p>

## Purpose

Edit prose down to the reader's actual knowledge level, measured — not vibes-edited.

Ordinary single-pass editing optimizes for "reads well to someone who already understands it." A cleaner, tighter edit can leave every barrier intact: ungrounded terms, reasoning implied rather than derived, and a reader who silently disengages mid-text. The standard here is the defined reader, not the prose.

---

<p><img src="docs/icons/icon-dispatch.svg" width="18" height="18" alt=""> <sub>03 &middot; MECHANISM</sub></p>

## Mechanism

A three-question intake (target reader; what they can do or understand after; what text) that refuses vague answers — the agent will push back if you say "general audience." Then two subagents run sequentially:

| Agent | Role | Authority |
|---|---|---|
| **Editor** | Runs five named schemata across four phases over the text, editing as it goes | Rewrites the text; proposes termination |
| **Evaluator** | Scores the edits against measurable features *before* reading the Editor's explanation of what it did, then verifies the trace against its scores | Confirms or rejects the claim that editing is complete |

Blind evaluation is the whole point: it makes the verifier independent of the maker's self-report.

<img src="docs/media/loop-cycle.svg" alt="A cycle diagram on dark slate: an EDITOR plate on the left and an EVALUATOR plate on the right, joined by an upper wire labelled 'edited text + schema trace' running right with an arrowhead, and a lower wire labelled 'located feedback — re-enter at the failing phase' running back left in ember with an arrowhead. Below, five numbered cycle boxes, the fifth outlined in FAIL red, with the captions: no schema grades its own work — the loop is the review; five cycles maximum, best output with remaining failures named." width="100%">

<p align="center"><sub>on FAIL the output returns to the Editor, which re-enters at the phase where the failures were found</sub></p>

### The five schemata

| Phase | Schema | What it does |
|---|---|---|
| 1 | <img src="docs/icons/icon-barrier-bridge.svg" width="20" height="20" alt=""> **Barrier Bridge** | Finds where the reader's knowledge ends and the author's assumptions begin; grounds terms in experience, not definitions. |
| 1 | <img src="docs/icons/icon-chain-repair.svg" width="20" height="20" alt=""> **Chain Repair** | Rebuilds reasoning that was asserted rather than derived, so each step follows from the last. |
| 2 | <img src="docs/icons/icon-compression-pass.svg" width="20" height="20" alt=""> **Compression Pass** | Removes words that don't earn their place — without stripping weight-bearing bridges. |
| 3 | <img src="docs/icons/icon-flow-weld.svg" width="20" height="20" alt=""> **Flow Weld** | Checks bidirectional flow at every edit point and removes the seams edits leave behind. |
| 4 | <img src="docs/icons/icon-ripple-read.svg" width="20" height="20" alt=""> **Ripple Read** | Reads the whole document across five ledgers (flow, coherence, rhythm, reasoning arc, audience) and owns the termination decision. |

Order and authority boundaries are formal, not preferences: [`plugin/schemata/scale-rules.md`](./plugin/schemata/scale-rules.md).

### Circuit breakers

The two agents loop until all tests pass, or 5 turns each. Two circuit breakers keep the loop honest:

| Limit | Behavior |
|---|---|
| **3 turns, no reduction in failures** | The agent alerts you and asks before continuing. |
| **5 turns, still failing** | The loop stops and presents the best output and the fail points. |

---

<img src="docs/media/band-slate.svg" alt="" width="100%">

<p><img src="docs/icons/icon-ledger.svg" width="18" height="18" alt=""> <sub>04 &middot; NOTES OF INTEREST</sub></p>

## Notes of Interest

- **No code, no hooks, no network, no files written** — the edited text is shown in the conversation. See [Privacy](#privacy) and [`PRIVACY.md`](./PRIVACY.md).
- **Subagent dependency is a real portability limit.** Codex, Cursor, and Hermes paths are documented, but several are unexercised since the 2026-12-22 move into `plugin/`.
- **Manifest drift is a build failure.** `plugin/plugin.json` is the single source of truth; CI checks that every generated client manifest matches it.
- **Design is not invented here.** The documentation's palette, grain, vignette, and icon family come from the showcase film; see [`docs/design-notes.md`](./docs/design-notes.md) and [`docs/icons.md`](./docs/icons.md).

| Verification | What was checked | When |
|---|---|---|
| Client routes | Claude Code, Codex CLI, GitHub Copilot CLI, VS Code, Cursor, Hermes Agent against vendor docs (recorded in issue #17) | 2026-09-14 |
| Hermes Agent | Docs plus a live end-to-end run; skill registered, `agents/` not ingested natively | 2026-09-18 |
| After the `plugin/` move | Only the Claude Code route was re-run; the Hermes, Cursor, and Codex commands follow from the manifests now pointing at `./plugin` and were not exercised on their clients | 2026-12-22 |

---

<p><img src="docs/icons/icon-trace.svg" width="18" height="18" alt=""> <sub>05 &middot; AI-AGENT VALUE-ADD</sub></p>

## AI-agent value-add

A concrete, working example of the maker/checker split with a measurable termination condition — rare even in agent-framework circles, where the loop usually ends "when the model says it looks good."

| Technique | What it replaces |
|---|---|
| **Blind evaluation** — score first, read the trace second | Confirmation bias from checking a draft against its own explanation |
| **Measured termination condition** — every feature at target, no trace discrepancies | "It reads well enough" |
| **Partitioned authority** — neither agent grades its own work | Self-certifying single-pass editing |

The blind evaluation step is the transferable technique, not the prose domain.

---

<p><img src="docs/icons/icon-barrier-bridge.svg" width="18" height="18" alt=""> <sub>06 &middot; USE IT FOR</sub></p>

## Use it for

**Good fits:**

- Essays, guides, docs, and cross-domain explainers
- Writing that bridges domains where the author has expertise the reader does not
- Any prose that must be followable by someone without the author's domain expertise
- A passage you need to "tighten up" or "make this land" for a specific reader

**Not for:**

- Code comments, commit messages, quick responses
- Writing where the audience shares the author's domain expertise and jargon is appropriate
- First drafts that haven't been written yet (this is an editing loop, not a generation tool)

---

<img src="docs/media/band-slate.svg" alt="" width="100%">

<p><img src="docs/icons/icon-standard.svg" width="18" height="18" alt=""> <sub>07 &middot; INSTALL</sub></p>

## Install

The plugin is the [`plugin/`](./plugin) folder — `plugin.json` plus `skills/`, `agents/`, and `schemata/` — and nothing else in the repository is installed. Every client gets a small manifest that points at that folder, so no plugin content is duplicated anywhere. The folder stands alone because plugin directories accept only Markdown, JSON, and small images; the documentation media, tests, and tooling stay outside it.

| Client | Install | Manifest it reads |
|---|---|---|
| **Claude Code** | `/plugin marketplace add AlastairZeved/Editorial-Recension` then `/plugin install editorial-recension@editorial-recension` | `.claude-plugin/marketplace.json` |
| **Codex CLI** | `codex plugin marketplace add AlastairZeved/Editorial-Recension`, then install Editorial Recension from the Plugins Directory | `.agents/plugins/marketplace.json` |
| **GitHub Copilot CLI** | `copilot plugin marketplace add AlastairZeved/Editorial-Recension` then `copilot plugin install editorial-recension@editorial-recension` | `.github/plugin/marketplace.json` |
| **VS Code** | Command Palette → *Chat: Install Plugin From Source* → the repository URL, or register the repository in `chat.plugins.marketplaces` and install from `@agentPlugins` in the Extensions view | `.claude-plugin/marketplace.json` |
| **Cursor** | Clone, then *Customize* in the sidebar → Editorial Recension → *Install*. For development, symlink the clone's `plugin/` folder into `~/.cursor/plugins/local/` as `editorial-recension`. Cursor loads Agent Plugins packages unchanged, so no Cursor manifest ships here | `plugin/plugin.json` |
| **Hermes Agent** | `hermes plugins install AlastairZeved/Editorial-Recension/plugin --enable` (repeat with `hermes --profile <name> … --enable` per profile) | `plugin/plugin.json` |
| **Anything else** | Clone the repository and copy or link its `plugin/` folder into the agent's skill/plugin directory; anything that reads `SKILL.md` picks up `skills/editorial-recension/SKILL.md` inside it | `plugin/plugin.json` |

Google Antigravity is not a supported route: its workspace wrapper depended on a symlink to `skills/` that zip archives and plugin uploaders either reject or follow into a duplicate skill, so the wrapper was removed. For the verification status of each route, see [Notes of Interest](#notes-of-interest).

### Keeping the manifests in sync

`plugin/plugin.json` is the single source of truth for name, version, description, author, repository, and license. Every client manifest is generated from it:

```sh
python3 scripts/sync_manifests.py --write   # rewrite the client manifests from plugin.json
python3 scripts/sync_manifests.py           # drift check + structural validation, no writes
```

Bump the version in `plugin/plugin.json` only. CI runs the same script on every push and pull request — tree surface, drift, and per-harness fields — re-runs `--write` and fails if that changes anything, tracked or untracked, and runs `claude plugin validate . --strict`. The same script holds `plugin/` to a plugin directory's submission limits: Markdown, JSON, and PNG only, no file over 256 KiB, no symlinks.

---

<p><img src="docs/icons/icon-dispatch.svg" width="18" height="18" alt=""> <sub>08 &middot; HOW TO USE</sub></p>

## How to Use

1. **Invoke the skill.** A three-question intake begins: who the target reader is, what the reader should be able to do or understand after reading, and what text is being edited. If the answers are too vague, the agent will not accept them and will help refine the scope.
2. **Confirm the editorial context.** Valid answers are formatted into a context block for you to confirm before any agent is dispatched.
3. **Let the Editor and Evaluator run.** The **Editor** runs the five schemata in phases over your text and hands the edits and its trace to the **Evaluator**, which scores the text independently before reading that trace and confirms or rejects the Editor's claim that editing is complete.
4. **Review the result.** One after the other they loop until all tests pass (or until five turns are spent), and the edited text is presented to you along with what changed, the editorial trace, and the evaluator's verdict.

| Output | Contents |
|---|---|
| **Edited Text** | The final version |
| **What Changed** | Which schemata fired, major rewrites, bridges added |
| **Editorial Trace** | Condensed: schema, location, finding, action taken |
| **Evaluator Verdict** | PASS with a feature summary, or best-effort with remaining issues |

---

<p><img src="docs/icons/icon-grain.svg" width="18" height="18" alt=""> <sub>09 &middot; PRIVACY</sub></p>

## Privacy

The plugin is Markdown and JSON instructions only: no code, no hooks, no servers, no analytics, no network calls.

| Question | Answer |
|---|---|
| What does the plugin collect or send to the maintainer? | Nothing |
| What does the plugin save? | Nothing. It writes no files; the edited text is shown in the conversation |
| Where does your text go? | To the agent you run it in, and to the editor and evaluator subagents that agent starts on the same service |
| Who governs how it is processed and retained? | Your agent application and its model provider, under their own terms |

Your agent may keep conversation history that includes the text you supplied; that is the application's behaviour, not the plugin's. The full policy is in [`PRIVACY.md`](./PRIVACY.md).

---

<p><img src="docs/icons/icon-pass.svg" width="18" height="18" alt=""> <sub>10 &middot; MAINTAINERS</sub></p>

## Maintainers

[@AlastairZeved](https://github.com/AlastairZeved)

<p><img src="docs/icons/icon-dispatch.svg" width="18" height="18" alt=""> <sub>11 &middot; CONTRIBUTING</sub></p>

## Contributing

Questions and bug reports go to [GitHub issues](https://github.com/AlastairZeved/Editorial-Recension/issues). PRs are accepted — there is no CONTRIBUTING file or Code of Conduct in the repository yet.

| Rule | Detail |
|---|---|
| **Open an issue first** | Describe the problem before a large change. |
| **Keep the vocabulary** | Terminology stays consistent with the schemata and agents — Barrier Bridge, Chain Repair, Compression Pass, Flow Weld, Ripple Read, and the feature set are the project's vocabulary. |
| **Keep the evidence live** | If you change behavior, add or update the corresponding evidence in `tests/` so the worked case keeps demonstrating the full loop. |
| **Keep the packaging layers in sync** | `plugin/plugin.json` is the single source of truth; run `python3 scripts/sync_manifests.py --write` when identity fields change and do not edit generated manifests by hand. |

<p><img src="docs/icons/icon-pass.svg" width="18" height="18" alt=""> <sub>12 &middot; LICENSE</sub></p>

## License

MIT. See [`LICENSE`](./LICENSE).
