# Privacy Policy

**Applies to:** the Editorial Recension plugin, as published in the `plugin/` folder of this repository
**Effective:** 22 December 2026
**Maintainer:** Alastair Zeved

## The short version

| Question | Answer |
|---|---|
| Does the plugin collect your data? | No. |
| Does the plugin send your data to the maintainer or any third party? | No. |
| Does the plugin save your text anywhere? | No. It writes no files and keeps nothing between sessions. |
| Does the plugin contain code that runs on your machine? | No. It is Markdown and JSON instructions only. |
| Who does process your text, then? | The AI agent you run the plugin in, and the model provider behind it, under their own terms. |

## What the plugin is

Editorial Recension is a set of instruction files: one skill, two agent definitions and six schema documents, plus the manifests that describe them. It contains no executable code, no hooks, no MCP or other servers, no analytics and no network calls. The repository's own checks refuse any of these if they are added to the `plugin/` folder.

Because the plugin has no code and no server, the maintainer has no way to receive, see or store anything you do with it.

## What data a session involves

When you invoke the skill, you give your agent:

| Data | Why it is asked for |
|---|---|
| A description of the target reader | So both agents edit toward one defined audience |
| The purpose of the text | So the evaluator can judge whether the edit achieves it |
| The source text | The text to be edited |
| Optionally, the sentence or paragraph before it | So edits join cleanly to the surrounding document |

You can supply the source text by pasting it, by giving a file path, by pointing to an earlier message, or by giving a public URL. If you give a file path, your agent reads that file. If you give a URL, your agent fetches that page. Both happen only because you asked, and only through the tools and permissions your agent already has.

## Where that data goes during a run

1. **Your agent** receives your answers and the source text as part of the conversation.
2. **The editor subagent** receives the confirmed intake answers, the source text and the schema files.
3. **The evaluator subagent** receives the intake answers, the original source text and the edited text, and afterwards the editor's trace of what it changed.
4. **You** receive the edited text, a summary of changes, the trace and the evaluator's verdict.

Both subagents are started by your agent, on the same service your agent already uses. On an agent that cannot start subagents, your agent performs both roles itself. Nothing is sent anywhere else.

## What is saved

The plugin saves nothing. It creates no files, logs, caches or databases, and it does not write the edited text to disk; the result is shown to you in the conversation.

What the application you run it in saves is outside the plugin's control. Agent applications commonly keep conversation history or session transcripts, and those would include the text you supplied and the edited result, the same as any other conversation in that application.

## Who governs the processing

Your text is processed by the model your agent uses. How long that provider retains it, whether it is used to improve their models, and where it is processed are set by the terms and privacy policy of that provider and of the agent application, together with your own account settings. This policy cannot change or override them. If the text you plan to edit is confidential, check those terms before you paste it.

## What the maintainer collects

Nothing through the plugin. Installing it from GitHub or from a plugin directory involves those platforms, which keep their own records under their own policies; the maintainer receives no information identifying who installed or used the plugin.

If you open an issue or a pull request on this repository, what you post there is public on GitHub.

## Children

The plugin is not directed at children and collects no data from anyone.

## Changes to this policy

Changes are made by commit to this file, so the full history is public. A change in how the plugin handles data, such as the addition of any code or network access, would be stated here before it is released.

## Questions

Open an issue at https://github.com/AlastairZeved/Editorial-Recension/issues. Do not include confidential text in an issue, since issues are public.
