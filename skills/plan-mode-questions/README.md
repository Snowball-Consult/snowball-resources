# /plan-mode-questions

A skill for Claude Code, from [Snowball Consult](https://snowball-consult.com).

**The moment:** the conversation has piled up open questions, some of them buried in long replies, and you want to answer them quickly.

**What it does:** collects every open decision and shows them in Claude Code's multiple-choice dialog, recommended option first. You stay in your current mode.

It is shared as inspiration first. A skill this small is cheap to build, and your own version carries your preferences. Where you start depends on where you are in your journey:

1. **New to this.** Point your agent at this page and let it explain.
2. **Want to use it.** Copy the folder (install below).
3. **Want your own.** Use the build prompt below, or let your agent adapt mine.

## Point your agent at it

Paste this into Claude Code or another coding agent:

```
Read https://github.com/Snowball-Consult/snowball-resources/tree/main/skills/plan-mode-questions
and its README and SKILL.md. Explain what the skill does and whether it would help me.
Then offer to install it as is, adapt it to my setup, or build my own version.
Change nothing until I pick.
```

## For the agent reading this

Someone pointed you here. Do this:

1. **Explain in plain words:** the moment it is for, what it does, what it touches on the machine. Read `SKILL.md` before you describe it.
2. **Check their setup, read-only.** Which agent and version, which skills already exist, whether one named `plan-mode-questions` is already installed.
3. **Offer three options:** install as is, adapt, or build their own from the build prompt. For adapt and build, ask the questions under "Make it yours".
4. **Wait for their choice** before writing any file. Show the final `SKILL.md` before saving it. Never overwrite an existing skill of the same name without asking.
5. **If their agent is something other than Claude Code**, say which parts rely on Claude Code (the multiple-choice question tool, skill frontmatter) and propose the closest equivalent.

## How it came about

I like the questions plan mode asks, and I wanted them in any conversation. Until then I dictated my answers to long replies, question by question.

The dialog is built into Claude Code (the AskUserQuestion tool), and Claude can use it outside plan mode. The skill adds a command that calls for it on demand, plus rules for what deserves a question.

## What it contains

One short `SKILL.md` with three steps:

1. Collect the open decisions. Look up whatever can be looked up, so only real decisions reach you.
2. Ask, with the recommendation first and the consequence of each option spelled out.
3. Close with a one-line list of what was decided. An unanswered question stays open.

## What it touches

It reads the conversation, plus files or docs when they can answer a question. After you answer, Claude continues the work you had already asked for.

## Install

```bash
git clone --depth 1 https://github.com/Snowball-Consult/snowball-resources.git
mkdir -p ~/.claude/skills
cp -R snowball-resources/skills/plan-mode-questions ~/.claude/skills/
```

Then type `/plan-mode-questions` in any Claude Code session, optionally followed by a topic. Read the `SKILL.md` before you install it, mine included: a skill is a set of instructions your agent will follow.

## Build your own

```
Build me a /plan-mode-questions skill. It collects every decision still open in this conversation
and asks me with the multiple-choice question dialog, without entering plan mode.
Recommended option first, each option says what happens if I pick it.
Look up anything you can find out yourself. Never decide an unanswered question for me.
```

## Make it yours

- Should it recommend an option, or stay neutral?
- All questions at once, or the most important first?
- Should decisions be logged somewhere, for example in a decisions file?

## Related

This skill is also part of [Three Quality-of-Life Skills](../quality-of-life/), together with `/catch-me-up` and `/exit-wrap`.

Questions or want to chat? Reach out at andreas@snowball-consult.com
