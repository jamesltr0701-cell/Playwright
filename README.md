# Playwright

<p align="center"><img src="docs/assets/playwright-hero-banner.png" alt="Playwright — Screenwriting" width="100%"></p>

[Wright Family](https://github.com/jamesltr0701-cell/Wright-Family)　·　[简体中文](README.zh-CN.md)

> A screenwriting Skill for AI filmmaking, with natural dialogue and performance you can actually see and hear.

## Try a scene

```text
$playwright Write the check-out scene. The clerk recognizes the number and carries on folding a towel. Let the guest notice. No explanatory dialogue.
```

`v1.2.0` · Codex Skill · Source available

Playwright helps develop a premise, compare rewrites, review a draft, and write a conventional screenplay or a detailed script for AI filmmaking. It writes the small things that carry a relationship—a glance caught by someone else, an answer delivered while looking elsewhere, or a sentence that changes after it lands.

The default deliverable is an actual UTF-8 TXT file. The screenplay can guide a director, a performer, a video model, or a later [Framewright](https://github.com/jamesltr0701-cell/Framewright) compilation.

## Performance without a queue of gestures

A character can rub their chin, tighten their mouth, and look around within one hesitation. Listing those details should not turn them into three separate performance stages.

Playwright distinguishes what matters from when it happens. It preserves overlap, ongoing posture, meaningful cause and effect, and the relationship between a gesture and a line. Essential details can stay precise while incidental movement remains open.

From the first draft, Playwright develops physical behavior alongside dialogue. An activity can continue across several lines, and a change in grip, breath, or the listener's reaction can shape the speaker's next words.

Dialogue gets the same attention. A pause might come from remembering something, losing a word in anger, correcting a misunderstanding, or waiting for an answer. Playwright writes the actual fillers, repetitions, and unfinished phrases that fit the speaker and situation.

## Story and stakes

When developing or reviewing a full script, Playwright checks what the characters want, what stands in their way, and how each attempt changes what they can do next. Stakes can come from a promise, a relationship, or an opportunity. The level of pressure follows the story.

Actions, choices, lines, and their consequences give the audience something to see or hear as a relationship changes. A character's quick promise, for example, can make their later admission that they need help harder to say.

## Reading the whole screenplay

A father rings his bicycle bell twice before turning a corner. His daughter rings twice behind him. One day her bell breaks. Later, we hear her test it at the repair stand. That single sound changes how we read the next corner. She can answer him now. Instead, she rides past and gives the signal herself.

Playwright traces recurring actions and sounds across scenes. It checks what the audience has learned to expect, what a missing cue means, and which beat a shorter cut still needs. When the production calls for it, a brief sound note distinguishes what viewers hear from what to capture or add in post.

## What it helps write

- New scenes, expansions, rewrites, and reviews of existing screenplays.
- Observable expression, gaze, posture, interaction, and vocal delivery.
- Dialogue shaped by shared context, attention, and the listener's reaction.
- Story mechanisms and functional props that support the actual action.
- Relationship changes with visible dramatic support, plus duration estimates that account for performance.

It works as a co-writer. Established motivations, major plot points, and endings remain yours to decide. Reviews of locked scripts keep the original intact and place proposed changes in a separate candidate.

## Install and use

Use the built-in installer in Codex with this request.

```text
$skill-installer install the skill from https://github.com/jamesltr0701-cell/Playwright/tree/main/skill/playwright
```

Or copy the [`skill/playwright/`](skill/playwright/) folder into your project's `.agents/skills/playwright/`. See the [official skills documentation](https://developers.openai.com/codex/skills/) for local discovery and installation.

Try a scene with `$playwright`.

```text
$playwright
Write a scene in which two colleagues celebrate a breakthrough.
One becomes uneasy when the other suggests keeping it secret.
Keep the dialogue conversational. Let expressions, gaze, and gestures
overlap naturally. Make the important word-action relationships clear.
Deliver the screenplay as a TXT file.
```

For a review, provide the current draft and say what is locked. The instructions are in Chinese. The screenplay follows your project's language.

An optional local writing profile can inform creative choices. Playwright looks for it at `$CODEX_HOME/playwright/taste.md`, defaulting to `~/.codex/playwright/taste.md`. It uses your current brief and locked decisions first. The profile lives outside the Skill package.

This is the filmmaking Skill named Playwright, unrelated to the browser-testing framework of the same name.

## Revising after a location scout

A father notices his daughter and clears the coat from the next seat. In the new location they can see each other as soon as she walks in. If he waits that long to offer her the seat, will viewers think he’s angry?

Playwright can try staging that preserves the original intention and explore what the new blocking might add. A suggestion can become a sample passage. Approved script changes go into a new version. After several rounds, you get a continuous screenplay with open alternatives kept outside the story.

## Working with Framewright

Playwright develops the writing and performance blueprint. Framewright takes approved creative decisions into shot planning and model-facing prompts. The handoff describes dialogue, ongoing actions, essential reactions, timing, and open decisions in plain language.

A sound can give away a scene before the picture does. If an announcement starts over the previous shot, Playwright checks whether viewers learn the news too early, even when the character cannot hear it. For a local rewrite, it flags which later reactions need another look and which can stay.

The father waves instead of ringing his bell. Does the director still want us to hear his daughter’s bell before we see her? Playwright checks the original direction and carries forward any editing choices that still fit. If the director now wants to hide her arrival, it checks which sounds might give her away.

Playwright can be used on its own. It does not automatically launch Framewright, generate media, or edit a video project.

## Release and validation

The eight-file Skill includes an entrypoint, UI metadata, and six writing references with original examples. Development included an anonymous comparison of two drafts, a separate comedy exercise, and a follow-up writing trial. These exercises evaluated scripts on the page. Running times are estimates.

Written trials for v1.2.0 covered changes in blocking, the scope of approval, visual and sound cues, and delivery of a complete revised draft. These trials did not measure video quality or production time.

The public package comes from the validated source tag. See the [file checksums](release-manifest.json) and [v1.2.0 release notes](https://github.com/jamesltr0701-cell/Playwright/releases/tag/v1.2.0).

## License and attribution

Original Playwright material is available under the [Apache License 2.0 with the Commons Clause License Condition v1.0](LICENSE), following Framewright's licensing scheme. This is **source available**. Keep the project attribution and applicable terms when redistributing the Skill. See [NOTICE](NOTICE).

Using Playwright to create a screenplay or film does not require Tairan Li to be credited in that work.
