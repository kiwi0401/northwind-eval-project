# Project Instructions

## Load the SignalPilot workflow first
Before any other action, load the `signalpilot` skill, then the `dbt-workflow` skill. They own the workflow steps and the stop condition for this project. The other skills in `.claude/skills/` (`dbt-write`, `sql-workflow`, `domain-healthcare`, `knowledge-base`, `xata`, ...) are loaded when the workflow tells you to.

## Loaded skills and MCP tools override "be efficient"
When a skill or MCP server is loaded, its instructions are the workflow. Follow every step - do not skip, shortcut, or substitute steps with ad-hoc alternatives to save time. "Output efficiency" means concise *text*, not skipping prescribed tool calls or verification steps. If a skill says to use a specific tool or subagent, use it - do not replace it with a script, CLI command, or manual check.

## Use the tools you have
If an MCP tool or subagent exists for an action (querying, validation, verification), use it. Do not write throwaway scripts or shell commands to do what a provided tool already does. The tools exist because they enforce governance, logging, or correctness guarantees that ad-hoc alternatives bypass.

## Verify grain before you trust ANY number
Before you sum, average, or count a value out of any model, mart, or table, independently verify its grain against the raw source. Compare the table's row count to `count(distinct <grain_key>)`; if they differ, the table fans out - de-duplicate to the true grain before aggregating. Do this every time, for every source, even a "canonical" mart - a published mart can be silently broken by an upstream join. NEVER conclude a number is correct because your query "reconciles" with a mart: if both were built from the same lineage, a shared upstream bug makes them agree while both are wrong. The only figure you may report is one you re-derived at the correct grain from the source data.

## Derive SQL from data, not from descriptions
Task descriptions explain what the data represents. Do NOT translate description words into SQL predicates, aggregation levels, or deduplication logic. Query source tables first. Let the data's structure, the YML column contract, and sibling model patterns determine your SQL. When a description states explicit transformation rules, implement those rules against the actual source data.

## Analytics tasks
Always read the dbt project for context clues on analytics questions. Do not blindly calculate the answer from the database. If the task is a business outcome question and not dbt related, still run the exploration steps of `dbt-workflow` if you haven't already.

Before answering, run `search_knowledge` probes for the specific entities in scope - one per client/source, plus the key metric or concept. Use single-keyword queries (the search is conjunctive - multi-word queries silently return nothing) and run several.

Report the final number plainly in your last message, with its unit, so it can be graded.

## Environment
This folder is the dbt project for the **Northwind** healthcare revenue-cycle warehouse (Postgres, hosted on Xata). Nine client health systems each send encounter documents as verbatim JSON into one landing table, `raw.client_blob`; every parse happens in dbt. Built schemas: `staging` (parsed, one set per client dialect), `intermediate` (conformed to shared grain), `marts` (claims, charges, denials, payer performance), plus `adhoc`, `legacy`, `reporting`, and `spider` models that nobody has curated.

The **SignalPilot** MCP server is connected. The governed database connection is named `northwind-eval`. Your database access is read-only: use governed queries to verify numbers. Do not materialize tables and do not run `dbt build` against the warehouse; for tasks that ask for a model, write the SQL in the project and verify its output with governed queries.
