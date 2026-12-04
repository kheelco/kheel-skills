# Reads, threats and keeping current

## The read

A **read** is what we make of a rival now: a short statement, a threat level, and what changed since the previous
read. It is the judgement the rest of the landscape informs.

- **Statement.** Two to five sentences: who it is to us, where it beats us and where we beat it, on the dimensions
  that matter to the target customers in view, and what to do or watch. Name the evidence the judgement leans on.
- **Threat level.** Judged now:

  | Level | Means |
  |---|---|
  | **High** | A serious threat: it wins customers we want, or will. |
  | **Medium** | A moderate threat. |
  | **Low** | A minor threat. |
  | **Not relevant** | It no longer matters. It leaves the counts, comparisons and openings, and its history stays. |

- **Changed.** What moved since the last read: a move, a new placement, a correction, a change of our own.

Reads are never edited after the fact. A change of view is a new read, which becomes current; the old one stays in the
history. Correct the wording of the current read only for a slip that does not change the judgement.

A rival with no read has no threat level and is unread: read every rival in view before relying on the landscape.

**Confirming a read** says it is still current after looking: no moves, nothing that changes the judgement. It
counts as looking at the rival for keeping (below), without a new read. Confirm only after looking, never to clear an
attention signal.

## Threats

A **threat** is a specific concern a rival raises: one line, with its evidence. *They now fill cancelled slots
automatically, and our top target customer rates that high.* A threat stays open until it is closed:

- **Addressed**: something of ours changed in light of it (say what).
- **Withdrawn**: it turned out not to matter (say why).

A threat raised by mistake is deleted; one dealt with is closed, so the history shows what was done. A rival read as
high with no open threat is a finding: either there is a concern to name, or the level is too high.

## Keeping the landscape current

Each rival is looked at on a cadence, and its moves are logged as they happen (`competitor-watch` finds them).

- **Keeper.** Who keeps the rival current. Optional; useful in a team.
- **Review cadence.** Monthly, quarterly, twice yearly, annually or none. Direct and incumbent rivals usually quarterly
  or more; emerging ones often; categories and alternatives annually.
- **Accounted to.** When the rival was last looked at: the later of its current read and its last confirmation.
- **Behind.** A move is dated after it was last accounted to: the read may be stale.
- **Due.** Its cadence has lapsed since it was last accounted to.

In Kheel, these are derived for you (`kheel_landscape_get`, `kheel_competitors_list` with `attention`), with the
reasons a rival needs attention: unread, behind, due, high with nothing open, high but competing for none of the
segments or target customers ours do, and leading ours on a dimension of high importance. In files, the competitor's
front matter carries `reviewed` and `reviewCadence`, and the moves table carries the dates
([format](format.md)).

When a rival is behind, read its moves since it was last accounted to, and either revise the read (with what changed)
or confirm it.
