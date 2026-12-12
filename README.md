<h1 align="center">Oscar Sirlopu</h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=18&duration=2800&pause=1000&color=8B949E&center=true&vCenter=true&width=560&lines=Data+%26+AI+Engineer;Backend+in+Python+%26+TypeScript;MCP+servers+that+let+AI+work+with+data" alt="Data & AI Engineer" />
</p>

<p align="center">Airflow · IBM Netezza · AWS · FastAPI · Node.js · MCP / LLM agents</p>

<p align="center">
  <a href="https://www.linkedin.com/in/oscar-sp/">LinkedIn</a> ·
  <a href="mailto:oscar.sirlopu@gmail.com">Email</a> ·
  Lima, Peru<br>
  <b>English</b> · <a href="README.es.md">Español</a>
</p>

I build data pipelines and the software that lets AI operate them safely: APIs, services and MCP servers with **permissions and verifiable guarantees**, not good faith.

<table>
<tr>
<td valign="top" width="33%">

**Data Engineering**
- Airflow DAGs, ETL/ELT
- Netezza on-prem & SaaS
- Data validation & drift audits

</td>
<td valign="top" width="33%">

**AI Engineering**
- MCP servers for LLM agents
- Tool calling with permission profiles
- Semantic search over SQL code

</td>
<td valign="top" width="33%">

**Backend**
- REST APIs (FastAPI, Node.js)
- Background workers & collectors
- Third-party APIs & webhooks

</td>
</tr>
</table>

### Highlights

- **AI with guardrails.** [nz-mcp](https://github.com/Oscarsp15/nz-mcp) lets AI assistants query and maintain IBM Netezza behind three barriers: single-purpose tools, an SQL guard and database grants. Published on PyPI.
- **Provable safety in a CLI.** [outlook-cli](https://github.com/Oscarsp15/outlook-cli) reads mail and writes drafts; tests on the syntax tree prove it can never send.
- **Observability without load.** [nz-monitor](https://github.com/Oscarsp15/nz-monitor) tracks skew, space and sessions from snapshots, so it never stresses the database it watches.

### Projects

| Project | What it does | Why it's interesting |
|---|---|---|
| [**nz-mcp**](https://github.com/Oscarsp15/nz-mcp) | MCP server for IBM Netezza, on PyPI | Permission profiles (read / write / admin), ADRs for every decision |
| [**outlook-cli**](https://github.com/Oscarsp15/outlook-cli) | Outlook from the terminal | "Never sends" is proven by tests on the syntax tree, not promised |
| [**nz-monitor**](https://github.com/Oscarsp15/nz-monitor) | Netezza observability: skew, space, sessions | FastAPI + snapshot collector: watches the database without loading it |
| [**nz-workbench**](https://github.com/Oscarsp15/nz-workbench) | AI-assisted stored-procedure maintenance | Local semantic search and PROD→DEV cloning with surgical edits |
| [**arqyx-mcp**](https://github.com/Oscarsp15/arqyx-mcp) | ERD and architecture design on a live canvas | Experiment: MCP + WebSocket + React Flow |

Also built (private): a web catalog with a Node.js backend, a processing worker and an HLS player that runs on legacy Smart TVs.

### How I work

- **Guarantees you can check.** If a tool must never do something, a test proves it.
- **Don't load what you monitor.** Collectors read snapshots; live queries are explicit.
- **Decisions are written down.** ADRs, tool contracts and declared limits, including what isn't detected.

### Stack

<img src="https://skillicons.dev/icons?i=python,ts,nodejs,fastapi,postgres,aws,terraform,docker,linux,githubactions" height="36" />

SQL · IBM Netezza · Apache Airflow · MCP · Claude · S3 · Lambda · SAM · Cognito
