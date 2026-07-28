# Hybrid Search & Agent Builder Lab

Hands-on lab (~2 hours): **hybrid search** over multi-file OSINT/CTI reports, then Elastic **Agent Builder** (index search tool, skills, custom agent).

**Defensive / educational use only.**

## Files

| Path | Use |
|---|---|
| [lab-guide.md](./lab-guide.md) | Lab guide — steps, queries, UI copy-paste + API reference |
| [source-others-txt-export/](./source-others-txt-export/) | **Upload these** (~42 section `.txt` files) into Kibana |
| [source-others/](./source-others/) | Source markdown reports (reference; not required for upload) |

### Dataset (section files)

| Prefix | Theme |
|---|---|
| `unc3886__` | Espionage cluster / Singapore telco narrative |
| `shinyhunters__` | SaaS / OAuth / Salesforce abuse |
| `openai-hf__` | AI sandbox escape / supply-chain style incident |

Lab index example: `osint-report`. Map body text to `semantic_text` (example field: `content_jina`).

## Start

1. Open the [lab guide](./lab-guide.md).
2. Upload `source-others-txt-export/*.txt` via Kibana file upload.
3. Run Challenge 3 (lexical / semantic / hybrid), then Challenge 4 (Agent Builder).

## Elastic docs

- [Get started with Agent Builder](https://www.elastic.co/docs/explore-analyze/ai-features/agent-builder/get-started)
- [Custom agents](https://www.elastic.co/docs/explore-analyze/ai-features/agent-builder/custom-agents)
- [Tools](https://www.elastic.co/docs/explore-analyze/ai-features/agent-builder/tools) · [Index search tools](https://www.elastic.co/docs/explore-analyze/ai-features/agent-builder/tools/index-search-tools)
- [Skills](https://www.elastic.co/docs/explore-analyze/ai-features/agent-builder/skills) · [Custom skills](https://www.elastic.co/docs/explore-analyze/ai-features/agent-builder/custom-skills)
- [Plugins](https://www.elastic.co/docs/explore-analyze/ai-features/agent-builder/plugins)
- [Agent Builder Kibana APIs](https://www.elastic.co/docs/explore-analyze/ai-features/agent-builder/kibana-api)
- [Hybrid search](https://www.elastic.co/docs/solutions/search/hybrid-search) · [`semantic_text`](https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/semantic-text)
