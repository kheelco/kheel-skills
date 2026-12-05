# Format, rendering and where it lives

Shared by the market skills: `competitor-profile` and `competitor-watch` write into the same files and records.

The landscape has one shape whether it is kept in Kheel or in files: the files below are in the shape of Kheel's
landscape records, so a landscape moves between them without loss. Where it is kept, and how files stay tied to
Kheel, is in [storage](storage.md).

## In files

A landscape file and one file per competitor (ours included), in a folder for the market:

```
market/
├── landscape.md            # frame, segments, target customers, personas, dimensions, comparison, openings
└── competitors/
    ├── our-booking-app.md  # one file per competitor, named after it
    ├── clinicbook.md
    └── phone-and-diary.md
```

### The landscape file

````markdown
---
kheel:
  organisationId: 12
  spaceId: 34
---

# Landscape: booking software for small clinics

One or two paragraphs of orientation: the market in view, the decision the analysis serves, what is deliberately out.

## Frame

- **Decision:** Whether to build a waiting-list feature or a practice-management integration first.
- **Ours:** Our booking app (in force); Our booking app Pro (planned).
- **Job:** Keep the clinic's appointment book full, for the practice manager. From the
  [job topology](../analysis/job-topology.md#keep-the-appointment-book-full).
- **Target customers in view:** Single-practitioner clinics; Group practices.
- **Open:** Whether hospital outpatient clinics are in scope.

## Competitors

| Competitor | Kind | Posture | Segments | Threat | Read |
|---|---|---|---|---|---|
| **[Our booking app](competitors/our-booking-app.md)** | Ours | | Self-serve tools | | |
| **[ClinicBook](competitors/clinicbook.md)** | Offering | Direct | Self-serve tools | High | Wins on price and set-up; behind on cancellations. |
| **[Phone and diary](competitors/phone-and-diary.md)** | Alternative | Incumbent | | Medium | What most single practitioners use; free, and good enough until volume grows. |

## Dimensions

| Dimension | Group | Importance | Traces to |
|---|---|---|---|
| **[Fills cancelled slots](#fills-cancelled-slots)** | Getting it done | High | Outcome: minimise the time a cancelled slot stays empty |
| **[Entry price](#entry-price)** | Buying and setting up | Medium | Buying concern: entry price |

### Fills cancelled slots

```yaml
kind: dimension
id: 901
stamp: st_901_3
syncedAt: 2026-12-03
```

- **Group:** Getting it done
- **Importance:** High
- **Applies in:** all segments
- **Traces to:** Outcome: minimise the time a cancelled slot stays empty (job map, *Keep the book full*, Modify).
- **Rubric:**
  - None: cancellations leave a gap until staff notice.
  - Partial: staff are alerted and offer the slot by hand.
  - Full: the slot is offered automatically to a waiting list.
  - Excels: offered automatically and usually filled within the hour, with evidence of it.

## Comparison

| Dimension | Our booking app | ClinicBook | Phone and diary |
|---|---|---|---|
| Fills cancelled slots | Partial | None | None |
| Entry price | Full | Excels | Excels |

(Notes and sources for each placement are in the competitor's file.)

## Segments

### Self-serve tools

- **Description:** Products a clinic signs up for and sets up without talking to anyone.
- **Status:** provisional

## Target customers

### Single-practitioner clinics

- **Description:** One clinician, often with no receptionist; books between appointments.
- **Personas:** Clinician-owner (decides, uses); Practice manager (evaluates, uses).
- **Priorities:**
  - Fills cancelled slots: High (Clinician-owner) — every empty slot is lost income. *Inferred from reviews.*
  - Entry price: Medium (Clinician-owner)
- **Status:** provisional

## Personas

### Clinician-owner

- **Description:** The clinician who owns a small practice and runs it between patients.
- **Goals:** …
- **Wants:** …
- **Concerns:** …
- **Based on:** 12 app-store reviews, 2026-11. Assumed.

## Openings

- **Niche:** Fills cancelled slots, for Single-practitioner clinics: rated high, no rival going after them meets it
  fully. No graveyard found; three reviews ask for it. *Proposed.*

## Open questions

- Open: …
````

- **Competitors** is a summary: one row per competitor, ours first, then rivals by threat level. Kind, posture,
  segments and the read's first sentence come from the competitor's file, which is authoritative; a row and a file
  that disagree are a defect.
- **Dimensions** has a summary table and a `###` entry per dimension, in the groups' order. The entry is authoritative.
  The rubric is required before placements rely on it; **Traces to** uses the four forms in
  [dimensions](dimensions.md) (*Outcome*, *Buying concern*, *Capability valued*, *Not traced*).
- **Comparison** has a row per dimension and a column per competitor, ours first. Cells hold the support level only
  (None, Partial, Full, Excels, or blank for unknown); the evidence is in each competitor's file. It is derived from
  the competitor files and rewritten when they change.
- **Segments**, **target customers** and **personas** have a `###` entry each. Their own skills, when they exist, own
  their detail; until then, mark entries proposed by this skill `provisional`.
- Under each `###` heading of a synced landscape comes its YAML block (`kind`, `id`, `stamp`, `syncedAt`), as
  [storage](storage.md) says.

### A competitor file

````markdown
---
kheel:
  organisationId: 12
  spaceId: 34
  kind: competitor
  id: 567
  stamp: st_567_8
  syncedAt: 2026-12-03
reviewed: 2026-12-03
reviewCadence: quarterly
---

# ClinicBook

- **Kind:** Offering
- **Posture:** Direct
- **Segments:** Self-serve tools
- **Target customers:** Single-practitioner clinics
- **Keeper:** Sam

One or two sentences on what it is.

## Facts

As at 2026-11-28.

- **Website:** https://clinicbook.example
- **Legal name:** ClinicBook Ltd
- **Founded:** 2019
- **Headquarters:** Wellington, New Zealand
- **Ownership:** Venture-backed
- **Capital raised:** NZ$4.5m (seed, 2022)
- **Headcount:** 28
- **Pricing model:** Per practitioner, monthly
- **Entry price:** NZ$29 per practitioner per month
- **Sources:** Companies Office, read 2026-11-28; pricing page, read 2026-11-28; headcount from LinkedIn company
  page, 2026-11-28 (*inferred*: LinkedIn counts are approximate).

## Position

- **Promise:** Online booking a clinic can set up in ten minutes.
- **How they win:** Price and speed of set-up; reviews praise the onboarding.
- **Strengths:**
  - …
- **Weaknesses:**
  - …
- **Heading:** Hiring integration engineers (job posts, 2026-11): likely moving towards practice-management
  integrations. *Inferred.*

## Placements

| Dimension | Support | Note |
|---|---|---|
| Fills cancelled slots | None | Documentation says cancellations notify staff only (help centre, read 2026-11-28). |
| Entry price | Excels | Lowest entry price in view (pricing page, 2026-11-28). |

## Read

**Threat: High.** Formed 2026-12-03.

Wins the price-sensitive single practitioner on set-up and price, where we lose most trials. Behind us on filling
cancelled slots, which that customer rates high. Watch its integration hiring.

*Changed:* first read.

### Past reads

- 2026-09-01, Medium: …

## Threats

- **Open:** Undercuts our entry price by 40% for single practitioners. *Evidence:* pricing pages, 2026-11-28; two lost
  trials citing price (sales notes, 2026-11).

## Moves

| Date | Type | Description | Amount | Source |
|---|---|---|---|---|
| 2026-10-14 | Pricing | Cut the entry plan from NZ$39 to NZ$29. | NZ$29 | Pricing page, archived 2026-10-15 |
| 2022-06-01 | Capital | Seed round. | NZ$4.5m | Press release, 2022-06-01 |

## Notes

- Open: …
````

- The file is named after the competitor in lower case with hyphens. A renamed competitor keeps its file's binding;
  rename the file and the links to it.
- **Ours** has kind, segments, target customers, a description, position and placements only: no posture, facts,
  read, threats, moves or keeping.
- `reviewed` is the date the competitor was last looked at (the later of its current read and its last
  confirmation); `reviewCadence` is one of `monthly`, `quarterly`, `twice-yearly`, `annually`, `none`. Without Kheel,
  these are how `competitor-watch` knows where to start; with Kheel, Kheel derives them and the file mirrors them.
- **Facts** carry one as-at date for the set; a fact true at another date says so in **Sources**.
- **Read** is the current read; past reads are kept below it, newest first, and never edited.
- **Threats** are listed open first, each with its status (*Open*, *Addressed: why*, *Withdrawn: why*).
- **Moves** are listed newest first, with the date each happened (not when it was reported).

### Drafts

A draft has the same shape, kept apart from the agreed landscape (a `.draft.md` beside the file, or the chat). In a
draft, each placement note, position field, read and opening whose status is not attested starts or ends with its
mark (*Inferred: …*, *Proposed*). When the person agrees them, the marks are removed and material doubt stays as open
questions.

## In Kheel

Each part of the landscape is a Kheel record of the space; read the landscape first (`kheel_landscape_get` without
`includeMatrix`), and take every id from that read. Get the comparison (`includeMatrix`) only when an activity needs
it, narrowed by segment, target customer or `competitorIds`: on a real landscape the whole matrix can be larger than
one tool result.

| In files | In Kheel | Tools |
|---|---|---|
| Landscape file, front matter | The space | `kheel_organisation_get` |
| Frame | No record of its own. The decision can be recorded as a Kheel decision where the space uses them; with files beside Kheel, the frame stays in the landscape file | `kheel_decision_save` |
| Competitor: kind, posture, segments, target customers, description | Competitor | `kheel_competitor_save`, or `kheel_landscape_save` for many at once |
| Facts | Competitor `facts` (one `asAt` for the set; sources in `facts.notes`) | `kheel_competitor_save` |
| Position | Competitor `position` (`promise`, `howTheyWin`, `strengths`, `weaknesses`, `heading`) | `kheel_competitor_save` |
| Placements | Placements (`support`, `note`) | `kheel_competitor_save` `placements`, or `kheel_ratings_save` for a grid |
| Read | Read (`statement`, `threatLevel`, `changed`); confirming is `confirmRead` | `kheel_competitor_save` |
| Threats | Threats (`concern`, `evidence`, `outcome`, `why`) | `kheel_competitor_save` `threats`; `kheel_threats_list` |
| Moves | Moves (`occurredOn`, `type`, `description`, `amount`, `source`) | `kheel_competitor_save` `moves`; `kheel_moves_list` |
| `reviewed`, `reviewCadence`, keeper | `accountedTo` (derived), `reviewCadence`, `keeperId` | `kheel_competitor_save` |
| Dimension: group, importance, applies in | Dimension (`group`, `importance`, `segments`; order by `afterId`) | `kheel_dimension_save`, or `kheel_landscape_save` |
| Rubric and **Traces to** | Dimension `description`: the trace on its first line (*Traces to: …*), then the rubric, one line per level | `kheel_dimension_save` |
| Segment | Segment | `kheel_segment_save` |
| Target customer: personas and their roles, priorities | Target customer (`personas` with decides, evaluates, champions, uses, resists; `priorities` with importance, personas and note) | `kheel_target_customer_save` |
| Persona | Persona (`description`, `goals`, `wants`, `concerns`, `basedOn`, `confirmed`) | `kheel_persona_save` |
| Comparison, openings | Derived: placements, open dimensions, niches and standing | `kheel_landscape_get` with `includeMatrix`, narrowed; `kheel_landscape_brief` |
| Evidence marks | No field: the mark starts the note or text (*Inferred: …*) | |
| `provisional` | No field: say so in the description | |

Kheel's own values are in capitals (`OFFERING`, `DIRECT`, `PARTIAL`, `HIGH`, `QUARTERLY`, `PRICING`); the files use
the same words in sentence case.

**Order of saving.** Records that others name come first: segments and personas, then dimensions, then target
customers (whose priorities name dimensions and personas), then competitors (which name segments and target
customers); `kheel_landscape_save` applies a batch in that order and lets later items name earlier ones by key.
Placements, positions, facts, reads, threats and moves are saved per competitor afterwards
(`kheel_competitor_save`, or `kheel_ratings_save` for placements across many).

**Retiring.** A rival that has stopped mattering gets a new read judged not relevant; deleting a competitor
(`kheel_landscape_delete`) takes its history with it and is only for one registered by mistake, confirmed by the
person. Choosing which of ours is in force is left to the Kheel application.

## Rendering

**Default to the chat.** Most questions want a table and a sentence, not a file.

| Shape | Good for |
|---|---|
| **The set table** | Competitor, kind, posture, why it is in the set. For confirming the set. |
| **The comparison** | Dimensions down, competitors across, support in the cells; narrowed to a segment or a target customer. The strategy canvas as a table. |
| **A value curve** | The comparison drawn as lines across the dimensions, one per competitor (Mermaid `xychart-beta`, or a chart in a document), with support mapped none 0 to excels 3 and unknown left as a gap. |
| **A positioning map** | Two dimensions as axes, competitors in quadrants; in Kheel, `kheel_landscape_brief` with `x` and `y`. Say which two dimensions and why. |
| **A competitor card** | One competitor's position, read, threats and key placements, for a meeting. |
| **Openings** | Each opening with its kind, the target customer, the rivals it is judged over, and its evidence. |
| **A brief** | The landscape for someone outside the work; in Kheel, `kheel_landscape_brief`. |

## Where it lives

In a `market/` folder in the project, beside other analysis where there is any (`market/landscape.md`,
`market/competitors/`). Ask if that is not evident, or if the project keeps analysis elsewhere.
