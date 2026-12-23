---
title: "The Request Failed. The Ticket Was Already Created."
description: "A workflow engine created a ticket, then our API failed to read its number. Here’s how I changed the form, the API, and the retry logic so one submission could find its way back to the same ticket."
publishedAt: 2026-12-24
tags: ["system design", "idempotency", "frontend", "Go"]
---

A sales rep could submit a request for a site visit, get an error, and end up with two tickets after trying again.

The second click came after the first request had finished. We could disable Submit for the entire request and still have the same bug.

Here’s the part that made me look past the button. **The call that failed was a read.** By then, the workflow engine had already created the ticket.

## Why did we have to read a ticket we’d just created?

We were extending a legacy application. It already had a frontend and a backend, and the client wanted the next phase of development to integrate with a workflow engine they already used.

Take a request for a site visit. Someone in sales picks a date. Another team has until a deadline to confirm it. If nobody responds, a timer can close the request. By the time that happens, the person who submitted the form might have gone home hours ago.

The client’s requirement was to use the existing engine. We still had a design decision to make. Would our backend own the ticket and tell the engine when it changed, or would the workflow itself hold the ticket’s state?

For a deadline to work, the process had to move forward even when nobody was using the app. Keeping that logic in the workflow let the same process handle both a person clicking Confirm and a timer expiring. We chose to represent each ticket as one running copy of a workflow, called a *process instance*. The workflow stored the ticket number and status as variables. Our Go API handled the web form and reserved capacity for visits that needed a time slot.

That split meant the API could answer “Is there room on Tuesday morning?” from its own database. To answer “What ticket did I just create?” it had to ask another system.

## One button, four calls

The workflow had its own form step. The sales rep had already filled out our web form, so our API did the work of finding and completing that step on their behalf.

Here’s the original sequence, with example IDs.

<figure>
<svg viewBox="0 0 360 330" width="100%" role="img" aria-labelledby="old-flow" style="display:block;height:auto;width:calc(100% + 2rem);position:relative;left:50%;transform:translateX(-50%);max-width:29rem;margin:0">
<title id="old-flow">The API starts a workflow, finds the form, and completes it. The engine creates ticket 101. A separate read fails, so the API returns an error.</title>
<rect width="360" height="330" rx="12" fill="#151e2c"/>
<g font-family="system-ui,sans-serif" font-size="14" text-anchor="middle" fill="#f1f5f9">
<text x="43" y="30" font-weight="bold">Go API</text>
<text x="294" y="30" font-weight="bold">Workflow</text>
<path d="M43 43V298 M294 43V298" stroke="#61738a" stroke-dasharray="4 4"/>
<path d="M43 76H294l-7 -4v8l7 -4 M43 124H294l-7 -4v8l7 -4 M43 172H294l-7 -4v8l7 -4 M43 247H294l-7 -4v8l7 -4" stroke="#a8bdd9" fill="#a8bdd9"/>
<text x="169" y="66">1. Start a process</text>
<text x="169" y="114">2. Find its form task</text>
<text x="169" y="162">3. Complete the form</text>
<rect x="162" y="184" width="186" height="30" rx="6" fill="#134e4a"/>
<text x="255" y="204" fill="#99f6e4">Ticket 101 created</text>
<text x="169" y="237">4. Read the process</text>
<path d="M294 282H43l7 -4v8l-7 -4" stroke="#fda4af" fill="#fda4af"/>
<text x="169" y="274" fill="#fda4af">Read failed</text>
<text x="96" y="314" fill="#fda4af">502 to the browser</text>
</g>
</svg>
<figcaption>The workflow generated the ticket number during step 3. Our API needed step 4 to put that number on the confirmation screen.</figcaption>
</figure>

There were two IDs in play already. Starting the workflow gave us a process ID. Completing the form ran an action inside the workflow that assigned a separate, customer-facing ticket number. A successful completion told us the action had run. We still needed the number.

If that last read failed, our API returned a 502. The next submission started at step 1, with a fresh process and a fresh ticket number.

One detail in the old code captured the problem beautifully. When the read failed, the API **kept the reservation** until its deadline because a real ticket might be using that slot. We were already careful enough to protect Tuesday morning. We just hadn’t given the form a way to find that reservation again.

## What I’d change if we owned the whole operation

If I were designing the workflow API too, I’d want to send it a stable request ID, have it record that ID alongside the ticket as part of the same operation, and get the ticket number back. Sending the same request again would return the original number.

Returning the number directly would have eliminated the fourth call. I’d still want the request ID. The engine could finish its work just as the connection dropped, and we’d be back to guessing whether it was safe to try again.

We had an existing platform with separate operations for starting a process and completing a task. I kept that contract and changed what our application knew **before** it asked the engine to complete the form.

## Give the form an identity and the ticket a number

I made two changes that sound almost identical until you look at when each ID is needed.

**The browser gives the form a submission ID when it opens.** Every attempt from that form sends the same ID. Generating it inside the click handler would give every retry a new identity, so the API would treat the retry as a new request.

**The API allocates the ticket number up front.** It saves the number against the submission in PostgreSQL and uses it to reserve the slot. As the workflow starts, the API records the process ID and then the form task ID. It saves that task ID before sending the command that can create the ticket.

By that point, the API has enough information to pick up where it left off. Here’s a simplified view of one submission.

| Saved value | What it tells us |
| --- | --- |
| Submission S7 | Which form is trying again? |
| Ticket 101 | Which number did we reserve? |
| Process P8 | Which workflow should we inspect? |
| Task F3 | Which step did we ask it to complete? |

