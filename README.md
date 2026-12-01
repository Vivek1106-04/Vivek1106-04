<h1 align="center">Hi, I'm Vivek Gangavarapu</h1>

<p align="center">
  <a href="https://vivek-gangavarapu.vercel.app">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1200&color=2EA44F&center=true&vCenter=true&width=720&lines=I+build+memory+for+LLM+agents;25+PRs+merged+in+Google+ADK+for+Go;My+gcd+and+lcm+functions+ship+in+Apache+Spark+4.5.0;GSoC+2026+%40+Apache+Software+Foundation" alt="Typing intro">
  </a>
</p>

<p align="center">
  <b>I work on memory and systems for LLM agents: how an agent stores and retrieves what it knows, and how its state stays correct under load.</b><br>
  B.Tech CSE @ IIIT Kottayam (2027) &middot; Bangalore, India
</p>

<p align="center">
  <a href="https://vivek-gangavarapu.vercel.app"><img src="https://img.shields.io/badge/website-vivek--gangavarapu-1f5fa8?style=for-the-badge" alt="Website"></a>
  <a href="https://summerofcode.withgoogle.com/programs/2026/projects/9OKlqIS9"><img src="https://img.shields.io/badge/GSoC_2026-Apache-F9AB00?style=for-the-badge&logo=google&logoColor=white" alt="GSoC 2026"></a>
  <a href="https://www.linkedin.com/in/vivek-gangavarapu"><img src="https://img.shields.io/badge/LinkedIn-connect-0A66C2?style=for-the-badge&logo=linkedin" alt="LinkedIn"></a>
</p>

---

### What I'm doing right now

- **B.Tech thesis** - comparing vector, graph, and hybrid memory for LLM agents under a fixed context budget. On 3-fact chains, graph memory beat vector by 62 points [48, 75], as pre-registered. [Interactive demo](https://vivek-agent-memory.vercel.app).
- **searchbench** - a reproducible benchmark of web search APIs for agents, with an LLM judge validated against human labels and weekly drift tracking in CI.

---

### Merged upstream work

| Project | What I did | Links |
|---|---|---|
| <img src="https://github.com/google.png" width="16"> **Google ADK (Go)**, 25 merged | Fixed a lost-update race where concurrent sessions on Postgres/MySQL silently dropped each other's state, using row locks in `AppendEvent` and `Create`. Gave each user its own MCP session so per-user auth stopped returning `403`. Kept a single-turn sub-agent's transcript out of the root agent's context and model thoughts out of memory search. Contributed the BigQuery toolset. | [#1743](https://github.com/google/adk-go/pull/1743) [#1755](https://github.com/google/adk-go/pull/1755) [#2128](https://github.com/google/adk-go/pull/2128) [#1975](https://github.com/google/adk-go/pull/1975) [#2171](https://github.com/google/adk-go/pull/2171) [all merged](https://github.com/google/adk-go/pulls?q=author%3AVivek1106-04+is%3Amerged) |
| <img src="https://github.com/apache.png" width="16"> **Apache Spark** | Added the `gcd` and `lcm` SQL functions end to end (Catalyst codegen, ANSI overflow semantics, Scala, PySpark, and Spark Connect APIs), 2,570 lines across 22 files, shipping in 4.5.0. Turned on skewed shuffle block accounting by default so AQE can detect skew joins. | [#58242](https://github.com/apache/spark/pull/58242) [#57528](https://github.com/apache/spark/pull/57528) |
| <img src="https://github.com/apache.png" width="16"> **Apache SeaTunnel** | JMH benchmark for checkpoint-scheduling delay in the Zeta engine, and its warm-up fix. | [#12418](https://github.com/apache/seatunnel/pull/12418) [#12896](https://github.com/apache/seatunnel/pull/12896) |
| <img src="https://github.com/canonical.png" width="16"> **Canonical Ops** | Correct OTLP span kinds and attribute encoding in `ops-tracing`; `ops.testing.Container` type-checking fix. | [#2824](https://github.com/canonical/operator/pull/2824) [#2827](https://github.com/canonical/operator/pull/2827) [#2804](https://github.com/canonical/operator/pull/2804) |
| **Also** | ClickHouse `clickhouse-connect`: server-side binder accepts `$` in parameter names. sktime: `AutoResearchForecaster.update` keeps its best model in sync. | [#948](https://github.com/ClickHouse/clickhouse-connect/pull/948) [sktime#11686](https://github.com/sktime/sktime/pull/11686) |

---

### Things I built

<table>
<tr>
<td width="33%" valign="top">

**[agent-harness-memory](https://github.com/Vivek1106-04/agent-harness-memory)**<br>
<sub>B.Tech thesis &middot; Python &middot; Gemini</sub>

A 5-layer agent harness (planner, context manager, memory, tool runtime, evaluator) where any component swaps with one config line. 905 runs comparing vector, episodic, graph, and hybrid (RRF) memory. Introduces dropped-fact recall, which tracks task success where step-averaged recall ranks memories the wrong way.

</td>
<td width="33%" valign="top">

**[searchbench](https://github.com/Vivek1106-04/searchbench)**<br>
<sub>Python &middot; Vertex AI &middot; GitHub Actions</sub>

Judges what Exa, Tavily, and Firecrawl return to an agent over 60 hand-written tasks, with bootstrap CIs and byte-for-byte reproducible reports. Human labels exposed a grounding-check bug that penalized markdown output. A weekly CI job runs, judges, and compares a fresh snapshot.

</td>
<td width="33%" valign="top">

**[asterixdb-mcp-server](https://github.com/Vivek1106-04/asterixdb-mcp-server)**<br>
<sub>GSoC 2026 &middot; Python &middot; MCP</sub>

Model Context Protocol server for Apache AsterixDB. 26 tools, 12 resources, 6 prompts over JSON-RPC 2.0: SQL++, plan introspection, index advice, schema discovery. OAuth 2.1 (JWKS), multi-tenant isolation, stdio and HTTP transports. Architecture accepted as APE 36.

</td>
</tr>
</table>

---

### Tech I work with

**Languages** &nbsp;
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Scala](https://img.shields.io/badge/Scala-DC322F?style=flat-square&logo=scala&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)

**Agents & memory** &nbsp;
![Google ADK](https://img.shields.io/badge/Google_ADK-4285F4?style=flat-square&logo=google&logoColor=white)
![MCP](https://img.shields.io/badge/Model_Context_Protocol-000000?style=flat-square)
![Gemini](https://img.shields.io/badge/Gemini_on_Vertex_AI-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![NetworkX](https://img.shields.io/badge/NetworkX-2C5BB4?style=flat-square)

**Systems** &nbsp;
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![ClickHouse](https://img.shields.io/badge/ClickHouse-FFCC01?style=flat-square&logo=clickhouse&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

---

### Ask me about

Graph vs vector memory for agents &middot; keeping agent session state correct under concurrency &middot; validating an LLM judge against human labels &middot; building MCP servers that are safe to point at a real database

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Vivek1106-04/Vivek1106-04/output/github-snake-dark.svg">
    <img src="https://raw.githubusercontent.com/Vivek1106-04/Vivek1106-04/output/github-snake.svg" alt="Contribution snake">
  </picture>
</p>

<p align="center"><sub>If you're building agent memory or agent infrastructure, reach out on <a href="https://www.linkedin.com/in/vivek-gangavarapu">LinkedIn</a>.</sub></p>
