# Playwright

<p align="center"><img src="docs/assets/playwright-hero-banner.png" alt="Playwright — performance-aware screenwriting" width="100%"></p>

> A screenwriting Skill for AI filmmaking, with natural dialogue and performance you can actually see and hear.

`v0.1.5` · Codex Skill · Source available · [简体中文](README.zh-CN.md)

Playwright turns a conversation about a story into a screenplay: scenes, dialogue, character behavior, and essential sound. It writes the small things that carry a relationship—a glance caught by someone else, an answer delivered while looking elsewhere, or a sentence that changes after it lands.

The default deliverable is an actual UTF-8 TXT file. The screenplay can guide a director, a performer, a video model, or a later [Framewright](https://github.com/jamesltr0701-cell/Framewright) compilation.

## Performance without a queue of gestures

A character can rub their chin, tighten their mouth, and look around within one hesitation. Listing those details should not turn them into three separate performance stages.

Playwright distinguishes what matters from when it happens. It preserves overlap, ongoing posture, meaningful cause and effect, and the relationship between a gesture and a line. Essential details can stay precise while incidental movement remains open.

From the first draft, Playwright develops physical behavior alongside dialogue. An activity can continue across several lines, and a change in grip, breath, or the listener's reaction can shape the speaker's next words.

Dialogue gets the same attention. A pause might come from remembering something, losing a word in anger, correcting a misunderstanding, or waiting for an answer. Playwright writes the actual fillers, repetitions, and unfinished phrases that fit the speaker and situation.

## Story and stakes

When developing or reviewing a full script, Playwright checks what the characters want, what stands in their way, and how each attempt changes what they can do next. Stakes can come from a promise, a relationship, or an opportunity. The level of pressure follows the story.

Actions, choices, lines, and their consequences give the audience something to see or hear as a relationship changes. A character's quick promise, for example, can make their later admission that they need help harder to say.

## What it helps write

- New scenes, expansions, rewrites, and reviews of existing screenplays.
- Observable expression, gaze, posture, interaction, and vocal delivery.
- Dialogue shaped by shared context, attention, and the listener's reaction.
- Story mechanisms and functional props that support the actual action.
- Relationship changes with visible dramatic support, plus duration estimates that account for performance.

It works as a co-writer. Established motivations, major plot points, and endings remain yours to decide. Reviews of locked scripts keep the original intact and place proposed changes in a separate candidate.

## Install and use

In Codex, ask the built-in installer:

```text
$skill-installer install the skill from https://github.com/jamesltr0701-cell/Playwright/tree/main/skill/playwright
```

Or copy the [`skill/playwright/`](skill/playwright/) folder into your project's `.agents/skills/playwright/`. See the [official skills documentation](https://developers.openai.com/codex/skills/) for local discovery and installation.

Then invoke it with `$playwright` and describe the task. For example:

```text
$playwright
Write a scene in which two colleagues celebrate a breakthrough.
One becomes uneasy when the other suggests keeping it secret.
Keep the dialogue conversational. Let expressions, gaze, and gestures
overlap naturally; make the important word-action relationships clear.
Deliver the screenplay as a TXT file.
```

For a review, provide the current draft and say what is locked. The instructions are written in Chinese; the screenplay follows your project's language.

This is the filmmaking Skill named Playwright, unrelated to the browser-testing framework of the same name.

## Working with Framewright

Playwright develops the writing and performance blueprint. Framewright takes approved creative decisions into shot planning and model-facing prompts. Their handoff uses readable language: actual dialogue, continuing states, overlapping or ordered action, essential reactions, and what remains undecided.

Playwright can be used on its own. It does not automatically launch Framewright, generate media, or edit a video project.

## Release and validation

The installable package contains four files: the entrypoint, UI metadata, and two focused references. Public examples are synthetic. Private production scripts and development conversations are excluded.

v0.1.5 passed the Skill format checks and matches the local installation. Development included three synthetic drafting and review examples that were self-reviewed. See the file hashes in [`release-manifest.json`](release-manifest.json) and the changes in the [v0.1.5 release notes](https://github.com/jamesltr0701-cell/Playwright/releases/tag/v0.1.5).

For the maintainer, the development Source remains in the Skill Playground project. This repository is its published release mirror; future releases are generated from a validated Source version.

## License and attribution

Original Playwright material is available under the [Apache License 2.0 with the Commons Clause License Condition v1.0](LICENSE), following Framewright's licensing scheme. This is **source available**. Keep the project attribution and applicable terms when redistributing the Skill; see [NOTICE](NOTICE).

Using Playwright to create a screenplay or film does not require Tairan Li to be credited in that work.
