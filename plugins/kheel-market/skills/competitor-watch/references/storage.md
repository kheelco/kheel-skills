# Where the work is kept

Shared by every Kheel-aware skill in this marketplace. The canonical copy is `shared/storage.md` at the root of
the kheel-skills repository; each skill that uses it carries an exact copy as `references/storage.md`, so it travels
with the skill however it is installed. Change the canonical copy and copy it out again; never edit a copy alone.

A skill says what it keeps (its records and their shape) in its own format reference. This file says where they
are kept, how the place is chosen, and how a local copy stays tied to Kheel.

## The five places

A skill works with what is available and tells the person where it is keeping things.

| Place | Persists | Suits | Shape |
|---|---|---|---|
| **The chat** | No | A quick look, a question, a first rough pass | Tables and lists in the reply |
| **A document** | Yes, for people | Sharing with a team that has neither a repository nor Kheel | The skill's records as one document (an artifact, or a page in a connected document tool) |
| **Files in a repository** | Yes, versioned | Working beside code or other analysis (a glossary, job maps) | Markdown files in the shape the skill's format reference gives |
| **Kheel** | Yes, as linked records | The usual case when Kheel is connected: its views, comparisons, briefs and attention signals | The space's records, through the Kheel MCP tools |
| **Repository and Kheel** | Both | Local working copies that stay tied to Kheel | The repository's files, each carrying the Kheel ids and stamps of the records it holds (*Front matter*, below) |

The chat keeps nothing: when the work there is worth keeping, say so once and offer a place. A document and plain
files hold no ids; they move into Kheel later by import (*Moving between places*).

## Choosing the place

1. **Look for what is there already.** Files of the skill's shape in the project; front matter naming a Kheel space;
   a place the project's memory or instructions (`CLAUDE.md`, `AGENTS.md`) name; what the person said earlier in the
   conversation. What is there already wins: carry on where the work is.
2. **Detect Kheel.** Kheel is available when its MCP tools are (`kheel_organisations_list` and the tools of the
   section the skill needs) and an organisation reported as available over MCP has a space with that section on
   (*Choosing the organisation and space*).
3. **With Kheel available, assume it.** Keep the work in Kheel. Where the project already holds the skill's files,
   or the person works in a repository and wants copies beside their other analysis, keep both (*Repository and
   Kheel*).
4. **Without Kheel**, keep the work in files when the session has a project folder, and in the chat otherwise,
   offering a document when the work grows.
5. **When you cannot tell, ask once**: name the places that are open and recommend one. Then say where the work is
   being kept, in one line, and keep it there.

A question about one record, or a quick look, needs no place: answer in the chat, and offer to keep the result.

## Choosing the organisation and space

Every Kheel tool other than the organisation tools names a space, or a record by its id. Choose the space once, at
the start of the work, and keep to it.

1. **Call `kheel_organisations_list`.** It lists the organisations the person belongs to and whether each is available
   over MCP; one that is not available says which grant is missing (an active plan, MCP enabled on the organisation,
   MCP access for the member). Use only available organisations.
2. **Choose the organisation.** If the local files' front matter, the project's memory or instructions, or the person
   names one, use it. If exactly one is available, use it. Otherwise ask, listing the available ones by name.
3. **Call `kheel_organisation_get`** for it. It lists the spaces, with whether each has its landscape and its research
   on.
4. **Choose the space** among those with the section the skill needs on (the landscape, for the market skills). If
   front matter, memory, instructions or the person name one, use it. If exactly one qualifies, use it. Otherwise ask,
   listing them by name, and say which spaces were left out because the section is off.
5. **Confirm in one line** which organisation and space the work is going to (*Keeping the landscape in Kheel: Acme /
   Booking products*), and record the choice where the next session will find it: in the front matter of the
   local files when there are any, otherwise by suggesting a line in the project's memory or instructions.

Never guess between two organisations or two spaces with similar names, and never take an id from anywhere but a
Kheel read. A space named in front matter that the person can no longer reach, or whose section is now off, is a
finding: say so and ask, rather than choosing another silently.

## When Kheel is not available

Say why in one line, and carry on with the next place down:

- **No Kheel tools in the session**: the connector is not connected. Work in files or the chat; mention once that
  connecting Kheel would keep the work as linked records.
