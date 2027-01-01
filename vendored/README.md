# Vendored skills

Third-party skills Goava uses in its build. All were read before copying; none makes calls to unknown hosts.

| Skill | Purpose | Licence | Source | Why Goava uses it |
|---|---|---|---|---|
| mcp-builder | Build well-designed MCP servers (TypeScript/Python), with evaluation harness | Apache-2.0 | anthropics/skills | Deep MCP integration for Goava and OpenMetadata |
| skill-creator | Create, test and tune skills | Apache-2.0 | anthropics/skills | Authoring and evaluating Goava's own skills |
| using-dbt-for-analytics-engineering | dbt models, SQL, tests, debugging | Apache-2.0 | dbt-labs/dbt-agent-skills | Transformation and data-modelling work |
| adding-dbt-unit-test | dbt unit tests | Apache-2.0 | dbt-labs/dbt-agent-skills | Data quality testing |
| maintaining-dbt-documentation | Audit and maintain dbt docs coverage | Apache-2.0 | dbt-labs/dbt-agent-skills | Metadata and documentation governance |
| profiling-tables | Table data profiling | Apache-2.0 | astronomer/agents | Data quality discovery |
| tracing-upstream-lineage | Trace upstream lineage | Apache-2.0 | astronomer/agents | Lineage, matches the catalog's lineage features |
| tracing-downstream-lineage | Trace downstream impact | Apache-2.0 | astronomer/agents | Impact analysis |
| checking-freshness | Check data freshness | Apache-2.0 | astronomer/agents | Data quality and observability |
| cognitive-walkthrough | Walk one task as a first-time user, with four questions at each step | MIT | mastepanoski/claude-skills | User acceptance testing: finds where a job breaks for each role |
| nielsen-heuristics-audit | Review screens against Nielsen's ten usability heuristics, with severities | MIT | mastepanoski/claude-skills | User acceptance testing: finds what misleads on a screen |

## Rule

Updates are re-vendored from upstream (new commit, update `SOURCE.md`), never edited in place. Local changes go in `goava/` overlays.
Each source folder holds `SOURCE.md` (URL, commit, licence, date) and the licence files.
