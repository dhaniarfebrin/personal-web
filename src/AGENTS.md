# Editorial standards for the personal-web blog

Apply these rules only when researching, drafting, reviewing, editing, or publishing
posts in `src/content/blog/`. Paths are relative to the repo root. The same rules
apply to people and agents. No specific model, tool, or second agent is required.

## 1. Read before writing

- Identify the reader and the one question the post should answer. Assume a
  fellow developer who has never seen the project or the conversation.
- For revisions, read the entire source, including diagrams and captions.
  If the request concerns the live site, check the public article too. For
  “latest,” verify the date on the blog index. Flag meaningful discrepancies
  between the deployed article and local changes before overwriting anything.
- Read a related post for voice and context. Verify any claims carried over.
  Use [the first-edit story](content/blog/claude-code-first-edit.md) for a case
  study and [the BPMN walkthrough](content/blog/bpmn-diagram-to-video.md) for
  a technical explanation. Adapt the structure to the subject.

## 2. Establish what happened

- Check the author's account against available evidence such as commits, code,
  logs, test output, screenshots, and earlier drafts. Keep a short working
  record of the source for each important number, quote, and conclusion.
  Keep private evidence out of the published Markdown.
- For claims about external tools, check the relevant version of primary
  documentation or release notes. Link sources near the claims they support.
  Read the source itself before quoting it. Skip unrelated background research.
- Separate observations, interpretations, and unknowns. If a missing detail
  changes the conclusion, ask the author or narrow the claim. Never invent
  motives, dialogue, feelings, measurements, or an anecdote to add personality.
- For comparisons, check start and end points, units, sample size, what changed
  between runs, and what remains unverified. Recalculate derived figures.
  State limitations next to the result they qualify.

## 3. Make the problem and the decision easy to follow

- Write in English by default. Use the author's first-person voice for their
  own work. Open with a concrete task, what mattered to the author or user,
  and the first sign that something was wrong.
- For a case study, tell events in order. A short opening scene can introduce
  the problem. Make the return to the beginning clear. Keep timestamps that
  explain a decision or establish a result. Cut routine activity logs.
- Explain why an ordinary action became a problem in this situation. Connect
  each important change to the friction it addressed, how it helped, and any
  cost it introduced. A reader should never have to pair two separate lists
  of problems and solutions by guesswork.
- For a tutorial, follow one real example from input to observable output.
  For an opinion, state the trade-off and where the advice stops applying.
  Use headings that help readers find the decisions they care about.
- End with something the reader can try or check. Avoid repeating the whole
  article under a generic lessons heading.

## 4. Edit the language in context

Prefer everyday verbs, named actors, and concrete objects. Define unfamiliar
roles briefly. Keep precise technical terms such as `git diff`, then explain
what the result meant. Vary sentence length. Read adjacent paragraphs together
to catch repeated openings, mechanical transitions, and unnecessary summaries.

Examples from the first-edit revision, with the reason for each choice

| Wording to examine | More concrete wording | Why it helps |
| --- | --- | --- |
| The agent had two places to look. | I changed a requirement in chat and left the old instructions in the plan. | Shows who created the conflict and how. |
| I gave it a clear starting point. | I listed the files to open and the first change to make. | Gives the reader a step they can repeat. |
| The script added overhead. | I’d have to review the Python script, then check the edits it made. | Explains why direct edits were easier to review here. |
| The first edit went through. | The executor made its first edit after 3 minutes 37 seconds. | Identifies the actor and the measured event. |

These are examples of editorial choices. Use a detail only when the evidence
supports it. An empty diff alone cannot establish that an agent repeated the
analyst’s work. Searching the code may have been necessary.

## 5. Reread as someone outside the project

Before editing an existing post, summarize its message from the text alone.
After revising, repeat the exercise without relying on the author's brief.
Answer these questions in ordinary language.

1. What was the author trying to do, and what could go wrong?
2. What did the author observe? Why did that matter?
3. What changed, and which problem did each change address?
4. What evidence supports the outcome? What is still uncertain?
5. What can I do differently after reading this?

If an answer depends on chat history, revise the passage where the reader
loses the thread. For a review request, point to the wording, explain the
likely misunderstanding, and offer a grounded rewrite. Distinguish editorial
judgment from feedback collected from actual readers.

For example, the first executor stopped at **18:22** without an edit. The
second made its first edit at **3:37** and passed 122 tests at **9:45**.
The first run had no measured time to first edit. Subtracting those times
would misstate the savings. Several rules changed, the working copy was
reused, and the database queries still needed verification. Keep those
distinctions intact in the headline, prose, and chart.

## 6. Check the artifact and respect publication scope

- Follow `src/content/config.ts` and the [README](../README.md#blog-post).
  Use `src/content/blog/_<slug>.md` for unpublished drafts. For revisions,
  preserve the slug, publication date, metadata, and working visuals unless
  the requested correction calls for a change.
- Check the title and description against the final story. Verify links,
  code samples, names, dates, and numbers across prose, diagrams, and captions.
  Use a diagram when it clarifies a sequence or comparison. Prefer readable
  SVG or screenshots over Mermaid. Check narrow screens and text alternatives
  when visuals change. Store images under `public/images/<topic>/`.
- Remove secrets, personal data, private identifiers, and sensitive values
  from examples, screenshots, and logs. Check the final diff for unrelated work.
- Keep review, editing, and publication separate. Publish only when requested.
  For publication, use a focused branch and PR, check Cloudflare Pages, merge
  with a merge commit, then verify the production deployment and canonical
  public URL. Check for specific revised text and the absence of replaced text.
  If responses disagree, recheck the URL and report any remaining discrepancy.
