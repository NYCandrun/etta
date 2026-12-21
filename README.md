# Etta

Etta is an adaptive maths and physics tutor that runs inside Claude. It takes a learner from foundational algebra to university-level astrophysics, one concept at a time, over months of short sittings.

This repository holds the finished Etta plugin for Claude, the tutor skill inside it, and the packaged files for installing them.

## What Etta does

- **A full course.** 550 concepts in twelve subjects, each unlocked only when the ones it rests on are held: algebra, trigonometry, precalculus, single-variable calculus, multivariable calculus, linear algebra, differential equations, classical mechanics, electromagnetism, thermodynamics, quantum mechanics and astrophysics. There are also 43 projects.
- **Placement.** A short check finds where to start, and a learner can test out of a topic or a whole subject at any time.
- **Lessons pitched to the learner.** Claude teaches each concept from the learner's goal, interests and recorded mistakes. "I don't get it" gets a different explanation, not the same one again.
- **Honest quizzes.** Claude writes fresh questions each time. Nothing is marked until every answer is in, and no hints are given during a quiz, so the record shows what the learner knew on their own.
- **Spaced reviews.** What has been learned comes back for review on a schedule that stretches as it sticks and tightens when it slips.
- **Progress the learner can see.** Mastery, a daily plan sized to the minutes they have, XP, streaks, badges, charts and a dashboard.

## How it works

Two parts share the work:

- **Claude does the teaching:** explaining, writing questions, judging written answers and diagnosing mistakes.
- **A bundled engine does everything that must be exact.** It is a plain Python program (standard library only, with no network code) that grades objective answers and keeps mastery, the review schedule, what is unlocked, XP, and the learner's record. Claude asks the engine and relays what it says; it never works these out itself.

The learner's record can live in either of two places, or both kept in step:

- **A folder on their own device,** in plain files they can read, copy, back up or delete.
- **A private page in their Claude account,** so the same record can be used from a phone, the web and a computer.

## Use it

**The quickest way: open a Claude Code session in this repository and say hello.** The `CLAUDE.md` file starts the tutor; nothing needs installing.

To install it instead, use the files in the `downloads` folder. Whichever way you choose, "Code execution and file creation" must be on under Settings > Capabilities (newer layouts call it "Create and edit files").

**Cowork (the Claude desktop app).** Open Plugins in the sidebar, choose Add, then Upload plugin, and pick `downloads/etta-plugin.zip`. Turn it on and start a new session. Commands are typed as `/etta:today`, `/etta:setup` and so on.

**Claude Code.**

```
/plugin marketplace add NYCandrun/etta
/plugin install etta@etta-plugins
```

**A claude.ai chat.** From a browser on a computer, go to Customize > Skills, press +, then Create skill > Upload a skill, and pick `downloads/etta-tutor.skill`. If the form refuses the `.skill` ending, rename the file to end in `.zip`. This is the tutor on its own, without the `/etta:` commands: ask in plain words, for example "teach me calculus".

Then say what you want ("teach me calculus", "quiz me", "what should I study today?", "I already know trigonometry, can I skip ahead?"). The plugin's own guide, `etta/README.md`, lists the commands and says more about where your record is kept.

## What is in this repository

| Path | What it is |
|---|---|
| `CLAUDE.md` | Read by Claude at the start of a session here: starts the tutor and gives the context |
| `index.md` | Every folder and file, and what each is for |
| `etta/` | The plugin: the tutor skill, eight commands and two helper agents |
| `etta/skills/etta-tutor/` | The tutor skill: instructions, reference guides, the engine and the curriculum |
| `downloads/` | The packaged files for installing by upload |
| `.claude-plugin/marketplace.json` | Lets Claude Code install the plugin straight from this repository |

## Where things stand

- The engine passes its full test suite, about 2,500 tests, which is kept with the build tools and the curriculum sources in a separate development repository.
- The teaching was tested with simulated learners over many sittings, and a first round of fixes from that test is included here. Those fixes have not been tested again in full sittings.
- Keeping one record across devices has been run once against Claude's real artifact store, with a simulated learner.
- No real learner has used Etta yet, and it has not been tried in Cowork.
- This is version 1.0.0. If you use Etta in more than one place, update it everywhere: an older version cannot open a record saved by a newer one.

## License

No license has been chosen yet. Until one is added, the usual copyright rules apply: you may read this repository, but it does not give you the right to copy, change or redistribute it.
