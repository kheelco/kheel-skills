# Moves

A **move** is something a competitor did that could change how it competes: dated, typed, described and sourced.

## Types

| Type | Is | Amount | Where to look |
|---|---|---|---|
| **Capital** | A funding round, a debt raise, or an acquisition it makes or is the subject of. | The amount, as written. | Press releases; filings; funding databases; reputable press. |
| **Capability** | Something it can now do, or no longer does: a launch, a significant release, a removal. | | Changelog and release notes; product blog; documentation; status page; app-store "what's new". |
| **Pricing** | A change to its prices or packaging: new plans, a free tier added or removed, a price rise or cut. | The new price, as written. | The pricing page, compared with the price recorded and archived copies; announcements; reviews mentioning a rise. |
| **Market** | Entering or leaving a market, segment or geography. | | Press; new regional sites or languages; job posts in new locations; partner announcements. |
| **Partnership** | A partnership, integration or channel deal. | | Partner pages; integration directories and marketplaces; press. |
| **Corporate** | Leadership changes, restructuring, layoffs and the like. | | Press; filings; leadership pages; professional networks. |
| **Other** | A real move that fits none of the others (a regulatory action, a major outage, a rebrand). | | Wherever it was found. |

## A move or noise

Log it if it could change a placement, a position, a read or a fact. Leave out:

- Routine releases and bug fixes that change no dimension in use.
- Marketing campaigns, webinars, blog posts and awards, unless they announce one of the moves above.
- Hiring in general; job posts are evidence of a heading (record it in the position, as inferred), not a move,
  unless they show a market entry.
- Rumours and unconfirmed reports: an open question, if it matters, not a move.

When in doubt about a capability, check the landscape's dimensions: a release that bears on one is a move.

## Writing a move

- **Date** (`occurredOn`): when it happened. For an announcement, the announcement's date; for a price change found by
  comparing pages, the earliest date the new price is evidenced (an archived copy), and say so in the description.
- **Type**: one of the seven.
- **Description**: one sentence of what happened, in plain words: *Launched automatic waiting-list offers for
  cancelled slots on all plans.* Not what it means; that goes in the report.
- **Amount**: for capital and pricing moves, as written, with currency and unit.
- **Source**: where it was reported, a URL or a citation, with the date read.

Check for duplicates first: the same move may already be logged from another source, or with a slightly different
date. Keep the earlier, better-sourced entry and correct it if needed, rather than logging a second.

## Searching efficiently

For each competitor, in its window:

1. Its own changelog, release notes, blog and press page, filtered to the window.
2. A news search for its name and its legal name over the window.
3. Its pricing page against the entry price and pricing model recorded.
4. For emerging and venture-backed rivals, funding databases and press for rounds.
5. Review sites for a sudden change in what customers say (a removed feature, a price rise).

Record what was searched for a competitor with nothing found.

## Reporting

Lead with what matters, then the detail:

1. **What needs a decision**: competitors whose read now looks stale, with the move and the dimension or threat it
   bears on; threats proposed to raise or close.
2. **Moves found**, grouped by competitor (highest threat first), newest first, each with date, type, description and
   source, marked new or already logged.
3. **Nothing found**: competitors searched with no moves, and what was searched; offer to confirm their reads.
4. **Not searched**: competitors left out and why (not relevant, ours, out of scope).

In Kheel, after saving, `kheel_competitors_list` with `attention` shows which rivals are now behind; that is the list
for `competitor-analysis` to work through.
