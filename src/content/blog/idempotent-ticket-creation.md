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

We were extending a legacy application that already had a frontend and a backend. The client wanted us to integrate a workflow engine they already used.

Suppose a sales rep requests a site visit for Tuesday morning. The team reviewing the request has a deadline. What happens if everyone closes the app and nobody confirms the visit?

<figure>
<svg viewBox="0 0 360 354" width="100%" role="img" aria-labelledby="visit-flow-title" style="display:block;height:auto;width:calc(100% + 2rem);position:relative;left:50%;transform:translateX(-50%);max-width:31rem;margin:0">
<title id="visit-flow-title">Sales requests a site visit. The team can confirm before the deadline. If the timer fires first, the workflow closes the request.</title>
<defs><marker id="visit-flow" markerWidth="6" markerHeight="6" refX="5" refY="3" orient="auto"><path d="M0 0L6 3L0 6Z" fill="#aac0dd"/></marker></defs>
<rect width="360" height="354" rx="12" fill="#151e2c"/>
<g font-family="system-ui,sans-serif" text-anchor="middle">
<circle cx="29" cy="47" r="11" fill="#151e2c" stroke="#88ebd6" stroke-width="2"/>
<path d="M40 47H66" stroke="#aac0dd" stroke-width="1.6" fill="none" marker-end="url(#visit-flow)"/>
<rect x="68" y="20" width="224" height="54" rx="9" fill="#223650" stroke="#7394b8"/>
<text x="180" y="42" font-size="15" font-weight="500" fill="#f1f5f9">Sales requests a visit</text>
<text x="180" y="62" font-size="14" font-weight="500" fill="#aac0dd">Tuesday morning</text>
<path d="M180 74V106" stroke="#aac0dd" stroke-width="1.6" fill="none" marker-end="url(#visit-flow)"/>
<rect x="69" y="108" width="222" height="63" rx="9" fill="#223650" stroke="#7394b8"/>
<text x="180" y="134" font-size="15" font-weight="500" fill="#f1f5f9">Team reviews</text>
<text x="180" y="154" font-size="15" font-weight="500" fill="#f1f5f9">the request</text>
<circle cx="247" cy="171" r="16" fill="#151e2c" stroke="#ffce88" stroke-width="2"/>
<circle cx="247" cy="171" r="12" fill="#151e2c" stroke="#ffce88" stroke-width="1"/>
<path d="M247 163V171L253 175" stroke="#ffce88" stroke-width="1.6" fill="none"/>
<path d="M103 171V190 M103 232V247" stroke="#aac0dd" stroke-width="1.6" fill="none" marker-end="url(#visit-flow)"/>
<path d="M247 230V247" stroke="#aac0dd" stroke-width="1.6" fill="none" marker-end="url(#visit-flow)"/>
<text x="103" y="208" font-size="15" font-weight="500" fill="#88ebd6">Team</text>
<text x="103" y="227" font-size="15" font-weight="500" fill="#88ebd6">confirms</text>
<text x="247" y="208" font-size="15" font-weight="500" fill="#ffce88">Deadline</text>
<text x="247" y="227" font-size="15" font-weight="500" fill="#ffce88">passes</text>
<rect x="30" y="249" width="146" height="53" rx="9" fill="#103e3d" stroke="#88ebd6"/>
<text x="103" y="271" font-size="15" font-weight="500" fill="#88ebd6">Visit</text>
<text x="103" y="290" font-size="15" font-weight="500" fill="#88ebd6">confirmed</text>
<rect x="184" y="249" width="126" height="53" rx="9" fill="#3b3025" stroke="#ffce88"/>
<text x="247" y="271" font-size="15" font-weight="500" fill="#ffce88">Request</text>
<text x="247" y="290" font-size="15" font-weight="500" fill="#ffce88">closed</text>
<path d="M103 302V337" stroke="#aac0dd" stroke-width="1.6" fill="none" marker-end="url(#visit-flow)"/>
<text x="162" y="334" font-size="13" font-weight="500" fill="#aac0dd">Next step</text>
<path d="M247 302V320" stroke="#aac0dd" stroke-width="1.6" fill="none"/>
<circle cx="247" cy="331" r="11" fill="#151e2c" stroke="#ffce88" stroke-width="4"/>
</g>
</svg>
<figcaption>The clock belongs to the review step. If the team confirms in time, the process moves on. Otherwise the timer ends the wait and closes the request.</figcaption>
</figure>

The engine could handle both the confirmation and the timer, even when nobody had the app open. We still had to decide where the ticket itself would live. Would our backend store it and notify the workflow about changes, or would the workflow hold the ticket’s state?

We chose the second option. Each ticket lived in one running copy of the workflow, called a *process instance*. The engine stored its number and status. Our Go API still had to keep track of how many visits we could fit into Tuesday morning.

