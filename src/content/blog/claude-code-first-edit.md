---
title: "18 Minutes Into a Claude Code Task, My Git Diff Was Still Empty"
description: "I stopped one Claude Code agent, rewrote the plan, and started another. The first edit landed in 3 minutes 37 seconds. Here’s what changed between runs."
publishedAt: 2026-12-24
tags: ["ai", "claude code", "workflow"]
---

I asked Claude Code to fill in missing fields in a set of database records. The tricky part was keeping the values people had already entered.

I split the work between two agents, as I described in [How I Run Claude Code as a Small Team](/blog/claude-code-small-team). The analyst read the code and wrote a plan. The executor had to make the changes and run the tests.

## Where the first 18 minutes went

The executor read the plan, set up a working copy and searched the code. Four minutes in, I sent a change to the requirements. The agent now had two places to look for instructions.

Eight minutes in, the executor asked another agent for advice. At eleven minutes, I checked `git diff`. It was empty. I asked the executor to start editing.

Three minutes later, Claude Code asked for permission to run a Python script the executor had written to change several files.

I wanted to review the proposed changes directly. With the script, I had to read the code that would make the edits, then check the result. I declined the request and stopped the run at **18 minutes 22 seconds**. The working copy was still clean. Part of that time went into waiting for my response.

## What I changed before restarting

I put the revised requirements into `plan.md` and gave the next executor a clear starting point. It had two steps to complete, a list of files it could change and a command to run the tests.

I also updated the instructions in `CLAUDE.md` and the agents’ own files. The main change was deciding who had to answer each question.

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

The analyst could mark a plan as ready once it had checked which functions called the code we were changing and listed the tests to run. Any decision that could change the result came back to me.

I told the executor to open the files for step one and use Claude Code’s built-in `Edit` tool. That way I could see each proposed change. If the code didn’t match the plan, the executor had to stop and tell me exactly where they differed.

## The second run

I started a fresh executor in the same working copy. It asked for advice within the first two minutes. While it was running, I told it to consult the other agent only after two failed attempts to fix the same error.

The first edit went through at **3 minutes 37 seconds**. By **9 minutes 45 seconds**, all 122 tests in the plan had passed.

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

## Lessons Learned

1. **Keep decisions in one place.** I sent the first executor a revision in a separate message. Now I update `plan.md` first so the agent can see exactly which fields to fill and which values to keep.
2. **Check the first step before handing over the plan.** I want to be able to name the file, describe the change and point to the test that checks it. If I can’t, the analyst still has work to do.
3. **Make edits easy to review.** With Claude Code’s `Edit` tool, I could review the proposed changes line by line. That saved me a separate review of the Python script.
4. **Track the first edit separately from the test results.** An empty diff prompted me to check what the executor was doing. The tests told me which parts worked. I still needed to verify the database queries before I could call the task done.
