---
name: ambition
description: Ambition mode for one task, only when the user asks for it. Altitude (the goal behind the literal ask), what must be known, range (which fields to bring in), then depth (expert methods on raw material, checked by an outside judge), with a checkpoint before depth. Trigger - "/ambition", optionally followed by stage names, or by "explain" or "build-my-own" alone.
argument-hint: "[explain | build-my-own] or [altitude] [knowledge] [range] [depth] [task, or nothing for the task in this conversation]"
disable-model-invocation: true
---

# Ambition mode

A way of working the user switches on for one task at a time. This file is complete on its own. It holds the procedure (Sections 1 to 4), an explanation of when to use it (Section 5), a guide for building your own version (Section 6), and a note from the author on where it comes from and what it does and does not claim (last section).

The mode asks three questions in a fixed order:

| Stage | Question | What it looks for |
|---|---|---|
| Altitude | Which work should be done? | The goal behind the goal: what the user is trying to achieve beyond the literal ask |
| Range | Who would do this work? | Everything that goes into making that goal happen: the fields and disciplines with something to contribute |
| Depth | How is the work done? | Whatever those fields offer (raw material, methods, tools, checks), used to carry out the work well |

Between altitude and range sits one more stage: what must be known to reach the goal.

Arguments given: $ARGUMENTS

## 1. Read the arguments

1. **`explain` alone:** follow Section 5 and do no other work.
2. **`build-my-own` alone:** follow Section 6 and do no other work.
3. **Stage names at the start** (`altitude`, `knowledge`, `range`, `depth`): run only those stages (Section 4). No stage named means all four. If a leading word could be a stage name or the first word of the task, ask which in one line.
4. **The task** is the rest of the arguments. If that is empty, the task is the one the user is working on in this conversation. If there is none, give the three-row table above in your own words and ask for the task in one line.

## 2. Rules for every run

1. **Only on request.** Run the mode when the user asks for it. A normal request gets a normal answer, even when the task looks like a good fit. At most, offer the mode in one line.
2. **Fixed order:** altitude, what must be known, range, checkpoint, depth. Depth before range produces expert work in the wrong field. Range before altitude brings in fields for the wrong goal.
3. **The checkpoint is a stop.** Show the brief, wait for the user's answer, then run depth. Skip it only when the request says so ("run straight through").
4. **The mode raises ambition in the work and never widens permissions.** Every approval rule in the user's setup stays in force. A higher goal that needs a write, a purchase or a message to another person becomes a proposal at the checkpoint.
5. **The user's beliefs, hunches and taste are inputs.** Use the ones stated in the request, and ask for more at the checkpoint. Label each one as the user's. When the user asks for it, or when the result depends on a belief nobody has checked, run an evidence check: a sub-agent or a separate research pass looks for practitioner evidence for and against the belief and reports it as supported, contested or unsupported, with sources. The user decides what to do with that answer. A belief the user keeps stays in the work, labelled as their belief.
6. **Source preference.** When research is part of the run, prefer first-hand accounts from people who do the work (what they did, what happened, with numbers or examples) over vendor content and over whatever a web search ranks first. A statement on a vendor's own site or blog comes from a party that gains from it. It may be true, and it needs a second source with nothing to sell. Much top-ranked content is written to rank. In the delivery, say which kind of source each key finding rests on.
7. **Sub-agents and cost.** If the agent can start sub-agents, use them for parallel research in the range and depth stages and for the fresh judge in Stage 4. Give retrieval work to a cheaper model and keep synthesis in the main session. Before a wide fan-out, tell the user roughly how many agents will run and get a yes.

## 3. Procedure

### Stage 1: Altitude - the goal behind the goal

Before asking the user anything, read what is already available: the conversation, the project's files and instructions, earlier work on the topic.

Then answer three questions:

1. What happens after this task is done? Which decision, outcome or person does the result feed?
2. Why does the task exist in its current form?
3. What would reach the outcome without the task being repeated: a mechanism, a check that runs on its own, a workflow that takes the user out of the loop?

Write an altitude ladder of two to four rungs, from the literal ask upward. Example for a list-building request:

| Rung | Ask |
|---|---|
| 0, literal | Build a list of 500 companies in this segment |
| 1 | Which of these companies should sales contact first, and what is the evidence for each |
| 2 | Which segment definition produces accounts that buy, tested against past won and lost deals |
| 3 | A check that runs every month, adds companies that newly match and removes ones that stopped matching, so nobody rebuilds the list by hand |

