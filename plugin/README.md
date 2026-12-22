# Editorial Recension

An agent plugin for editing prose down to the knowledge level of its reader. Two agents work in sequence, the Editor and the Evaluator, looping over your text until the Evaluator confirms that every test passes or until each has taken five turns, whichever comes first.

This folder is the whole plugin. The full documentation, with diagrams, install routes for each client and the design notes, is in the repository: https://github.com/AlastairZeved/Editorial-Recension

## Install

On Claude Code 2.1.275 or later:

```
/plugin install editorial-recension --marketplace AlastairZeved/Editorial-Recension
```

Install routes for other clients are in the repository's README.

## What is in this folder

| Path | What it is |
|---|---|
| `skills/editorial-recension/SKILL.md` | The skill: the three-question intake, the dispatch of the two agents, and the loop |
| `agents/editor.md` | The Editor, which rewrites the text through five named schemata, in phases |
| `agents/evaluator.md` | The Evaluator, which scores the text against measurable features before it reads the Editor's trace |
| `schemata/` | The five schemata (Barrier Bridge, Chain Repair, Compression Pass, Flow Weld, Ripple Read) and the scale rules |
| `plugin.json` | The Agent Plugins 1.0 manifest |
| `.claude-plugin/plugin.json` | The Claude Code manifest, generated from `plugin.json` |

## How to use

Invoke the skill and a three-question intake begins: who the target reader is, what the reader should be able to do or understand after reading, and what text is being edited. Answers that are too vague are not accepted; the agent helps refine them first.

The Editor then edits the text in phases and hands its work to the Evaluator. The Evaluator scores the edits before it reads the Editor's explanation, then confirms or rejects the claim that the editing is complete. They loop until all tests pass or five turns are spent.

- If each agent takes three turns with no reduction in test failures, the agent alerts you and asks before continuing.
- If each agent takes five turns and the text still fails, the best output and the fail points are presented.

## When to use

- Editing prose, essays, guides, documentation, or any writing with a reasoning chain
- Writing that bridges domains
- Any writing that must be followable by someone without the author's domain expertise

## When not to use

- Code comments, commit messages, quick responses
- Writing whose audience shares the author's domain expertise
- First drafts that have not been written yet: this is an editing loop, not a generation tool

## Requirements

The plugin dispatches isolated subagents. On a client that cannot deploy subagents, or that does not load the files in `agents/`, the skill falls back to building the two agents from its own instructions; check after install that both agents are available.

## Privacy

The plugin is Markdown and JSON instructions only: no code, no hooks, no servers, no analytics, no network calls. It collects nothing, sends nothing to the maintainer, and saves nothing. Your text is processed by the agent you run it in and by the two subagents that agent starts, under that application's and its model provider's own terms. Full policy: https://github.com/AlastairZeved/Editorial-Recension/blob/main/PRIVACY.md

## Terms

Free to use under the MIT License, with no added restrictions. Check the edited text before you rely on it: a PASS verdict covers readability, not factual accuracy. Full terms: https://github.com/AlastairZeved/Editorial-Recension/blob/main/TERMS.md

## License

MIT. See `LICENSE`.
