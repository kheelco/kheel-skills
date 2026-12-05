---
name: competitor-profile
description: >-
  Use when filling in or refreshing the facts about the business behind a competitor: website, legal name, founding
  date, headquarters, ownership, capital raised, valuation, revenue, headcount, pricing model, entry price and support
  site, each sourced and dated. Trigger on "profile these competitors", "fill in the details", "competitor facts",
  "how big is X", "who owns X", "when was X founded", "how much has X raised", "what does X charge", "X's revenue",
  "headcount", "firmographics", "complete the competitor profiles", or after a pass of competitor-analysis has
  registered rivals with their facts still empty. For who competes and how they stand use competitor-analysis; for
  what they have done lately use competitor-watch.
---

# Competitor profile

> **Needs `competitor-analysis` installed beside it.** This skill writes into the landscape that skill defines and
> follows its competitor file shape ([format](../competitor-analysis/references/format.md)) and evidence rules ([research](../competitor-analysis/references/research.md)). Install the kheel-market plugin whole, or, where skills are added one at a time, add
> `competitor-analysis` too.

A **competitor profile** is the set of facts about the business behind a rival: who it is, where, how big, who owns
it, how it is funded and how it charges. Facts are context for the judgement `competitor-analysis` makes; they are not
the judgement. A profile says what is true as at a date, from where, and leaves the rest visibly empty.

Profiling is lookup-heavy and mechanical, so it can run one competitor at a time, in the background, or for the whole
set after a mapping pass. It does not change a competitor's kind, posture, placements, position or read: findings that
bear on those go back to `competitor-analysis`.

## Principles

- **Sourced and dated, or empty.** Every fact has a source and the date it was true. A fact that cannot be found stays
  empty, with a note of what was searched and when. Never estimate a figure and present it as found.
- **As written.** Amounts keep their currency, period and basis (*US$12m ARR, FY2025, company-reported*). Ranges stay
  ranges. A figure from a third party says whose estimate it is.
- **Primary first.** Company registries, filings, the competitor's own pages and press releases over directories and
  aggregators; aggregators over memory. Where sources disagree, record both and say which is used.
- **Evidence, not inference.** As in [research](../competitor-analysis/references/research.md): a fact is *attested*
  when a source read says so, *inferred* when concluded (a headcount from a professional network's count), and a
  source not read supports nothing.
- **Rivals only.** Ours carries no facts.
- **Draft freely; commit by agreement.** Gather and show the facts; save them once the person agrees, or as the person
  has set up a background run to do.

## Workflow

1. **Name the task.** One fact about one rival (answer it in the chat, with its source); profiling one rival; profiling
   the set; refreshing facts older than a date.
2. **Find the landscape** and the competitors in scope, as [storage](references/storage.md) says. In Kheel, list them
   (`kheel_competitors_list`), and read each one to profile (`kheel_competitor_get`) for the facts it holds and their
   as-at date. In files, read each competitor file's **Facts**. Skip alternatives and categories unless a fact applies
   (a category rarely has a headquarters); skip ours.
3. **Look up each fact** ([facts](references/facts.md)): where to look, how to write it, and what to watch for.
4. **Log what is a move.** A funding round, an acquisition or a price change found on the way is also a move, dated
   when it happened: propose logging it ([moves](../competitor-watch/references/moves.md)), so the history is not only a current
   figure.
5. **Show the profile** in the chat: each fact with its source and date, empty ones with what was searched, and any
   conflict between sources. Note anything that bears on the analysis (*it was acquired by a practice-management
   vendor: posture may now be adjacent*) for `competitor-analysis`.
6. **Save on agreement.** In Kheel, `kheel_competitor_save` with `facts` (and `asAt`), passing the stamp the
   competitor was read with; in files, the competitor file's **Facts** section
   ([format](../competitor-analysis/references/format.md)). Fields not given are left as they are; clear one only
   when the person agrees it is wrong.

For a whole set, profile in batches of a few competitors and show each batch, rather than holding everything to the
end.

### When to stop

A profile is **complete enough** when every fact has been looked for, each found fact has a source and an as-at date,
each empty fact says what was searched and when, and conflicts are recorded. Facts age: a profile older than a year,
or than the rival's last capital or pricing move, is due a refresh.

## Changing a profile

| Change | What it touches |
|---|---|
| **Refresh** | The as-at date, for the facts re-checked; facts not re-checked keep their own date in the sources note. |
| **Correct a fact** | Its source; any read or position that cited it. |
| **A fact that is a move** | Logged as a move too (funding, acquisition, pricing, leadership), dated when it happened. |
| **Ownership changes** | Possibly its posture and read: hand to `competitor-analysis`. |

## Reference

| File | Holds |
|---|---|
| [references/facts.md](references/facts.md) | Each fact: what it means, where to look, how to write it, and errors to watch for |
| [references/storage.md](references/storage.md) | Where the work is kept, choosing the Kheel organisation and space, and front matter (shared by all Kheel-aware skills) |
| [../competitor-analysis/references/format.md](../competitor-analysis/references/format.md) | The competitor file, and the mapping to Kheel's records |
| [../competitor-analysis/references/research.md](../competitor-analysis/references/research.md) | Evidence marks and sources, shared by the market skills |