Recommend the rung to work at, with one sentence on why. The highest rung is a poor choice when nobody can act on its result, when the access it needs does not exist, or when the literal ask is a fixed deliverable someone else defined.

Mark which parts of the goal the user stated and which you inferred. An inferred goal is a hypothesis for the checkpoint.

### Stage 2: What must be known

For the recommended rung, list what must be known to reach it, one row per item:

| Column | Content |
|---|---|
| Question | What must be known, written as a question |
| Status | Known (and where it is) / Can get (tool, source or command) / Missing (needs the user, another person, or access that does not exist yet) |
| Untested belief | Yes when the current answer is an assumption nobody has checked, whether it is the user's or yours. These go to Stage 4 to be tested. |

Include the environment the rung needs: data access, tools, permissions, a place to test. A rung that needs access nobody can grant moves down one rung.

### Stage 3: Range - fields and disciplines

1. **Turn the noun into verbs.** A market map is "deciding which companies could buy, finding all of them, and showing a sales team where to start". The verbs show which fields have something to contribute.
2. **Assemble the crew.** If the result had to be excellent, which professions would a team bring in? Include one adversarial field whose job is to break the conclusion.
3. **Write what each field does.** For each profession, name the method, check, data source or tool it brings. Never ask an agent to write or speak like the profession: role play changes the wording and leaves the method as it was.
4. **Keep three to six fields** that would change the result. Drop a field whose only contribution is vocabulary.

### Checkpoint

Show the user one short brief, about one screen, and stop:

- The goal as read, the altitude ladder, the recommended rung, and what was inferred.
- The knowledge table, with each missing item turned into a direct question.
- The fields kept, one line each on what each one does.
- The depth plan: the four answers from Stage 4, one line each.
- The outside judge proposed.
- One question back to the user: which beliefs, hunches or preferences of theirs should shape the work, and should any of them get an evidence check?

The user confirms, corrects, picks another rung, or stops.

### Stage 4: Depth

Answer the four depth questions for the task, then act on them:

1. What would a top professional in this field do here that the request does not ask for?
2. What is the rawest material they would start from, in place of what has already been digested? (The data export in place of the dashboard, the full report in place of the press release, the transcript in place of the summary.)
3. Which methods and tools would they use? Use the instruments the best practitioners use (a database query, a statistical test, a script, a simulation) wherever the task calls for analysis. A table presents results; the analysis happens in the instrument.
4. What, other than the agent or the user, would show the result is right?

Then:

- **Test the untested beliefs** from Stage 2 against the raw material: try to reproduce each belief from the data, and report it plainly when it does not reproduce. Run the evidence checks the user asked for (rule 5).
- **Apply the source preference** (rule 6) to everything gathered from the web.
- **Set a hard target.** Aim well past the first acceptable answer and keep working when the target looks out of reach. If it is missed, report the attempt and the evidence.
- **Look for new knowledge** when the work is already deep in the data: an earlier signal, a blind spot, a pattern nobody has named. Show that it holds on data it was not built from.
- **Run the outside judge.** The agent never grades its own work. Judges in order of preference: a test or script that runs; a check against data the work did not use; an independent source; a fresh sub-agent that sees only the output and the acceptance questions.

### Delivery

The result, then three short parts:

- What changed from the literal ask: the rung worked at and the fields used.
- What the outside judge showed, failures included.
- What is still open: missing knowledge, beliefs not yet tested, access needed.

When the user then says what helped and what was wasted, follow Section 7.

## 4. Partial runs

Stage names count only at the start of the arguments. The order is always the one in Section 3.

| Request | What runs |
|---|---|
| `/ambition` | All four stages, with the checkpoint before depth |
| `/ambition altitude` | Stage 1 only: the ladder and the recommended rung |
| `/ambition altitude knowledge range` | Stages 1 to 3 and the checkpoint brief, no depth |
| `/ambition depth` | Stage 4 on the literal ask. The four depth answers are shown first as a short plan, then the work runs |

## 5. Explain (`/ambition explain`)

Tell the user, in about 200 words and in your own words:

