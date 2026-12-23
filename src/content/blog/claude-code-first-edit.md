---
title: "18 Minutes Into a Claude Code Task, My Git Diff Was Still Empty"
description: "I stopped one Claude Code agent, rewrote the plan, and started another. The first edit landed in 3 minutes 37 seconds. Here’s what changed between runs."
publishedAt: 2026-12-24
tags: ["ai", "claude code", "workflow"]
---

I asked Claude Code to fill in missing fields in a set of database records. If someone had already entered a value, I wanted it left alone.

I split the work between two agents, as I described in [How I Run Claude Code as a Small Team](/blog/claude-code-small-team). The analyst read the code and wrote a plan. I expected the executor to pick up that plan, open the relevant files and start making changes.

Eleven minutes later, I ran `git diff`. It was empty. What had the analyst’s plan saved us?

## Where the first 18 minutes went

I’d made the plan harder to follow almost as soon as we started. The executor set up a working copy and searched the code. Four minutes into the run, I changed a requirement. I sent the revision in chat and left the old instructions in the plan. Anyone trying to work out which values to keep now had to read both.

Eight minutes in, the executor asked another agent for advice. By the time I checked the diff three minutes later, I was ready to see some code. I asked it to start editing.

Three minutes later, Claude Code asked for permission to run a script. The executor had written it in Python to change several files at once.

That gave me two things to review. First I’d have to read the script to understand what it was about to do. Then I’d have to check the changes it made. All I wanted was to see the proposed edits line by line.

I declined and stopped the run at **18 minutes 22 seconds**. The executor hadn’t changed a single file in the working copy. Some of that time was spent waiting for me to respond.

## What I changed before restarting

Asking the executor to “start editing” left an obvious question open. Which edit should it make first?

I put the revised requirements in `plan.md` and broke the work into two steps. For the first step, I spelled out which files to open and what to change. I also listed the files the executor could edit and the command to run the tests.

Then I updated `CLAUDE.md` and the agents’ instructions. I wanted the analyst to answer questions about the code and leave decisions about the data to me.

<figure>
<svg viewBox="0 0 360 224" width="100%" role="img" aria-labelledby="handoff-title" style="display:block;height:auto;max-width:30rem;margin:auto">
<title id="handoff-title">The analyst checks the code. I settle open questions and update the plan. The executor edits the first file and runs the tests.</title>
<g fill="var(--color-surface-soft)" stroke="var(--color-hairline-strong)">
<rect x="1" y="1" width="358" height="58" rx="6"/>
<rect x="1" y="83" width="358" height="58" rx="6"/>
<rect x="1" y="165" width="358" height="58" rx="6"/>
</g>
<g stroke="var(--color-ink)" fill="none" stroke-width="1.5">
<path d="M180 59v19m-5-5 5 5 5-5M180 141v19m-5-5 5 5 5-5"/>
</g>
<g text-anchor="middle" fill="var(--color-ink)" font-size="14">
<text x="180" y="24" font-weight="700">Analyst</text>
<text x="180" y="44">Find the code and the tests that cover it.</text>
<text x="180" y="106" font-weight="700">Me</text>
<text x="180" y="126">Decide what to keep and update the plan.</text>
<text x="180" y="188" font-weight="700">Executor</text>
<text x="180" y="208">Make the changes and run the tests.</text>
</g>
</svg>
</figure>

Before handing over the plan, the analyst had to check which functions called the code we were changing and list the tests that covered it. If there was any doubt about which values to keep, I had to settle it and update the plan.

I asked the executor to use Claude Code’s built-in `Edit` tool so I could review each change directly. If it opened a file and found that the code didn’t match the plan, I wanted it to stop and show me exactly where the two differed.

## The second run

I started a fresh executor in the same working copy. Less than two minutes in, it asked another agent for advice again.

A second opinion seemed useful once the executor got stuck. I wanted to give it a chance to work through an error on its own first. While the run was underway, I told it to ask for help only after two failed attempts to fix the same error.

The executor made its first edit at **3 minutes 37 seconds**. By **9 minutes 45 seconds**, all 122 tests in the plan had passed.

<figure>
<svg viewBox="0 0 360 255" width="100%" role="img" aria-labelledby="elapsed-title" style="display:block;height:auto;max-width:30rem;margin:auto">
<title id="elapsed-title">Elapsed time from each executor’s start. I stopped the first run at 18:22 with no edits. On the second run the first edit succeeded at 3:37, tests passed at 9:45 and the report arrived at 12:31.</title>
<g font-size="14" fill="var(--color-ink)" style="font-variant-numeric:tabular-nums">
<text x="4" y="17" font-weight="700">First run</text>
<text x="4" y="42">Stopped with no edits</text>
<text x="356" y="42" text-anchor="end">18:22</text>
<text x="4" y="94" font-weight="700">Second run</text>
<text x="4" y="119">First edit</text>
<text x="356" y="119" text-anchor="end">3:37</text>
<text x="4" y="161">122 tests passed</text>
<text x="356" y="161" text-anchor="end">9:45</text>
<text x="4" y="203">Final report</text>
<text x="356" y="203" text-anchor="end">12:31</text>
</g>
<path d="M4 55h352M4 132h352M4 174h352M4 216h352" stroke="var(--color-surface-soft)" stroke-width="10"/>
<path d="M4 55h323.3" stroke="var(--color-mute)" stroke-width="10"/>
<path d="M4 132h63.7M4 174h171.6M4 216h220.3" stroke="var(--color-ink)" stroke-width="10"/>
<g fill="var(--color-mute)" font-size="12" text-anchor="middle">
<text x="4" y="247" text-anchor="start">0</text>
<text x="92" y="247">5</text>
<text x="180" y="247">10</text>
<text x="268" y="247">15</text>
<text x="356" y="247" text-anchor="end">20 min</text>
</g>
</svg>
<figcaption>Each bar starts when I launched that executor. Times are in minutes and seconds.</figcaption>
</figure>

The executor made one more small change and reran the 22 tests for that part of the code. They all passed. The final report arrived at **12 minutes 31 seconds**, with changes across nine files. We still needed to check the database queries in the test environment.

The second executor inherited a working copy and a clearer plan. I’d also changed several rules at once. These two runs tell me when the first edit happened, but they can’t tell me how much time each rule saved.

## How I check a plan now

Before I hand a plan to an executor, I try to answer three questions from the plan alone.

1. Which file should I open first?
2. What should I change, and what should I leave alone?
3. Which test will tell me whether I got it right?

If I have to scroll back through the chat to answer the second question, I know exactly where to start. I update `plan.md`.

I still check `git diff` early. It gives me a chance to catch a misunderstanding while there’s only one edit to review. For this task, the question I cared about was whether the code would leave someone’s existing data alone. I could start looking for that in the first diff, even though I still had to verify the queries in the test environment.
