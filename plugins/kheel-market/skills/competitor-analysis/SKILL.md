---
name: competitor-analysis
description: >-
  Use when developing or maintaining a competitive landscape: who competes for the customer's job (the status quo
  included), each competitor's kind, posture and position, the dimensions they are compared on and how each stands on
  them, what we make of each rival now, the threats they pose, and where the openings are. Trigger on "who are our
  competitors", "competitor analysis", "competitive landscape", "compare us with", "how do we stack up", "feature
  comparison", "comparison matrix", "strategy canvas", "positioning map", "what should we compare on", "where are
  the gaps", "white space", "niches", "is X a competitor", "what do we make of X", "threat level", or "review the
  landscape". Also trigger when starting from a loose product idea and asking who else does it. For filling in a
  rival's business facts use competitor-profile; for finding what rivals have done lately use competitor-watch.
---

# Competitor analysis

A **competitive landscape** says who competes for the customer's job, what they are compared on, how each stands,
what we make of each now, and where the openings are, so that decisions about what to build, where to compete and
what to watch rest on something better than a feature list.

It is not a report written once. Competitors move, understanding grows, and the landscape is kept: rivals added and
retired, dimensions sharpened, placements and reads revised with what changed. It is also not market sizing, a
pricing strategy or a sales battlecard; each of those can be made from a landscape, by other work.

Two tests keep it honest:

- **Could the customer choose it instead?** If not, it is not in the set, whatever category it is sold in. If so, it
  is, even if it is a spreadsheet or doing nothing.
- **Would the customer judge by it?** A dimension nobody chooses on is noise, however easy it is to compare.

## Principles

These are recommended practice. People come to competitor analysis for different reasons; recommend the practice,
say once why it helps, and then do what the person asks, well.

- **The customer's options, not the vendor's rivals.** The set is whatever the target customer could hire for the job:
  products, whole categories, and alternatives that are no product at all (doing nothing, doing it by hand, an
  adviser). The status quo is the competitor most often missed and most often lost to. Never a fixed number
  ([set](references/set.md)).
- **Compare on what the customer judges by.** Recommend that each dimension traces to what customers value: a desired
  outcome of their job, a buying concern (price, procurement, trust), or a capability they ask for by name. Where a
  dimension does not trace, record that and carry on. Sometimes features are exactly what customers value, as with
  many technical products; then a feature comparison is the right analysis, and it is done well rather than steered
  away from ([dimensions](references/dimensions.md)).
- **Degree, by rubric.** Each dimension says what none, partial, full and excels look like before much is placed on
  it. "Has it" measures presence; "how well" measures what the customer gets.
- **Evidence, not inference.** Facts are sourced and dated; placements, positions and reads are marked *attested*,
  *inferred* (say from what) or *proposed* while drafting. Unknown is never none: not finding something is not
  evidence that it is absent. Never fill a gap with invented content ([research](references/research.md)).
- **Fair, and ours included.** Our own offering is placed on the same rubric, to the same standard. An analysis in
  which we always win is not believed; where rivals lead is the most useful finding.
- **Iterative by nature.** A loose idea of the product is enough to start. Competitors suggest dimensions; dimensions
  change who counts as a competitor; both are refined as understanding grows. No activity has to be finished before
  another starts, and the work can be entered at any of them.
- **Kept, not written once.** Moves are logged, reads revised with what changed, and each rival has a review cadence
  ([reads](references/reads.md)).
- **Draft freely; commit by agreement.** A rough set, a first handful of dimensions or a grid of guessed placements
  can be drafted without asking and marked as a draft. Changes to the kept landscape (adding or retiring a rival,
  changing a dimension or its rubric, revising a read, raising a threat) are proposed in the conversation, with why,
  and written once the person agrees.

## Where it is kept

With Kheel connected, the landscape is the space's competitive landscape, assume it. Without Kheel it is a set of
Markdown files, a shared document or the chat. Choosing the place, the organisation and the space, and keeping local
files tied to Kheel, follow [storage](references/storage.md); the landscape's shape in files, and how each part maps
to Kheel's records, is in [format](references/format.md).

## Activities

These are things the analysis does, not a sequence. Enter wherever the person is, do only what the task needs, and
come back to any of them as the landscape develops. A first pass can be a rough set and five dimensions.

1. **Name the task.** A question about one rival; starting a landscape from a rough product idea; adding or revising a
   rival; deriving or refining dimensions; placing competitors; reading them; finding openings; reviewing; rendering
   or syncing. A question about one rival wants an answer in the chat, not a pass over the method.
2. **Find the landscape.** Locate it ([storage](references/storage.md)). In Kheel, read it first with
   `kheel_landscape_get` *without* `includeMatrix`: its competitors, dimensions, segments, target customers, personas
   and what needs attention. The comparison on a real landscape can be too large for one tool result, so get it only
   when an activity needs it, narrowed by segment, target customer or `competitorIds`; use `kheel_competitors_list`
   for the register. In files, read the landscape file and the competitor files, and any glossary, job topology or job maps
   beside them. If there is none, start one where the storage reference says.
3. **Frame, as far as is known.** The decision the analysis serves; ours (the offering, or the idea of one); the job
   and its executor, from a job topology if there is one; the target customers or segments in view. Record what is
   unknown rather than requiring it. Target customers, segments and personas are used where they exist; where they
   do not, propose provisional stand-ins and record them as such.
