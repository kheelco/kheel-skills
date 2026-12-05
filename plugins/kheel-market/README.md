# kheel-market

Agent skills for market research: who competes for the customer's job, what they are compared on, how each stands,
and how that changes over time.

- **Competitors:** the competitive set seen from the customer's side (the status quo included), each competitor's
  nature, position and placements on the dimensions they are compared on, what we make of each, and where the
  openings are.
- **Profiles:** the facts about the business behind each rival, sourced and dated.
- **Watching:** what each competitor has done since it was last looked at, and which judgements that unsettles.
- **To follow:** segmentation, target customers and personas, which the competitor skills already use where they
  exist.

The skills work with [Kheel](https://kheel.co) or without it. With Kheel connected they keep the work in a space's
competitive landscape; otherwise in Markdown files in the project, a shared document or the chat. Where the work is
kept, and how local files stay tied to Kheel, is the same for every Kheel-aware skill: see
[storage](../../shared/storage.md).

## Skills

| Skill | What it does |
|---|---|
| [competitor-analysis](skills/competitor-analysis/SKILL.md) | Develops and maintains the competitive landscape: the set, each competitor's kind and posture, the dimensions they are compared on (derived iteratively, with rubrics), placements, positions, reads, threats and openings. The skill that judges. |
| [competitor-profile](skills/competitor-profile/SKILL.md) | Fills in the facts about a rival's business (website, founding, headquarters, ownership, funding, revenue, headcount, pricing), each sourced and dated. |
| [competitor-watch](skills/competitor-watch/SKILL.md) | Finds and logs competitors' moves since each was last looked at, or over a given period, and says which reads look stale and which threats to raise. Suits a scheduled task. |

`competitor-analysis` holds the landscape's [format](skills/competitor-analysis/references/format.md) and
[evidence rules](skills/competitor-analysis/references/research.md); the other two skills follow them.

Each skill is a folder under `skills/` holding a `SKILL.md`, a copy of `LICENSE.md`, a copy of the shared
`storage.md` under `references/`, and any other references it needs.

## Licence

Source-available under the [PolyForm Shield License 1.0.0](../../LICENSE.md): free to use, including
commercially, but not to build into a product that competes with it or with Kheel. Each skill folder carries its
own copy of the licence.
