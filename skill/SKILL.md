---
name: askf
description: Builds or refreshes an AI Semantic Knowledge Layer (ASKL) for a database using the ASKF (AI Semantic Knowledge Framework) methodology. Inspects live database schema and metadata, reconciles it against any existing data models or data dictionaries, infers business meaning where naming is genuinely obvious, tags every claim Confirmed, Inferred, Verified, or Flagged, and asks the human to confirm anything ambiguous rather than guessing. Use this whenever someone wants a database to be queryable by AI with low hallucination risk, mentions building a semantic layer, knowledge layer, or "AI data dictionary," wants Claude to genuinely understand a database or warehouse before answering questions on it, or says things like "run ASKF," "build my ASKL," "generate the AI semantic knowledge layer," or "document this database so AI can query it accurately." Also trigger when someone asks Claude to catalog, document, or profile a database for future AI-assisted querying, even if they never mention ASKF by name.
license: MIT
---

# ASKF Discovery

This skill runs the ASKF methodology against a specific database and produces (or refreshes) an ASKL: a small set of markdown files that let an AI answer questions about that database accurately, with a visible trail of what's confirmed fact versus what's still an educated guess.

Read `references/ASKF-Framework.md` in full before doing anything else. It's short, and it defines every term this skill uses: the six-part ASKL structure, the Confirmed / Inferred / Verified / Flagged tagging system, and the reasoning behind each step below. This file tells you *how* to execute the methodology in a live session; the reference file tells you *why* it's structured this way.

## Before you start

- **Figure out how you'll read the database's structure.** This skill is database-agnostic on purpose. Use whatever's available in the session: a database connector or MCP tool, a SQL client, system-catalog or information-schema-style queries, or a data-warehouse-specific metadata command. Don't assume a specific platform or SQL dialect; adapt to what's actually connected.
- **Confirm where the output should live.** Ask if it isn't already obvious from context. An ASKL is project-specific, so it belongs in that project's own files, not inside this skill.
- **Check for an existing ASKL.** If the target project already has one (look for a `domain-overview.md` plus pillar files, or ask), this is a refresh, not a build from scratch. Skip straight to the parts of the workflow below that touch what's actually changed.
- **Respect any access constraints already in place.** If the project's own instructions say read-only, or restrict what can be queried, honor that. This skill only ever needs to read schema metadata and small samples of data, never to modify anything.

## The workflow

Work through these steps in order. Steps 1 through 4 are about establishing facts before you interpret anything; steps 5 onward are about building meaning on top of those facts without pretending to be more certain than you are.

1. **Gather existing documentation, if any.** Before touching the live database, ask whether a data model, ERD, existing data dictionary, or reference docs already exist for it, and read them if so. Treat everything in them as a candidate starting draft, not ground truth. Documentation drifts from live systems more often than people expect, so don't skip the reconciliation step later just because a document looks authoritative.

2. **Connect and inspect the live database.** Enumerate at the database and schema level first, before tables and columns. If anything there is surprising, a schema exists but isn't documented anywhere, or a documented or planned schema doesn't actually exist, say so immediately in the same reply, don't wait for a later summary or fold it into the batched questions in step 7. Schema-level surprises are rare and change what the rest of the pass even covers, so they're worth calling out the moment they're found, unlike table and column-level surprises, which are numerous and fine to batch. Then enumerate tables, views, columns, data types, primary and foreign keys, row counts, and a small set of representative sample values per column (a handful of distinct values is usually enough; you're looking for patterns, not a full export). Pull only what you need to understand structure, never bulk data.

3. **Build the Inventory.** Record what you found in step 2 as plain, uninterpreted fact. This is the one part of the ASKL that's entirely Confirmed by construction, it came straight from the database's own metadata. Use `assets/templates/inventory.md` as the starting structure, one entry per table or view.

4. **Reconcile.** Compare what any existing documentation (step 1) claimed against what live inspection (steps 2-3) actually shows. Where they agree, you've got a head start on meaning, carry it forward into step 5 as a draft. Where they disagree, or documentation describes something that no longer exists (or vice versa), don't silently pick a side. Flag it as a discrepancy for the human to resolve.