- **No organisation available over MCP**: name the missing grant `kheel_organisations_list` reports. A member who
  can change it does so in Kheel.
- **No space with the section on**: a member turns the section on for a space in Kheel; the tools cannot.
- **A tool fails mid-work**: keep what was drafted in the chat or in files, say what was and was not saved, and
  never report as saved what the tool refused.

## Working in Kheel

- **Read before saving.** Read the records a save will touch, and take every id from that read.
- **Draft in the conversation; save by agreement.** Propose what will be saved, in the chat, and call the save once
  the person agrees. Kheel keeps no draft state: what is saved is live for everyone in the space.
- **Stamps.** Every record's read, row and save gives its stamp (`st_<id>_<n>`), which moves with every change. Pass
  the stamp a record was read with to its save where the tool takes one. A save refused with CONFLICT wrote nothing:
  read the record again, merge, show the person what changed if it touches what they agreed, and save again.
- **All or nothing.** A refused save changes nothing and names the field. Correct it and send the whole save again.
- **Deletes and retirements take two steps.** Call without `confirm` to see what would go, tell the person, and
  confirm only on their say-so. Prefer the record's own way of stepping back (a rival judged not relevant, a threat
  closed) to a delete.
- **What only members do.** Some steps are left to members in the Kheel application (the tool descriptions say
  which). Tell the person what to do there rather than working around it.

## Repository and Kheel

Local files are working copies of Kheel records. Kheel is the record of what is agreed; the files are where it is
read, argued with and diffed beside the rest of the analysis.

### Front matter

A file that holds one record carries the binding in its YAML front matter. A file that holds several records (a
landscape's dimensions, say) carries the space in its front matter and each record's binding in a YAML block
directly under that record's heading, as the kheel-analysis skills do for synced entries.

````markdown
---
kheel:
  organisationId: 12
  spaceId: 34
  kind: competitor
  id: 567
  stamp: st_567_8
  syncedAt: 2026-12-03
---

# Acme Privacy
…
````

| Key | Holds |
|---|---|
| `organisationId` | The organisation, from `kheel_organisations_list`. |
| `spaceId` | The space, from `kheel_organisation_get`. |
| `kind` | The kind of record the file or entry is bound to, in the skill's words (`competitor`, `dimension`). Left out for a file that only names the space. |
| `id` | The record's id, as a Kheel save or read returned it. |
| `stamp` | The record's stamp when it was last pulled or pushed. |
| `syncedAt` | The date of that pull or push. |

Under a heading, the block holds `kind`, `id`, `stamp` and `syncedAt`; the space comes from the file's front matter.
A skill's format reference may add keys of its own beside `kheel:` (a review date, say); they are the file's, not
Kheel's.

**Never invent an id or a stamp.** A record that Kheel has not seen has no `kheel` block, or a block with only the
space: the save that creates it returns its id and stamp, and only then are they written. A copied file keeps its
binding only if it is the same record; a file that has become a different record loses its `id`.

### Pulling and pushing

- **Before editing a local copy**, check whether it is behind: list the records with the ids the files hold (lists
  take ids to check the stamps of kept copies) and compare stamps. Pull any that moved before changing them.
- **Pushing** saves the agreed change to Kheel with the stamp from the front matter, then writes the stamp and date
  the save returns back to the file in the same sitting. A file pushed but not updated will conflict next time.
- **On a conflict**, neither side wins by default: pull the Kheel record, show the person what differs from the local
  change, merge what they agree, and push again.
- **A record deleted in Kheel** whose file still carries its id is a finding: ask whether to delete the file or
  re-create the record (a new id).
- **Push whole records, or the fields that changed.** Kheel saves change only the fields given; `null` clears one. A
  field left out of a local file is not a request to clear it.

## Moving between places

Work moves up when it is worth keeping: from the chat to a document or files, from a document or files into Kheel.

- **Into Kheel**: choose the space, read what it holds already, match local records to existing ones by name (and
  ask where a match is doubtful), save in the order the skill's format reference gives (records that others name come
  first), and, when the files stay, write each returned id and stamp into them.
- **Out of Kheel**: read the records (and, where the skill names one, use its brief or export tool) and write them
  in the skill's file shape, with front matter when the files are to stay tied.
- **Say what did not move.** Anything one place holds that the other has no field for goes into a note on the
  nearest record, never dropped silently.
