# How the cauldron works

This document is for maintainers and reviewers. If you just want to submit a
challenge, see [CONTRIBUTING.md](../CONTRIBUTING.md).

## The core idea

**A GitHub issue _is_ a challenge.** There is no database and no separate app.
Everything a challenge needs — the task, an example, a reference solution, and
the checks that prove it works — lives in one issue, and **labels track its
state** as it moves from a rough draft to something posted in the community
Slack.

This keeps the whole pipeline transparent (anyone can see what is queued),
gives us a free audit trail (who approved what, when), and means the same
review flow serves both AI-drafted and community-submitted challenges.

## Where challenges come from

Two sources, one queue:

- **Community submissions** — someone opens an issue with the
  [challenge form](../.github/ISSUE_TEMPLATE/challenge-submission.yml). The form
  auto-applies `status: proposed` and `source: community`.
- **AI drafts** — [Jinx](https://github.com/rladies/jinx) drafts a challenge,
  verifies it (see below), and opens it here as an issue labelled
  `status: proposed` and `source: ai`. This is how we seed the queue while the
  community habit builds; the long-term goal is that most challenges are
  community-submitted.

## The lifecycle

```mermaid
stateDiagram-v2
    [*] --> proposed: community form / Jinx draft
    proposed --> approved: reviewer approves\n(sets difficulty, checks scope)
    proposed --> declined: reviewer declines\n(with a reason)
    approved --> posted: Jinx posts to community Slack\n(oldest approved first)
    declined --> [*]
    posted --> [*]
```

Every challenge carries exactly one `status:` label, one `difficulty:` label,
and one `source:` label. See [labels.yml](../.github/labels.yml) for the full
set.

## The human gate

The `proposed -> approved` step is a **person**, always — for AI drafts and
community submissions alike. Nothing reaches the community unreviewed. A
reviewer opens a proposed issue and checks that it is:

- in scope and genuinely about R,
- clear and unambiguous (a solver knows exactly what is being asked),
- fairly rated (the `difficulty:` label matches the [rubric](../CONTRIBUTING.md#difficulty-rubric)),
- safe and reproducible (deterministic, no file/network/system access, within
  the allowed packages).

Approving is: set the right `difficulty:` label, swap `status: proposed` for
`status: approved`. Declining is: explain what is missing in a comment and
apply `status: declined` (the author can revise and re-open the conversation).

## How Jinx uses this repo

Jinx (the RLadies+ automation) does the drafting, verification, and posting.
`cauldron` holds the challenges and the review state.

- **Draft** (weekly cron): Jinx generates a candidate with Workers AI, then
  runs a two-part safety check before it ever becomes an issue here —
  it **executes the reference solution against its tests** in an isolated,
  secret-free R session, and a **second AI pass** tries to prove the challenge
  is ambiguous, unsolvable, or mis-rated. Only a challenge that survives both
  is opened as a `status: proposed` issue (with the verification output
  attached for the reviewer to see).
- **Post** (weekly cron): Jinx picks the **oldest `status: approved`** issue,
  posts it to the community Slack (difficulty badge + task + example, never the
  solution), seeds the reaction prompts, then relabels the issue
  `status: posted` with a link back.

Community submissions get the same verification treatment during review — a
reviewer (or Jinx, on request) can run the reference solution to confirm it
holds up.

## What a challenge contains

Every challenge carries a `title`, a `difficulty` (Novice / Adept / Oracle),
and — whatever the source — a **statement rendered as a reprex**: one
reproducible block ([reprex](https://reprex.tidyverse.org)) carrying the premise
(setup + what to write) and the expected outcome (printed output, or an image
for visual challenges). That's the single shape everything posts in.

- **Community submissions** provide the reprex directly (see
  [CONTRIBUTING.md](../CONTRIBUTING.md)). A reference `solution` and `tests` are
  optional but encouraged, and let us verify it.
- **Jinx (AI) drafts** are generated with a hidden `solution` and `tests`, then
  Jinx renders the statement through reprex too — so the same "well-stated,
  runnable R" guarantee holds. It verifies the solution against the tests and
  confirms the statement renders before proposing anything.

Because both sources end up as a rendered reprex statement, the post step has
just one shape to render. `tests` are what make automated verification
possible — a reviewer can add them during triage if a submission arrives
without.

## Not here yet

- Repo creation, labels, and these templates: **this PR / setup.**
- Jinx draft-to-issue cron and post-from-issue cron: **jinx slices 2 & 3.**
- Automated reaction tallies, a solutions archive, seasonal themes: **later,
  if we want them.**
