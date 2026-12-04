# Prompts worth copying

Swap in the real paths, skills, and done checks. Informal wording works.

## Understand

- `/dstack-mode read <thread>. restate the underlying issue in your own words, in plain english.`
- `/sharpen <the prompt you're about to send>`
- `/reframe <what you're building, in your own words>`
- `/dstack-mode investigate why <symptom>. give me what we know, what data you used, and your best hypotheses. don't change any code yet.`
- `use /how to understand <subsystem>. then use /why to find out why it broke recently.`
- `/recall my work on <topic> from last week, then read <issue>.`
- `/teach me why you implemented it this way and not <other way>. what did you trade off?`
- `/dstack-mode take over this branch. read the decision log, find what's done, and continue. don't redo finished work.`

## Build

- Bug: `/dstack-mode <symptom>. repro first, then fix and verify.`
- Bug in an app: `/dstack-mode repro this with /verify-<app>. if it repros on main, fix it and show me a video as proof.`
- Property tests rarely reach: `/create-formal-verification-skill`. After merges or refactors in that code: `/maintain-formal-verification-skill`.
- Show how a system moves between states, checked by a TLA+ model: `/statechart what the user sees when they <action>`. First run can install TLC with mise, or set `TLA2TOOLS`.
- Bug with a cheap test: `/dstack-mode repro <bug> first. if there's a cheap test path, /tdd it. then fix and rerun.`
- Feature: `/dstack-mode add <behavior>. <current output> stays byte-identical. verify both.`
- Refactor: `/dstack-mode move <code> into one module, zero behavior change. record the current output first and prove it's unchanged after.`

## Design and plan

- `/dstack-mode prototype a few options for <feature>. take screenshots or videos for me to compare.`
- `/dstack-mode we need <feature>. /architect it first, and answer open questions with prototypes. let me review before proceeding.`
- `/dstack-mode write a tutorial for how i would use <new package> first. then /teach me why it beats the current one.`
- `ask /arena for a second opinion on this thread and our approach.`

## Review and ship

- `/interrogate the whole branch, but skeptically. don't change anything yet. no nitpicks unless it's a real bug or regression.` Read the Dropped list too.
- `/no-prose <dir or repo>` audits agent-facing markdown, encodes enforceable rules in code and lints, and prunes the rest by blinded ablation.
- `/create-formal-verification-skill prove <property> holds in <module>, even when <steps> interleave or retry.` After merges or refactors in that code: `/maintain-formal-verification-skill`.
- `/statechart what the user sees when they <action>`. The report gives the shortest path to each state that breaks a rule.
- `/swarm check every package under <dir> against its check script. one worker per package. one report.`
- `/dstack-mode open the pr. small ordered commits, evidence in the description.`
- `/dstack-mode babysit this pr. get it green.` For status only: `/dstack-mode check on pr <number>. anything outstanding?`

## Away and back

- `/dstack-mode im going to bed. <goal>. done means <checks>. keep a decision log. don't ask me before committing. if you're truly stuck after a few hours, stop and write up why.`
- `/ketchup` catches you up on this chat since your last message and lists every call that waits on you.
- `/ketchup-video` is the same catch-up as a short subtitled video of slides, with the waiting calls as text under it.
- `/reflect capture what we learned so the next run doesn't repeat it.` Approve only edits that change a future decision.
- `/bro` restates the last reply in plain words.
