# ASKF: AI Semantic Knowledge Framework

A lightweight methodology for making a database queryable by AI with near-zero hallucination, plus a Claude skill that runs it for you.

## The problem

Connecting an AI system to a database does not produce accurate answers by default. The AI can read table and column names, but it doesn't know what they mean in business terms, which calculations are approved, which sources are trustworthy, or how to resolve ambiguous naming. That gap between data access and data understanding is where hallucinated answers come from.

## What ASKF does

ASKF defines a small set of content areas (Inventory, Meaning, Logic, Trust & Boundaries, Worked Examples, AI Operating Instructions), a workflow for populating them by inspecting a live database and reconciling it against any existing documentation, and a tagging system (Confirmed, Inferred, Verified, Flagged) that tracks how sure anyone actually is about each claim, including the case where a direct question didn't get a direct answer.

Applying ASKF to a specific database produces an ASKL (AI Semantic Knowledge Layer): a small set of markdown files an AI can load directly into context and use to answer questions accurately.

Full methodology: [`ASKF-Framework.md`](./ASKF-Framework.md)

## What's in this repo

| Path | What it is |
|---|---|
| `ASKF-Framework.md` | The methodology itself. Read this to understand ASKF or to run the workflow by hand with any AI tool. Not required just to run the skill, it already bundles its own copy. |
| `GETTING-STARTED.md` | Step-by-step setup: connecting a database, installing the skill, and the exact prompt to run. |
| `skill/` | A Claude skill that automates the workflow. Includes the framework doc as a reference file and blank ASKL templates. |
| `askf.skill` | The packaged skill, ready to install in Claude with one click. |

## Quick start

You'll need a database and Claude connected to it (a read-only connection is strongly recommended). If you have an existing data model or data dictionary, even an outdated one, keep it handy too, ASKF uses it as a head start and flags where it's drifted from reality. Full setup: [`GETTING-STARTED.md`](./GETTING-STARTED.md).

**Using anything else:** read `ASKF-Framework.md`, in particular Section 3 (The Discovery Workflow) and Section 9 (Appendix: Templates), and follow it manually or adapt it into your own AI tooling. Nothing in the framework is Claude-specific.

## License

The framework document (`ASKF-Framework.md`) is licensed under CC-BY-4.0, use it and adapt it freely, just credit the source. The skill (`skill/`, `askf.skill`) is licensed under MIT. Full text: [`LICENSE`](./LICENSE) for the document, [`skill/LICENSE`](./skill/LICENSE) for the skill.

## Author

Built by Sarosh Dara Patel.
