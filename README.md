I'm an AI engineer in Spain, working remotely. After more than ten years of backend work in Java and Python, I now build agent systems and the evals that show whether they work. When an open-weight model can do the job, I run it locally.

I'm available now for AI engineering roles. My CV is at [andresrubio.github.io/aboutme](https://andresrubio.github.io/aboutme/) and I'm on [LinkedIn](https://www.linkedin.com/in/andresrubiodelsaz).

## Projects

| Project | What it does | What you can check |
|---|---|---|
| [boe-agent](https://github.com/AndresRubio/boe-agent) | Audits Spanish public spending from two official open sources. A web demo has search, a dossier per recipient, metrics and a chat that turns questions into guarded SQL on open-weight models. | 1,684,100 grants and 23,820 contracts loaded, covering 2025 and 2026 up to 20 December. |
| [mcp-lab](https://github.com/AndresRubio/mcp-lab) | An MCP server for spec 2026-07-28 on the official Python SDK v2. It sits behind a gateway with a tool registry (tools are off by default), redaction of results and rate limits per caller. | The official conformance suite runs in CI. |
| [ai-evals](https://github.com/AndresRubio/ai-evals) | `axial`, a CLI that takes raw LLM traces through error analysis to a judge. The judge is measured against human labels before it can gate CI. | Tagged v0.1.0. |
| [semantic-lab](https://github.com/AndresRubio/semantic-lab) | One invented coffee company modelled as a taxonomy, an ontology, a knowledge graph and a semantic layer (SKOS, OWL, SHACL, Neo4j, Cube). A local agent answers questions over them. | 27 questions with stored answers, 9 of them held out. |
| [andres-skills](https://github.com/AndresRubio/andres-skills) | Claude Code plugins and skills. The largest is a pipeline that takes a GitHub issue to a reviewed pull request. | One recorded run opened its pull request after 788 seconds and 4.12 dollars. |
| [local-jev](https://github.com/AndresRubio/jev-test) | A local server that gives agents typed decisions (yes or no, a choice, a rubric score) with probabilities. It runs the open-weight Laya model on Apple Silicon and speaks MCP, REST and a CLI. | 24 ms median for one short question, and an eval set of 60 hand-labelled items. |

Not public yet: a set of labs on LLM inference, with an engine written from scratch, a paged KV cache, quantization and speculative decoding. So far they are measured on a laptop.