<figure>
<svg viewBox="0 0 360 314" width="100%" role="img" aria-labelledby="ticket-arch-title" style="display:block;height:auto;width:calc(100% + 2rem);position:relative;left:50%;transform:translateX(-50%);max-width:31rem;margin:0">
<title id="ticket-arch-title">The web form calls the Go API. The API reserves capacity in the application database and runs the ticket process through the workflow platform API.</title>
<defs><marker id="ticket-arch" markerWidth="6" markerHeight="6" refX="5" refY="3" orient="auto"><path d="M0 0L6 3L0 6Z" fill="#aac0dd"/></marker></defs>
<rect width="360" height="314" rx="12" fill="#151e2c"/>
<g font-family="system-ui,sans-serif" text-anchor="middle">
<rect x="12" y="12" width="336" height="148" rx="12" fill="#19283c" stroke="#415877"/>
<text x="180" y="35" font-size="14" font-weight="650" fill="#aac0dd">Existing application</text>
<rect x="67" y="48" width="226" height="38" rx="9" fill="#223650" stroke="#7394b8"/>
<text x="180" y="72" font-size="15" font-weight="500" fill="#f1f5f9">Web form</text>
<path d="M180 86V108" stroke="#aac0dd" stroke-width="1.6" fill="none" marker-end="url(#ticket-arch)"/>
<rect x="67" y="110" width="226" height="38" rx="9" fill="#223650" stroke="#7394b8"/>
<text x="180" y="134" font-size="15" font-weight="500" fill="#f1f5f9">Go API</text>
<path d="M180 148V171H92V181 M92 199V208" stroke="#aac0dd" stroke-width="1.6" fill="none" marker-end="url(#ticket-arch)"/>
<path d="M180 171H268V181 M268 199V208" stroke="#aac0dd" stroke-width="1.6" fill="none" marker-end="url(#ticket-arch)"/>
<text x="92" y="195" font-size="14" font-weight="500" fill="#aac0dd">Reserve a slot</text>
<text x="268" y="195" font-size="14" font-weight="500" fill="#88ebd6">Run the process</text>
<rect x="10" y="210" width="164" height="90" rx="9" fill="#223650" stroke="#7394b8"/>
<text x="92" y="234" font-size="15" font-weight="650" fill="#aac0dd">App database</text>
<path d="M24 245H160" stroke="#516987" stroke-width="1.6" fill="none"/>
<text x="92" y="267" font-size="14" font-weight="500" fill="#f1f5f9">Tuesday morning</text>
<text x="92" y="286" font-size="15" font-weight="500" fill="#f1f5f9">1 slot held</text>
<rect x="186" y="210" width="164" height="90" rx="9" fill="#103e3d" stroke="#51bfae"/>
<text x="268" y="234" font-size="15" font-weight="650" fill="#88ebd6">Workflow engine</text>
<path d="M200 245H336" stroke="#397873" stroke-width="1.6" fill="none"/>
<text x="268" y="267" font-size="15" font-weight="500" fill="#f1f5f9">Ticket 101</text>
<text x="268" y="286" font-size="14" font-weight="500" fill="#f1f5f9">Awaiting review</text>
</g>
</svg>
<figcaption>The original architecture. Our API could check remaining capacity locally. To look up the ticket number, it had to call the workflow platform.</figcaption>
</figure>

That split explains **where** the number lived. The reason we needed an extra call was in the response we got when the workflow created the ticket.

Starting the workflow gave us a process ID, say `P8`. When our API completed the form step, the engine assigned ticket number `101`. The completion response told us the step succeeded, but it left out the number.

<figure>
<svg viewBox="0 0 360 200" width="100%" role="img" aria-labelledby="ticket-read-title" style="display:block;height:auto;width:calc(100% + 2rem);position:relative;left:50%;transform:translateX(-50%);max-width:31rem;margin:0">
<title id="ticket-read-title">After completion the API knows process P8 succeeded. Only the workflow holds ticket number 101. Reading P8 supplies the missing number.</title>
<defs><marker id="ticket-read" markerWidth="6" markerHeight="6" refX="5" refY="3" orient="auto"><path d="M0 0L6 3L0 6Z" fill="#aac0dd"/></marker></defs>
<rect width="360" height="200" rx="12" fill="#151e2c"/>
<g font-family="system-ui,sans-serif" text-anchor="middle">
<text x="180" y="26" font-size="15" font-weight="650" fill="#aac0dd">Right after the form step</text>
<rect x="10" y="40" width="156" height="76" rx="9" fill="#223650" stroke="#7394b8"/>
<text x="88" y="62" font-size="15" font-weight="650" fill="#aac0dd">Go API</text>
<text x="88" y="84" font-size="15" font-weight="500" fill="#f1f5f9">Process P8</text>
<text x="88" y="104" font-size="15" font-weight="650" fill="#ffce88">Ticket ?</text>
<rect x="194" y="40" width="156" height="76" rx="9" fill="#103e3d" stroke="#51bfae"/>
<text x="272" y="62" font-size="15" font-weight="650" fill="#88ebd6">Workflow</text>
<text x="272" y="84" font-size="15" font-weight="500" fill="#f1f5f9">Process P8</text>
<text x="272" y="104" font-size="15" font-weight="650" fill="#88ebd6">Ticket 101</text>
<path d="M88 116V183M272 116V183" stroke="#647892" stroke-width="1.6" fill="none"/>
<path d="M88 149H272" stroke="#aac0dd" stroke-width="1.6" fill="none" marker-end="url(#ticket-read)"/>
<text x="180" y="141" font-size="14" font-weight="500" fill="#aac0dd">Read P8</text>
<path d="M272 184H88" stroke="#aac0dd" stroke-width="1.6" fill="none" marker-end="url(#ticket-read)"/>
<text x="180" y="176" font-size="14" font-weight="500" fill="#88ebd6">Ticket 101</text>
</g>
</svg>
<figcaption>P8 identifies the running process. The sales rep needs 101. The final read connects the two.</figcaption>
</figure>

## One button, four calls

The workflow had its own form step. The sales rep had already filled out our web form, so our API did the work of finding and completing that step on their behalf.

Here’s where the lookup fit into a single click on Submit.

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
