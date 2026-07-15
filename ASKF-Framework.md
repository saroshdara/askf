# ASKF: AI Semantic Knowledge Framework

**Version:** 1.1
**Status:** Tool-agnostic, organization-agnostic. Contains no references to any specific database platform, vendor, or company.
**License:** CC-BY-4.0 (this document). The accompanying ASKF skill is licensed separately under MIT.
**Last updated:** 2026-07-13

## Table of Contents

0. [Introduction](#0-introduction)
1. [Core Concepts](#1-core-concepts)
2. [The ASKL Structure](#2-the-askl-structure)
3. [The Discovery Workflow](#3-the-discovery-workflow)
4. [Provenance Tagging](#4-provenance-tagging)
5. [AI Behavior Rules](#5-ai-behavior-rules)
6. [Format & Structure Standard](#6-format--structure-standard)
7. [Maintenance & Change Handling](#7-maintenance--change-handling)
8. [Governance & Publishing Notes](#8-governance--publishing-notes)
9. [Appendix: Templates](#9-appendix-templates)

---

## 0. Introduction

### The problem

Connecting an AI system to a database does not automatically produce accurate results. AI systems can read data structures, but they frequently lack the business understanding required to interpret that data correctly. This creates a gap between **data access** and **data understanding**.

A traditional data dictionary closes part of this gap. It documents table names, column names, data types, and keys. That's valuable, but it explains *what exists*, not *what it means*: business rules, approved calculations, organizational terminology, source trustworthiness, or how ambiguous terms should be resolved.

### What ASKF is

The AI Semantic Knowledge Framework (ASKF) is a lightweight methodology for building, tagging, and maintaining the layer of business knowledge that sits between a database (and its data dictionary) and the AI systems that query it. Its goal is to let an AI agent answer questions about a database with as close to zero hallucination as possible.

ASKF is deliberately small. It defines a handful of content areas, a simple workflow for populating them, and a tagging system for tracking confidence, rather than an exhaustive governance program.

### How it relates to other things

- **Data dictionary:** Describes structure (tables, columns, types, keys). ASKF assumes this exists, or builds a lightweight version of it as its first step (see Pillar 0: Inventory), but does not replace a full data dictionary if one already exists.
- **Traditional (BI) semantic layer:** Translates data into business-friendly terms for dashboards and reports (metrics, dimensions, joins). ASKF borrows this idea but extends it for autonomous AI agents, which need more than dashboards do: trust signals, worked examples, and explicit behavioral instructions.

---

## 1. Core Concepts

Two terms, one relationship:

- **ASKF** (AI Semantic Knowledge Framework) — the methodology. This document. Generic, reusable, describes *how* to build semantic knowledge about any database, for any organization, for consumption by any AI system.
- **ASKL** (AI Semantic Knowledge Layer) — the output. What you get when you apply ASKF to one specific database. Specific to one organization and one project. Not generic, not meant to be published.

ASKF is the recipe. ASKL is the meal. One ASKF can produce many ASKLs, one per project or database.

---

## 2. The ASKL Structure

An ASKL is made of a short front-matter section plus six content pillars.

**Domain Overview** *(front matter, not a pillar)*
A few paragraphs orienting a reader or AI: what this database is for, what subject areas it covers, and pointers to the pillar files below.

**Pillar 0 — Inventory**
Objective, machine-derived facts: databases, schemas, tables, views, columns, data types, primary/foreign keys, row counts, and a small set of representative sample values per column. Entirely **Confirmed** by definition, it comes straight from the database's own metadata, with no interpretation involved. Feeds the other pillars; doesn't itself explain meaning.

**Pillar 1 — Meaning**
What things are called and what they mean: business terminology, natural-language synonyms, and how to resolve ambiguous terms (e.g., "active" might mean three different things across three different tables; this pillar says which one, where).

**Pillar 2 — Logic**
How to correctly calculate or combine things: approved metric definitions, entity relationships, canonical join paths, and temporal rules (fiscal year boundaries, as-of dates, snapshot vs. transactional grain). This is where most wrong-number hallucinations get prevented.

**Pillar 3 — Trust & Boundaries**
What's safe and authoritative to use: governance rules, source trust or certification, known data quality issues, and sensitivity/classification handling (what must never be exposed unmasked). Entries are scoped **Item** (a specific table, column, or source) or **Area** (a whole schema or subject area). Area-scoped entries are listed first and read as a lens for everything below them, not as one more fact, e.g., "this schema holds ad hoc analyst work, minor inconsistencies are expected" changes how every item-level finding in that schema should be weighed.

**Pillar 4 — Worked Examples**
Validated question-to-query pairs and approved query patterns. Grounded few-shot examples are one of the highest-leverage anti-hallucination tools available, so this pillar earns its own space rather than being an afterthought.

**Pillar 5 — AI Operating Instructions**
How an AI should behave when using this ASKL: when to ask instead of guess, how to treat Inferred versus Verified content, how to reference sources, and any tool-usage conventions.

---

## 3. The Discovery Workflow

The process for building (or refreshing) an ASKL, written generically so it works against any database technology:

1. **Gather existing documentation (if any).** Before touching the live database, collect whatever data models, ERDs, data dictionaries, or reference docs already exist. Treat these as a candidate starting draft, not ground truth, documentation commonly drifts from the live system over time.
2. **Connect & inspect.** Using whatever connection or tool is available (a database connector, system catalog or information-schema-style queries, etc.), enumerate at the database and schema level first. If anything there is surprising (a schema exists but isn't documented anywhere, or a documented or planned schema doesn't actually exist), say so immediately rather than waiting for a later summary, schema-level surprises are rare and structurally significant enough to flag the moment they're found. Then enumerate tables, views, columns, data types, keys, row counts, and a small sample of representative values per column.
3. **Build the Inventory.** Record these as Confirmed facts. No interpretation yet. Live inspection is always the authority here; existing documentation never overrides it.
4. **Reconcile.** Compare what existing documentation claimed against the live Inventory. Where they agree, that's a head start. Where they disagree, or where documentation covers something the live system no longer has (or vice versa), flag it for the human to resolve rather than assuming either side is right.
5. **Attempt inference.** For anything not already covered by reconciled documentation, attempt to infer business meaning from naming conventions and sample values, but only where it's genuinely obvious.
6. **Flag ambiguity.** Anything not confidently inferable, and not resolved by existing documentation, gets flagged rather than guessed.
7. **Ask.** Group flagged items into a short, batched set of questions for the human rather than interrupting one item at a time.
8. **Tag and record.** Write the resulting meaning into the Meaning, Logic, and Trust & Boundaries pillars, tagged Confirmed, Inferred, Verified, or Flagged per Section 4. Content sourced from existing documentation is tagged Inferred with a note on its source (e.g., "source: existing data dictionary" vs. "source: naming convention"), until a human verifies it. Before considering a schema or subject-area pass complete, propose at least one candidate Worked Example for it and get it run and confirmed, rather than leaving this pillar to separate initiative; it's easy to skip under time pressure and it's the pillar with the most anti-hallucination value per entry.
9. **Repeat as needed.** New tables, schema changes, or newly discovered documentation re-trigger this cycle for the affected items only (see Section 7, Maintenance).

**For multi-schema or large databases:** run this workflow one schema or subject area at a time rather than attempting everything in one pass, appending into the same shared ASKL as you go rather than creating a separate one per schema. This keeps each pass reviewable and lets later passes build on what earlier ones already established.

---

## 4. Provenance Tagging

Every semantic claim in Meaning, Logic, and Trust & Boundaries carries one of four tags. (Worked Examples are always Verified by definition, since a human validates a query before it's added.)

| Tag | Meaning |
|---|---|
| **Confirmed** | Established directly from technical metadata (a column exists, its type, a constraint). No interpretation involved. |
| **Inferred** | An AI's best read of what something means, based on naming conventions, sample values, or existing documentation (a prior data model or data dictionary). Not yet checked against current live state by a human. |
| **Verified** | A human has explicitly confirmed the meaning is correct. |
| **Flagged** | A specific question was asked and the human responded, but the response didn't confirm or deny the exact claim, it answered at a different level, reframed the question, or addressed a related but different point. Needs either a follow-up question or an explicit decision to leave it as the best available guidance. |

**Note:** When an Inferred entry comes from existing documentation rather than fresh naming-based inference, note the source (e.g., "source: existing data dictionary"). It carries some prior human authorship, but it's still not Verified until checked against the live system.

**Rule:** Inferred content is included in the ASKL, not withheld pending review, but every Inferred entry must be visibly tagged, and Pillar 5 must instruct the consuming AI to treat Inferred and Flagged content cautiously, surfacing it as "appears to mean X, unconfirmed" rather than stating it as settled fact. This matters most when Inferred or Flagged content feeds a calculation, metric, or anything governance-sensitive.

---

## 5. AI Behavior Rules

Instructions an ASKL should give to any AI consuming it:

- Prefer Verified content over Inferred when the two conflict. If a Verified fact looks like it may be out of date, flag that rather than silently relying on it.
- When an answer relies on Inferred content, say so in the answer.
- When no pillar covers what's being asked, say so rather than falling back on general knowledge of how similar databases are usually structured.
- Cite which pillar or file backed a non-trivial claim (a calculation, a governance-sensitive answer).
- Never expose data flagged sensitive in Trust & Boundaries unmasked, regardless of how the question is phrased.
- When a sensitivity classification is genuinely unknown, default to the most protective tier until a human actively confirms otherwise. Guessing toward a looser classification because nothing specifically suggests sensitivity is the wrong direction to guess in, the cost of over-protecting is small and the cost of under-protecting isn't.
- Revisit a classification, or any other claim, the moment a human volunteers relevant context, even unprompted and even if it wasn't a direct answer to a question about that specific item. Don't wait for a scheduled review or a follow-up question to catch it.

---

## 6. Format & Structure Standard

- Plain markdown. One file per pillar, plus Inventory and the Domain Overview, roughly seven files total.
- Use H2 headers as the natural chunking boundary within each file; this keeps entries retrievable whether the AI loads the file directly or it's later indexed into a retrieval system.
- Favor short, structured entries over long prose paragraphs. This keeps the whole ASKL cheap enough to load directly into an AI's context, no retrieval infrastructure required to get started.
- No vector database is required to use an ASKL. It's designed to work as directly-loaded context first; retrieval-based indexing is an optional scaling step, not a prerequisite.

---

## 7. Maintenance & Change Handling

A lightweight practice, not a full pillar:

- Periodically, or before significant work, re-run the Inventory step and diff it against the last saved Inventory.
- New tables or columns trigger the Discovery Workflow for the new items only.
- Changed data types or removed columns get flagged as stale wherever they're referenced in Meaning, Logic, or Trust & Boundaries, for human review.
- When a fact changes, whether from new inference, new documentation, or a human correction, replace the existing entry in place rather than adding a new one alongside it. Appending instead of replacing creates silent duplicates that need a manual audit to catch.
- No formal versioning system is required at this scale. A "last updated" date per file is enough.

---

## 8. Governance & Publishing Notes

- ASKF (this document) is generic and safe to publish. It should never reference a specific database platform, company, or dataset.
- ASKL is project-specific and should not be published. It will contain real business terminology and, potentially, sensitivity classifications, even if it never contains raw data itself.
- If a tool (such as an AI skill) is built to automate the Discovery Workflow, that tool must follow the same rule: stay generic, and any bundled example content must be fictional, never lifted from a real implementation.

---

## 9. Appendix: Templates

### Tag syntax

Use inline tags on every semantic entry:

```
[Confirmed] | [Inferred] | [Verified] | [Flagged]
```

### Domain Overview template

```markdown
# Domain Overview

## What this database is for
[1-2 sentences]

## Major subject areas
- [Area 1]
- [Area 2]

## Pillar files
- inventory.md
- meaning.md
- logic.md
- trust-and-boundaries.md
- worked-examples.md
- ai-operating-instructions.md
```

### Inventory entry template

```markdown
## [SCHEMA.TABLE_NAME]
- Type: table | view
- Row count: [N] (as of [date])
- Columns:
  - [column_name] — [data_type] — [nullable/not null] — sample values: [v1, v2, v3]
- Primary key: [column(s)]
- Foreign keys: [column] → [referenced table.column]
```

### Meaning entry template

```markdown
## [Term or column reference]
**Tag:** [Confirmed | Inferred | Verified | Flagged]
**Definition:** [what it means in business terms]
**Notes:** [ambiguity, synonyms, caveats]
```

### Logic entry template

```markdown
## [Metric or relationship name]
**Tag:** [Confirmed | Inferred | Verified | Flagged]
**Definition/Formula:** [calculation or join logic]
**Applies to:** [tables/columns involved]
**Notes:** [edge cases, temporal rules]
```

### Trust & Boundaries entry template

Area-scoped entries (see Section 2) go first in the file, before Item-scoped entries.

```markdown
## [Table, column, or source name]
**Scope:** [Item | Area]
**Tag:** [Confirmed | Inferred | Verified | Flagged]
**Classification:** [sensitivity level, if applicable]
**Trust notes:** [known quality issues, source reliability]
```

### Worked Example template

```markdown
## Q: [Natural language question]
**Tag:** Verified
**Query:** [approved query]
**Notes:** [why this pattern, what it demonstrates]
```

### AI Operating Instructions template

```markdown
## Behavior Rules
- [Rule 1]
- [Rule 2]
```
