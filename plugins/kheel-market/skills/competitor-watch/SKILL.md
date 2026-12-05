---
name: competitor-watch
description: >-
  Use when reviewing what competitors have done since they were last looked at, or over a given period: finding their
  moves (funding, launches and removals, price changes, new markets, partnerships, leadership changes), logging them
  with dates and sources, and saying which reads look stale and which threats to raise. Trigger on "what have our
  competitors done", "competitor news", "competitor review", "monthly competitor review", "any moves since",
  "what changed in the market", "watch the competitors", "log this move", "X just raised", "X changed its pricing",
  "which competitors are behind", or a scheduled competitor check. This skill finds and logs moves; following a record in Kheel, to be told when it
  changes, is Kheel's own watching (kheel_watch), not this skill. For who competes and what we make of them use
  competitor-analysis; for a rival's business facts use competitor-profile.
---

# Competitor watch

> **Needs `competitor-analysis` installed beside it.** This skill writes into the landscape that skill defines and
> follows its competitor file shape ([format](../competitor-analysis/references/format.md)), evidence rules ([research](../competitor-analysis/references/research.md)) and keeping rules ([reads](../competitor-analysis/references/reads.md)). Install the kheel-market plugin whole, or, where skills are added one at a time, add
> `competitor-analysis` too.

A **watch** finds what each competitor has done since it was last looked at, or in a period the person names, logs
each move with its date and source, and says what the moves unsettle: which reads look stale, which placements may
have changed, which threats to raise. It keeps the landscape current between the judgements `competitor-analysis`
makes; it does not make them.

This is not Kheel's own watching (`kheel_watch`, `kheel_watches_list`), which follows a record for one member so
they hear when it changes. When someone asks to "watch" a competitor and means that, use `kheel_watch`; when they
mean finding what it has done, use this skill.

A watch suits a schedule (monthly or quarterly), a prompt before a planning meeting, or a single move someone has
heard about.

## Principles

- **Moves are facts; their meaning is a judgement.** A move is logged as what happened, when, from where. What it means
  for a read, a placement or a threat is proposed to the person, and decided with `competitor-analysis`.
- **Dated when it happened.** A move's date is when it happened (the launch, the round's announcement, the price
  change), not when it was reported or found; never after today.
- **Sourced.** Every move has a source that was read: a release note, a press release, a filing, an archived pricing
  page. A rumour is not a move; record it as an open question if it matters.
- **Once.** Check what is logged already before logging; the same move from two sources is one move with the better
  source.
- **Since the last look.** Start each competitor from when it was last accounted to, so nothing falls between watches
  and nothing is reviewed twice. A period the person gives overrides it.
- **Draft freely; commit by agreement.** Show the moves found and save them once the person agrees. On a scheduled run
  with no one to agree, save moves only where the person set the run up to; never revise a read, confirm one, or
  raise or close a threat unattended.

## Workflow

1. **Name the task.** Log one move someone reports; watch one competitor; watch the set since each was last looked at;
   watch the set over a period (*since 1 October*, *last quarter*).
2. **Find the landscape** and the competitors in scope, as [storage](references/storage.md) says. In Kheel, list the
   rivals with their `accountedTo`, `behind` and `due` (`kheel_competitors_list`), and the moves already logged
   (`kheel_moves_list` with `since`, or per competitor). In files, read each competitor file's front matter
   (`reviewed`, `reviewCadence`) and **Moves**. Leave out rivals judged not relevant unless asked, and ours, which has
   no moves.
3. **Set each competitor's window**: from its last look (`accountedTo`, or `reviewed`) to today, or the period given.
   A competitor never looked at is watched from a date the person gives, or the last twelve months.
4. **Search for moves** in each window ([moves](references/moves.md)): where to look by type, and how to tell a move
   from noise.
5. **Draft the moves** found, per competitor, newest first, each with date, type, description, amount where it has
   one, and source. Leave out what is logged already.
6. **Say what they unsettle.** For each competitor with moves: whether its read looks stale and why; placements that
   may have changed (name the dimension); threats to raise or to close; facts to refresh with `competitor-profile`.
   These are proposals for `competitor-analysis`, not changes made here.
7. **Report** in the chat ([moves](references/moves.md), *Reporting*), and save the moves the person agrees: in Kheel,
   `kheel_competitor_save` with `moves` (a move logged again with the same date, type and description is skipped);
   in files, the competitor file's **Moves** table ([format](../competitor-analysis/references/format.md)).
8. **Close the loop.** For a competitor with no moves and nothing that changes the judgement, offer to confirm its
   read (`confirmRead` in Kheel; `reviewed` set to today in files), which counts as looking at it. For one whose read
   now looks stale, hand to `competitor-analysis` to revise it.

### When to stop

A watch is **done** when every competitor in scope has been searched over its window, the moves found are drafted
with dates and sources, duplicates are left out, and each competitor's report says whether its read stands, looks
stale or awaits the person. A competitor with no moves found is reported as such, with what was searched: silence
and a search that found nothing are not the same.

## Changing a move

| Change | What it touches |
|---|---|
| **Log a move** | The competitor becomes behind if the move is dated after its last look; its read may be stale. |
| **Correct a move** | Its date, type, description, amount or source; in Kheel, `moves` with its `moveId`. |
| **Delete a move** | Only one logged wrongly (not a move, or a duplicate); in Kheel, `moves` with its `moveId` and `delete`, confirmed by the person. |
| **A move that changes a fact** | Capital, pricing and ownership moves change the profile: refresh it with `competitor-profile`. |

## Reference

| File | Holds |
|---|---|
| [references/moves.md](references/moves.md) | Move types, where to look for each, telling a move from noise, and reporting |
| [references/storage.md](references/storage.md) | Where the work is kept, choosing the Kheel organisation and space, and front matter (shared by all Kheel-aware skills) |
| [../competitor-analysis/references/format.md](../competitor-analysis/references/format.md) | The competitor file, and the mapping to Kheel's records |
| [../competitor-analysis/references/reads.md](../competitor-analysis/references/reads.md) | Reads, threats, and keeping current (accounted to, behind, due) |
| [../competitor-analysis/references/research.md](../competitor-analysis/references/research.md) | Evidence marks and sources, shared by the market skills |