5. **Attempt inference.** For everything not already resolved by reconciled documentation, look at table names, column names, and the sample values you gathered, and attempt to work out what each thing means in business terms. Only do this where it's genuinely obvious, a column called `enrollment_date` of type DATE doesn't need a guess flagged as uncertain. A column called `status_cd` with values you can't confidently map to real-world meaning does.

6. **Flag ambiguity instead of guessing.** Anything you can't confidently resolve through reconciliation or inference goes on a list rather than into the ASKL as a confident claim. It's fine, expected even, for this list to be non-trivial on a first pass through an unfamiliar database.

7. **Ask, in batches.** Group the flagged items into a short, organized set of questions rather than interrupting the human one at a time. Cluster related questions together (e.g., all the ambiguous status/flag columns in one group, all the unclear join relationships in another) so answering feels like one conversation, not an interrogation.

8. **Tag and write.** Write everything into the appropriate pillar file using the templates in `assets/templates/`, tagging each entry Confirmed, Inferred, Verified, or Flagged per the rules in `references/ASKF-Framework.md` Section 4. Anything sourced from existing documentation or your own inference gets tagged Inferred with a short note on where it came from (e.g., "source: existing data dictionary" or "source: naming convention"), never Verified, until a human explicitly confirms it. When you asked a direct question and got a real but non-specific or reframed answer, one that doesn't actually confirm or deny the thing you asked, tag it Flagged rather than stretching it into Verified or leaving it as a plain Inferred guess. Worked Examples are the one pillar that's always Verified by definition, since a human validates a query before it goes in, so don't add a worked example on your own initiative; propose it and let the human confirm it works before tagging it Verified. Before moving on from a schema or subject-area pass, make sure at least one candidate Worked Example has been proposed and run for it. This pillar is the easiest one to silently skip under time pressure since it needs an extra round trip the others don't, and it's the one with the most anti-hallucination value per entry, so don't leave it purely to initiative.

9. **Summarize and hand back.** When you've gone as far as you can without more input, tell the human plainly: what's now Confirmed, what's Inferred and worth a look when they have time, what's Flagged and needs a follow-up question, and what specifically you need answered before you can keep going. Don't bury this in the files, say it in the conversation.

For a database with multiple schemas or a large number of tables, run through this workflow one schema or subject area at a time rather than attempting the whole thing in one pass, appending into the same ASKL as you go rather than starting a new one per schema. Each pass stays reviewable and later passes can build on what earlier ones already established.

## Writing the output files

Copy the templates from `assets/templates/` into the target project, one file per pillar plus Inventory plus the Domain Overview:

- `domain-overview.md`
- `inventory.md`
- `meaning.md`
- `logic.md`
- `trust-and-boundaries.md`
- `worked-examples.md`
- `ai-operating-instructions.md`

Keep entries short and structured, matching the templates, rather than long prose. This is what makes the ASKL cheap to load directly into context and easy to skim, which is the whole point (see `references/ASKF-Framework.md` Section 6 for the reasoning). For `ai-operating-instructions.md`, don't leave it generic boilerplate, adapt the AI Behavior Rules in `references/ASKF-Framework.md` Section 5 to anything specific this database actually needs (e.g., a particular sensitivity classification scheme, a particular convention for resolving ambiguity).

## What not to do

- Don't mark something Verified because it seems obviously right. Obvious and confirmed are different things; that's the entire reason the tagging system exists. If you're confident, say so in the Inferred entry's notes, but leave the tag as Inferred until a human signs off.
- Don't tag a non-answer as Verified, or quietly drop it. If a direct question gets a real but non-specific or reframed response, one that doesn't actually confirm or deny the thing you asked, that's Flagged, not Verified and not Inferred.
- Don't leave an old and a new version of an entry sitting side by side when something changes. Replace it in place; appending creates duplicates that need a manual cleanup pass to catch later.
- Don't skip step 1 (existing documentation) even when it feels faster to just start scanning the live database. Re-deriving what a data model already explains wastes the human's time reviewing redundant Inferred entries.
- Don't let this skill's own bundled files (templates, any examples you add while improving it) contain real content from a specific customer's database. This skill is meant to be shared and reused; anything bundled with it needs to stay fictional or generic, the same rule the ASKF document itself follows.
- Don't treat row counts, sample values, or any data you touch during inspection as something to reproduce verbatim in the ASKL beyond what's needed to illustrate a pattern. The Inventory needs representative samples, not a data export.
