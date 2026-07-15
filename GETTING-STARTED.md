# Getting Started with ASKF

This walks you through setting up ASKF end to end: connecting a database, installing the skill, and running the first discovery pass.

## Prerequisites

- **A database you have credentials for.** Any platform works, Postgres, MySQL, Snowflake, BigQuery, SQL Server, and so on. ASKF doesn't assume a specific platform or SQL dialect.
- **Claude connected to that database.** Use an MCP server for your database platform, or your platform's own Claude connector if it has one. If you're not sure where to start, search for "[your database] MCP server" or check your database vendor's documentation for a Claude/MCP integration.
- **A read-only database user, strongly recommended.** Create a dedicated user or role scoped to SELECT-level access only, and connect Claude with that user rather than an admin account. ASKF only ever needs to read schema metadata and sample values, it never writes to the database, so a read-only connection removes any risk of an accidental write, no matter what gets asked of it. Set this up in your database platform's user or role management before connecting Claude.
- **Existing documentation, optional but helpful.** If you already have a data model (an ERD, a diagram, an Excel spreadsheet) or an existing data dictionary, gather it somewhere Claude can read it, a folder in your project, or just have the files ready to attach directly to the chat. It doesn't need to be current or complete to be worth including, see the note in Step 4.

## Step 1: Read the framework (optional)

`ASKF-Framework.md` explains the full methodology. The skill already carries its own copy internally (`skill/references/ASKF-Framework.md`), so you don't need to download this separately for the skill to work, installing the skill in Step 2 brings the framework with it. Read it directly from this repo if you want to understand ASKF before running it, or if you're not using Claude and want to follow the workflow by hand with your own tooling.

## Step 2: Install the skill

Download `askf.skill` from this repo. In Claude, install it from Settings > Capabilities, or drop the file into a Cowork session and click Save skill.

## Step 3: Connect Claude to your database

Set up your MCP connector or database connector using the read-only user from the prerequisites. Confirm it works before moving on, ask Claude to list the schemas or tables it can see.

## Step 4: Run the discovery prompt

If you have an existing data model or data dictionary, point Claude at it in the prompt below, either a folder in your project where you've saved the files, or attach them directly to the chat. It doesn't need to be 100% accurate or even fully up to date to be worth including. Claude treats it as a starting draft, not ground truth: it reconciles what the document claims against what the live database actually shows, carries forward anything that matches as a head start, and flags anything that doesn't for you to resolve. A stale or partially wrong document is still faster than starting from nothing, and you end up with a clear list of exactly where reality has drifted from what's documented, which is often useful on its own.

Start a session with both the installed skill and your database connection available, then send a prompt like this, filled in for your own setup:

```
Run the ASKF discovery workflow against [YOUR DATABASE NAME].

Scope: start with [A SCHEMA OR SUBJECT AREA], then move through the rest
schema by schema rather than everything at once.

Output: write the full ASKL (Domain Overview, Inventory, Meaning, Logic,
Trust & Boundaries, Worked Examples, AI Operating Instructions) into a new
ASKL/ folder in this project, all seven files together as the framework
templates expect.

Before touching the live database, check [ANY FOLDER WITH EXISTING DOCS,
e.g. docs/ or models/] for anything already documented, and reconcile it
against live inspection per the Discovery Workflow rather than assuming
either source is right.

Batch any ambiguous items into grouped questions for me instead of asking
one at a time.
```

## Step 5: What to expect

Claude will inspect your database, check any existing documentation you pointed it to, and build an inventory of what actually exists. It'll infer meaning where naming makes it genuinely obvious, and batch anything ambiguous into grouped questions rather than guessing. Answer those as they come. Every claim gets tagged Confirmed, Inferred, Verified, or Flagged, so you always know how much to trust a given entry, including the case where a direct question didn't quite get a direct answer.

For anything beyond a small database, expect this to take a few passes, schema by schema, rather than one sitting.

## Step 6: Using the result

You'll end up with an ASKL: a small set of markdown files (Domain Overview, Inventory, Meaning, Logic, Trust & Boundaries, Worked Examples, AI Operating Instructions) inside your own project. Point Claude at those files, or load them into a project's knowledge, whenever you want accurate answers about your database.
