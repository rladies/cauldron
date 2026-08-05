# Challenge guidelines

So you want to add something to the pot — lovely! This page is what makes a
good challenge, what's in scope, and how we decide difficulty.

**A quick, honest note:** this is a _first draft_. It's meant to grow as we
learn what works. If something here feels wrong, too strict, or too vague, say
so — shaping these rules is one of the most useful things you can do here.

## What makes a good challenge

The best challenges are **small, self-contained, and teach one idea**. A solver
should be able to read it, understand exactly what's being asked, and have a
satisfying "aha" within half an hour.

Aim for:

- **One clear task.** A single function to write, with a name and arguments you
  specify. Not a mini-project.
- **Unambiguous.** Two people reading it should agree on what a correct answer
  looks like. Spell out edge cases if they matter.
- **A worked example.** Show a call and its expected result. This is often
  clearer than any amount of prose.
- **Solvable more than one way.** The nicest challenges invite different
  approaches — base R vs. tidyverse, a loop vs. a vectorised trick — so people
  learn from each other's solutions in the thread.
- **Kind, not tricky.** We're here to teach and encourage, not to catch people
  out. Skip "gotchas" that punish a reasonable reading.

## Scope

Challenges are about **writing R** — logic, data manipulation, string handling,
functions, a bit of algorithmic thinking.

You may use **base R** or any of these packages:

> dplyr, tidyr, purrr, stringr, forcats, tibble, readr, ggplot2, lubridate
> (plus base, stats, utils)

Keeping to a small, common toolkit means challenges run anywhere and nobody
needs to install something obscure to play.

### Off-limits

- **No file, network, or system access** — no reading files, downloading data,
  hitting APIs, or shelling out. A challenge must be fully self-contained.
- **Nothing non-deterministic** — no `Sys.time()`, no unseeded `sample()` /
  `runif()`. If randomness is part of the puzzle, `set.seed()` inside the
  solution so the answer is stable.
- **No packages outside the list above** (for now — suggest additions in an
  issue if there's a good case).
- **No huge or external datasets** — if data is needed, it should be tiny and
  defined inline.
- **Nothing exclusionary** — no content that assumes a narrow background or
  makes people feel unwelcome. This is a beginner-friendly, global community.

## Difficulty rubric

Difficulty is about **who can comfortably attempt it**, not how long it takes.
When in doubt, rate it _down_ — an easy win is more encouraging than a wall.

### 🟢 Novice

One idea, basic syntax. Someone who's done an intro R workshop can have a go.

- Vectors, `if`/`for`, subsetting, simple arithmetic, a one-argument function.
- _Example shapes:_ FizzBuzz, reverse a string, sum the even numbers, count the
  vowels, check for a palindrome.

### 🟡 Adept

Combine a few ideas. A regular R user who writes their own functions.

- Data wrangling (dplyr/tidyr), a function with a couple of arguments, working
  with lists or data frames, moderate logic.
- _Example shapes:_ group-and-summarise with a twist, a small text parser, a
  running average, tidy a slightly messy table, implement `table()` by hand.

### 🔴 Oracle

Non-trivial logic or genuinely R-idiomatic cleverness. Experienced R users.

- Recursion, functional programming (`Reduce`, `purrr`), edge cases that bite,
  performance, or a neat vectorised answer to something that looks loopy.
- _Example shapes:_ memoised recursion, roll-your-own `group_by`, a tiny
  expression evaluator, a vectorised sliding-window, a puzzle with sharp
  corner cases.

## Write your challenge as a reprex

Challenges are submitted as a **reprex** — a reproducible example made with the
[reprex](https://reprex.tidyverse.org) package. Writing it this way guarantees
your challenge is well-stated in runnable R, with no ambiguous, prose-only
puzzles.

Your reprex needs two things:

1. **The premise** — any setup or input data, and a clear statement (as a
   comment) of what the solver should write: name the function and its
   arguments.
2. **The expected outcome** — what a correct solution should produce, shown as
   printed output (or a plot/image for visual challenges).

You do **not** need to include a working solution — that's what solvers are
for. If you have one, pop it in the optional _reference solution_ field so it
doesn't spoil the reprex.

Write it and run `reprex()`:

```r
library(reprex)
reprex({
  # Write square_evens(x): the squares of the even numbers in x.
  x <- c(1, 2, 3, 4, 5, 6)
  # Expected result:
  c(4, 16, 36)
})
```

It runs your code in a fresh session and copies a tidy, rendered version to
your clipboard — ready to paste straight into the form:

```r
# Write square_evens(x): the squares of the even numbers in x.
x <- c(1, 2, 3, 4, 5, 6)
# Expected result:
c(4, 16, 36)
#> [1]  4 16 36
```

**Adding a check or two** — R expressions that are `TRUE` for a correct
solution, like `identical(square_evens(c(1, 2, 3, 4)), c(4, 16))` — lets us run
a solution and confirm it works. Optional, but it makes review faster and your
challenge stronger.

**Visual challenges** ("recreate this plot"): put the input data in the reprex,
and attach the target plot as an _image_ (drag it into the issue). The plotting
code is the answer, so keep it to yourself, or drop it in the reference-solution
field.

## How to submit

Open the [challenge form](https://github.com/rladies/cauldron/issues/new?template=challenge-submission.yml),
give it a title and difficulty, and paste your reprex. Optionally add a
reference solution and a check or two.

## What happens next

Your submission lands as a `status: proposed` issue. A reviewer will:

1. check it's in scope, clear, and fair,
2. confirm the difficulty against the rubric above,
3. run the solution against its tests,
4. then either **approve** it (it joins the queue for a future week) or leave a
   comment with suggestions.

Approved challenges are posted to the community Slack, oldest first — the
reference solution stays here in the issue and is never given away in the post.

Thank you for brewing with us. 🧹