4. **Find or revise the set** ([set](references/set.md)). From the customer's side: alternatives, categories, direct,
   adjacent and emerging rivals; each with its kind and posture. Confirm additions and removals with the person
   before researching deeply.
5. **Derive or revise the dimensions** ([dimensions](references/dimensions.md)). From what the competitors offer,
   what customers say and any job map: name each, trace it where possible, write its rubric, group it, and rate its
   importance overall and for each target customer. A new dimension can bring new competitors into view, and a new
   competitor new dimensions: loop back to the set when that happens.
6. **Research and place** ([research](references/research.md)). For each competitor in view: its position (promise,
   how it wins, strengths, weaknesses, heading) and its placement on each dimension that applies, from primary sources
   and customer voice, each dated and cited. Leave the business facts to `competitor-profile` and recent moves to
   `competitor-watch`, or do them here if the person wants one pass.
7. **Calibrate** with the person before synthesis: show the grid and the positions, take corrections, re-check any
   correction that contradicts a source.
8. **Read each rival** ([reads](references/reads.md)): what we make of it now, its threat level, what changed since the
   last read; raise the threats that follow, and close those dealt with.
9. **Find openings** ([openings](references/openings.md)): dimensions open among the rivals, niches (high to a target
   customer and open), crowded ground, and real white space told apart from graveyards.
10. **Check** ([review](references/review.md)) what changed and its neighbourhood, list the open questions, then
    **propose, agree, write**, and **render or sync** ([format](references/format.md)). Loop back to whatever the
    findings unsettle.

### When to stop

A landscape is **provisionally complete** for the decision in hand when the set has been looked at from the
customer's side (status quo included), each dimension in use has a rubric and a recorded trace (or a recorded lack of
one), ours and every rival in view are placed on the dimensions that matter most, each rival in view has a current
read, the openings have been looked for, and the open questions that could change a read or an opening are recorded.
Stop there. A landscape is never finished; keeping it is the work.

When the market is large, take it one segment or one target customer at a time.

## Changing the landscape

| Change | What it touches |
|---|---|
| **Add a competitor** | Its kind, posture, segments and target customers; its placements on the dimensions that apply (unknown until assessed); a first read. A new rival may suggest new dimensions. |
| **Retire a rival** | Judge it not relevant with a new read, which keeps its history and takes it out of counts and openings; delete only one registered by mistake. Openings judged without it may close or open. |
| **Change kind or posture** | Its read, which was formed on the old view; segments it sits in. |
| **Add a dimension** | Its rubric before placements; its trace; importance overall and per target customer; the segments it applies in; placements for ours and the rivals in view. Openings change. |
| **Change a rubric** | Every placement on that dimension, each re-judged against the new levels, not carried over. |
| **Split or merge dimensions** | Placements and target customers' ratings redistributed one by one; notes that cite the old name. |
| **Retire a dimension** | Its placements and ratings go with it; any opening or read that rested on it. |
| **Change a placement** | Its note and source; openings and standing on that dimension; possibly the rival's read. |
| **Revise a read** | A new read, never an edit of a past one: statement, threat level, what changed. Correct the wording of the current read only for a slip, not a change of view. Threats may be raised or closed. |
| **Raise or close a threat** | A threat is closed as addressed (something of ours changed) or withdrawn (it turned out not to matter), with why; deleted only if raised by mistake. |

A rubric changed and placements left as they were is worse than no rubric, because it now looks deliberate.

## Alongside other work

- **competitor-profile** fills the facts about each rival's business; **competitor-watch** finds and logs moves. Both
  feed this skill, which judges: a watch finding that unsettles a read or a placement comes back here.
- **Job topology and job maps** (the `job-topology` and `job-map` skills of kheel-analysis), where they exist, say
  whose job the market is about and supply desired outcomes for dimensions to trace to. The skill works without them;
  recommend them when dimensions keep drifting into features nobody asked for.
- **Glossary.** Competitor, dimension and segment names, and the nouns in dimensions and positions, should be the
  domain's words; a dimension that cannot be named cleanly is often a missing term.
- **Segments, target customers and personas** have skills of their own to follow; until then this skill uses them where
  they exist and creates provisional ones only as far as the comparison needs.

## Reference

| File | Holds |
|---|---|
| [references/set.md](references/set.md) | The competitive set: kinds, postures, finding competitors from the customer's side, ours, segments, and errors to watch for |
| [references/dimensions.md](references/dimensions.md) | Dimensions: deriving them, tracing them to what customers value, rubrics, groups, importance, and errors to watch for |
| [references/research.md](references/research.md) | Sources, evidence marks, placements, positions, and calibrating with the person |
| [references/reads.md](references/reads.md) | Reads, threat levels, threats and keeping the landscape current |
| [references/openings.md](references/openings.md) | Open dimensions, niches, crowded ground, white space and graveyards |
| [references/review.md](references/review.md) | Reviewing a landscape: the checks, their order and reporting |
| [references/format.md](references/format.md) | The landscape in files, drafts, renderings, and the mapping to Kheel's records |
| [references/storage.md](references/storage.md) | Where the work is kept, choosing the Kheel organisation and space, and front matter (shared by all Kheel-aware skills) |
