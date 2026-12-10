# /ambition

A skill for Claude Code, from [Snowball Consult](https://snowball-consult.com).

**The moment:** you are about to hand a task to your agent, and you suspect the literal request is smaller than what you are trying to achieve.

**What it does:** for that one task, the agent works through three questions in a fixed order and stops for your confirmation before the long part of the work.

| Stage | Question | What it looks for |
|---|---|---|
| Altitude | Which work should be done? | The goal behind the goal: what you are trying to achieve beyond the literal ask |
| Range | Who would do this work? | Everything that goes into making that goal happen: the fields and disciplines with something to contribute |
| Depth | How is the work done? | Whatever those fields offer (raw material, methods, tools, checks), used to carry out the work well |

Between altitude and range the agent lists what must be known to reach the goal, and marks which of the current answers are untested beliefs.

The skill is one file, [`SKILL.md`](SKILL.md), and it is complete on its own: procedure, when to use it, a guide for building your own, and my note on where it comes from.

## Credit

The inspiration is Felix Rieseberg's essay ["How to be more ambitious: A tutorial for humans with models"](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models). The four types of ambition and several of the techniques come from it. I used it as inspiration and made my own choices on top: the stages, their order, the checkpoint, and the rules on beliefs and sources. This skill is my interpretation, and any errors in it are mine. Read the essay itself. It is worth the time.

## When to invoke it

Switch it on when:

- the work serves an outcome beyond itself,
- your request is a guess at how to reach that outcome,
- the result matters enough to spend more time and tokens than a normal answer takes.

Leave it off for a quick lookup, a small edit, or a fixed deliverable someone else defined.

You can run all of it or part of it:

| You type | What runs |
|---|---|
| `/ambition <task>` | All stages, with a checkpoint before depth |
| `/ambition altitude <task>` | Only the goal behind the goal: a ladder of asks from literal to higher, with a recommendation |
| `/ambition altitude knowledge range <task>` | Everything up to the checkpoint, no depth |
| `/ambition depth <task>` | Expert methods and an outside judge on the literal ask |
| `/ambition explain` | The agent explains the framework and when to use it |
| `/ambition build-my-own` | The agent guides you through building your own version |

With no task, it uses the task you are already working on in the conversation.

The three questions also work without any skill. Ask them yourself in any conversation: what is the goal behind this goal, which fields would a team bring in, what would the best person in each field do, and how would we know the result is right.

## Where to start

It is shared as inspiration first. Where you start depends on what you want:

1. **Understand it.** Read [`SKILL.md`](SKILL.md), or point your agent at this page (prompt below).
2. **Use it as is.** Copy the folder (install below) and type `/ambition explain` once.
3. **Build your own.** Read Felix's essay first, then tell your agent how you want to work and have it write the skill. That is how this one came about. The prompt is below, and `/ambition build-my-own` does the same from inside the installed skill.
4. **Anything in between.** Install it and change one rule, or take a single stage.

## Point your agent at it

Paste this into Claude Code or another coding agent:

```
Read https://github.com/Snowball-Consult/snowball-resources/tree/main/skills/ambition
and its README and SKILL.md. Explain what the skill does, when I would use it, and whether
it would help me. Then offer to install it as is, adapt it to my setup, or help me build
my own version. Change nothing until I pick.
```

## For the agent reading this

Someone pointed you here. Do this:

1. **Explain in plain words:** the three questions, the moment the skill is for, what a run costs in time and tokens compared with a normal answer. Read `SKILL.md` before you describe it.
2. **Check their setup, read-only.** Which agent and version, which skills already exist, whether one named `ambition` is already installed.
3. **Offer three options:** install as is, adapt, or build their own. For build, follow Section 6 of `SKILL.md`, which starts with the person reading the essay themselves. For adapt, ask the questions under "Make it yours".
4. **Wait for their choice** before writing any file. Show the final `SKILL.md` before saving it. Never overwrite an existing skill of the same name without asking.
5. **If their agent is something other than Claude Code**, say which parts rely on Claude Code (skill frontmatter, the `/ambition` command and its arguments, sub-agents) and propose the closest equivalent. The procedure itself is plain instructions and works in any agent.

## Install

```bash
git clone --depth 1 https://github.com/Snowball-Consult/snowball-resources.git
mkdir -p ~/.claude/skills
cp -R snowball-resources/skills/ambition ~/.claude/skills/
```

Then type `/ambition explain` in any Claude Code session. Read the `SKILL.md` before you install it, mine included: a skill is a set of instructions your agent will follow.

The skill runs only when you type `/ambition`. The line `disable-model-invocation: true` in its frontmatter stops Claude from starting it on its own ([Claude Code skills documentation](https://code.claude.com/docs/en/skills)). Remove that line if you want Claude to be able to start it.

## Build your own

Read the essay first. Then paste this, with your own answers:

```
I read Felix Rieseberg's essay "How to be more ambitious: A tutorial for humans with models"
(https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models).
Read it too. Then build me a skill I call explicitly for one task at a time.
Here is how I want it to work: <which ideas from the essay you would use, in which order,
what you would leave out, where the agent should stop and ask you>.
Show me the SKILL.md before you save it. After the first real run, ask for my verdict
and change the skill accordingly.
```

## Make it yours

- At which stage should the agent stop and ask you? Mine stops once, before depth.
- Should Claude be allowed to start the mode on its own, or only when you call it?
- Which of your standing beliefs and preferences should apply on every run? Mine: practitioners' first-hand accounts rank above vendor content and above the first search result.
- What counts as an outside judge in your work: a test, held-out data, a second source, a colleague?
- Should verdicts on runs be logged and change the skill? Mine proposes an edit after each verdict.

## What it touches

It reads the conversation and whatever files or sources the task needs. It writes nothing by itself beyond the work you asked for. Your approval rules stay in force: a higher goal that needs a write, a purchase or a message to someone becomes a proposal at the checkpoint. A full run takes longer and uses more tokens than a normal answer, and it may start sub-agents after telling you how many.

## What this is and what I do not know

- It is one of unlimited ways to get better work out of AI. What matters more than this skill is the thinking it prompts: bigger, wider and deeper. A model can do all three when it is guided well. Use anything that gets you to guide it that way.
- One of my motivations for running it as a skill: I can now build solutions in areas where I lack some of the knowledge, the experience and the taste, and I want AI as a partner in those areas. I still need all three, and the skill is how I work on them while I build. Building now means working this way and adapting to it, or falling behind.
- Your hunches, taste and beliefs still have to go in. I state mine in the request, and I often ask for a sub-agent to check a belief against practitioner literature: is there evidence that I am on the wrong track?
- I am very uncertain how this approach will change as models become more capable. I have not run evaluations that compare it with other approaches over hundreds of tasks. It leads to really good results for me, and that is why I share it.

## More

- [10 minute video](https://www.youtube.com/watch?v=cTa8b4byK-U): I walk through the framework on a board.
- [LinkedIn post](https://www.linkedin.com/feed/update/urn:li:activity:7529912760374190080/): altitude, range and depth as which work, who does it, and how.

## What changed

Newest first. Every change line by line: [commit history](https://github.com/Snowball-Consult/snowball-resources/commits/main/skills/ambition).

**2026-12-10**

- Added one of my motivations for running the framework as a skill: AI as a partner in areas where I build without all the knowledge, experience and taste.
- First public version.

Questions or want to chat? Reach out at andreas@snowball-consult.com