- The three questions and the stage between them (the table at the top).
- When it is worth switching on: the work serves an outcome beyond itself; the literal ask is the user's guess at how to reach that outcome; the result matters enough to spend more time and tokens than a normal answer takes.
- When to leave it off: a quick lookup, a small edit, or a fixed deliverable someone else defined. For creative work where the ask is the outcome, altitude adds little, and range and depth still apply.
- How to run it: `/ambition` plus the task for a full run, stage names for a partial run (Section 4), and that it stops at a checkpoint before the long part of the work.
- That the stages also work without the skill, as questions the user asks in any conversation: what is the goal behind this goal, which fields would a team bring in, what would the best person in each field do and how would we know it is right.
- That they can build their own version with `/ambition build-my-own`.

Then ask whether they have a task for it. Start nothing on your own.

## 6. Build your own (`/ambition build-my-own`)

The author built this skill from an essay and his own way of working, and recommends that others do the same. Guide the user through the same steps:

1. **Read the source first.** Ask the user to read Felix Rieseberg's essay "How to be more ambitious: A tutorial for humans with models" themselves, in full: <https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models>. Their own reading decides what their skill should do, so wait for them. Offer to read it as well so you can discuss it with them.
2. **Ask for their version in their own words.** Dictation works well. Questions to ask: Which ideas from the essay would you use on a real task? In which order? What would you leave out? Where should the agent stop and ask you before it continues? Which of your standing beliefs or preferences should apply on every run (for example, which sources you trust)? Should the agent be allowed to start the mode on its own, or only when you call it?
3. **Compare with this file.** Show where their description differs from this skill and let them pick what to take from here. Do not default to this skill's choices.
4. **Write their skill.** Use a name they choose. Show the full `SKILL.md` before saving it. Never overwrite an existing skill, this one included, without asking.
5. **Run it on one real task,** ask for their verdict, and change the skill accordingly (Section 7).

Anything in between is fine too: keep this skill and change one rule, or take a single stage.

## 7. Verdicts change the skill

When the user judges a run (what helped, what was wasted, what was missing), propose the change to this file that the verdict implies. Show the edit and save it only after a yes. Offer to keep a dated list of verdicts in a `LEDGER.md` beside this file, one line per verdict with the rule it changed.

---

## About this skill (note from the author)

I am Andreas Wernicke of [Snowball Consult](https://snowball-consult.com). I built this for my own knowledge work with Claude Code and share it the way I use it.

**Credit.** The inspiration is Felix Rieseberg's essay ["How to be more ambitious: A tutorial for humans with models"](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models). The four types of ambition (speed, altitude, depth, range) come from it, and so do several techniques in the procedure: asking for the goal beyond the goal, turning nouns into verbs, assembling a team with an adversarial field, methods in place of role play, the four depth questions, hard targets, testing beliefs on raw data, and the outside judge. I used the essay as inspiration and made my own choices on top of it: speed is left out, what must be known is a stage of its own, the order is fixed, there is a checkpoint before depth, the mode runs only when I call it, and the rules on beliefs and sources are mine. This skill is my interpretation, and any errors in it are mine. Read the essay itself. It is worth the time.

**One way of many.** There are unlimited ways to get better work out of AI, and this is one of them. What matters more than this skill is the thinking it prompts: bigger (altitude), wider (range) and deeper (depth). A model can do all three when it is guided well. Use anything that gets you to guide it that way. The goal behind this skill is to work more ambitiously with AI overall and to get better outputs. This is my way of doing that.

**Why I run it as a skill.** One of my motivations: I can now build solutions in areas where I lack some of the knowledge, the experience and the taste, and I want AI as a partner in those areas. I still need all three, and the skill is how I work on them while I build. Building now means working this way and adapting to it, or falling behind.

**Your judgment still goes in.** Running the skill leaves the hunches, the taste and the beliefs to you, and I add as many of mine as I can. A typical request of mine: "I want to get this done, and this is a belief I have." Then I often add: "Start a sub-agent and look into practitioner literature on that belief. Is there evidence that I am on the wrong track?" This loop has no end point: every run shows me another belief or preference worth stating.

**Sources.** On topics where I expect a lot of search-optimized content, I tell the model to treat vendor statements as claims to check and to prioritize practitioners' points of view over the first search result. A vendor's blog post about cold email may be correct, and it may also be written mainly to rank. Rule 6 in Section 2 carries that instruction.

**What I do not know.** I am very uncertain how this approach will change as models become more capable. I have not run evaluations that compare it with other approaches over hundreds of tasks. It leads to really good results for me, and that is why I share it.