The API passes 101 into the workflow when it completes F3. The workflow uses that number. Once completion succeeds, the API builds the confirmation from the values it sent. The extra read is gone from the normal path.

<figure>
<svg viewBox="0 0 360 278" width="100%" role="img" aria-labelledby="new-flow" style="display:block;height:auto;width:calc(100% + 2rem);position:relative;left:50%;transform:translateX(-50%);max-width:29rem;margin:0">
<title id="new-flow">The browser submits S7. The API saves ticket 101, completes the workflow with that number, and records success. If the browser misses the response, a retry of S7 returns 101 from the API.</title>
<rect width="360" height="278" rx="12" fill="#151e2c"/>
<g font-family="system-ui,sans-serif" font-size="13" text-anchor="middle" fill="#f1f5f9">
<text x="42" y="26" font-weight="bold">Browser</text>
<text x="175" y="26" font-weight="bold">Go API</text>
<text x="311" y="26" font-weight="bold">Workflow</text>
<path d="M42 38V260 M175 38V260 M311 38V260" stroke="#61738a" stroke-dasharray="4 4"/>
<path d="M42 66H175l-7 -4v8l7 -4 M175 131H311l-7 -4v8l7 -4 M311 164H175l7 -4v8l-7 -4 M42 222H175l-7 -4v8l7 -4" stroke="#a8bdd9" fill="#a8bdd9"/>
<text x="108" y="57">Submit S7</text>
<rect x="102" y="76" width="146" height="26" rx="5" fill="#263c59"/>
<text x="175" y="94">Save S7 → 101</text>
<text x="243" y="122">Finish F3 with 101</text>
<text x="243" y="155">Success</text>
<rect x="102" y="172" width="146" height="24" rx="5" fill="#134e4a"/>
<text x="175" y="189" fill="#99f6e4">Mark S7 done</text>
<text x="108" y="214">Retry S7</text>
<path d="M175 254H42l7 -4v8l-7 -4" stroke="#99f6e4" fill="#99f6e4"/>
<text x="108" y="246" fill="#99f6e4">Ticket 101</text>
</g>
</svg>
<figcaption>If the browser misses the confirmation after the API records success, the retry stops at the API. Starting the process and looking up F3 are omitted here.</figcaption>
</figure>

That’s what **idempotency** means for this form. Sending the same submission again has the same business effect. The first successful request can return `201 Created` and a later retry can return `200 OK`. Both point to ticket 101 and use one slot.

There’s a small ordering detail I like here. The API looks up an existing submission **before** checking whether bookings are still open. If sales booked Tuesday morning just before the cutoff and retried a minute later, they should still get their confirmation.

## What if the engine never answers?

Knowing the number in advance introduces a trap. We can allocate 101, reserve a slot, and still have no idea whether the workflow actually created ticket 101.

Our database and the workflow engine commit their changes separately. A row in our database can tell me what we asked the engine to do. To find out what it did after a timeout, I need evidence from the process itself.

For this workflow, I could use a fact about the order of its steps. **The review task can only open after ticket creation succeeds.** Even when the ticket number is unreadable, seeing the process at review tells me the form went through.

| What the API can see | What happens next |
| --- | --- |
| Ticket 101 exists, or the process has advanced to review | Record success and return 101. |
| The original form task is still open on retry | Try to complete F3 again with the same number. |
| The engine rejected the original completion and the form is still open | Release the reservation so the user can correct the request. |
| No readable ticket and no visible tasks | Keep the reservation until its deadline and report that the result is unknown. |

An empty task list was the tricky case. I couldn’t tell the user their booking had succeeded. I also couldn’t justify starting another process. So the form now gives them a specific next step, along these lines.

> We couldn’t confirm your request. Try again from this form without changing the details.

That instruction matters. A fresh form gets a fresh submission ID.

## Two tabs, two intentions

Suppose sales opens a second tab and enters the same details there. Maybe they missed the first confirmation. Maybe they really do need another visit. The browser can’t tell us which.

For the same submission ID, the API checks the caller and compares a fingerprint of the submitted fields. While one attempt is running, a competing attempt gets a conflict. If someone changes the details of a completed or unresolved submission, the API refuses to treat those edits as a replay.

For **different** submission IDs, we use a separate business rule. If a similar request already exists that day, we show the earlier request and ask whether the user wants to proceed. They can confirm that they meant to create another one.

That’s the limit of the guarantee. Reloading the page loses the original form’s ID. A warning can help someone spot a duplicate across tabs, but it still leaves the decision to them.

## The test where nobody gets a ticket number

I tested the Go service with a stand-in for the workflow engine. In one test, six requests submit the same form concurrently. Some can get a conflict while the first is running. Every successful response has to point to the same ticket, and the test checks for one process start, one task completion, and one reservation.

The test I’d keep even if I had to cut the suite down is the one where the engine times out and shows no tasks. I submit the same form three times. All three attempts return an unconfirmed result. The test checks that we started the process once, tried to complete the task once, and kept one reservation.

That outcome costs us capacity. Someone else may have to wait for a slot we can’t prove is occupied. It’s a trade-off we made for this booking flow, and a reason I’d want a way to investigate submissions that stay unresolved.

If you have a form that kicks off a workflow, try breaking the very next read after the workflow succeeds. Let the user see the error, then submit again. Count how many processes started and how many reservations they hold. That’s where I’d look first, even if the button was disabled the entire time.
