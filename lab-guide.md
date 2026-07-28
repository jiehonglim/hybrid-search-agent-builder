# Hybrid Search & Agent Builder Lab

**Defensive / educational use only.**
For educational and defensive training use only. This report is intended to support security research, threat analysis, and workshop exercises, and is not for unauthorized, offensive, or unlawful use.

---

## What you will leave with

| Capability | Why it matters |
|---|---|
| Lexical vs semantic vs **hybrid** retrieval on a real multi-report CTI pack | Analysts use exact MITRE IDs *and* plain-language questions without two separate stacks |
| ES\|QL in Discover for auditable ranking | L2/L3 can show a lead *which section ranked and why* |
| Custom Agent Builder **tool + skills + agent** | Encode service standards (Confirmed vs Assessed, gap honesty, brief structure) |

---

## Lab materials (GitHub)

| Path | Use |
|---|---|
| [`source-others-txt-export/`](./source-others-txt-export/) | **Upload these** section-level `.txt` files (~42 content files) |
| This file | Lab steps, queries, API payloads, concepts + Elastic doc links |

### Naming convention

| Naming | Meaning |
|---|---|
| `osint-report` | Recommended index name used throughout this guide |
| `content_jina` | Example `semantic_text` field name after upload — match **your** mapping |
| `attachment.content` | Lexical text body from File Data Visualizer / attachment pipeline |

---

## Learning outcomes

By the end of the lab you can:

1. Explain when **lexical** search wins (exact TTP IDs, malware names, product brands) vs when **semantic** search wins (conceptual analyst questions).
2. Run side-by-side ES\|QL queries and one **RRF hybrid** search that fuses both signals.
3. Upload a multi-file CTI pack and map a `semantic_text` field backed by an inference endpoint.
4. Describe Agent Builder building blocks: **agents, tools, skills, plugins**.
5. Create (UI or API) an index-search tool, two skills, and a custom agent grounded on `osint-report`.

---

## Agenda (2 hours hands-on)

| Clock | Block | Focus |
|------:|-------|--------|
| 10:00–10:05 | Open | Goals, clone path, index name |
| 10:05–10:20 | Challenges 1–2 | Inference verify + upload (or confirm pre-loaded index) |
| 10:20–11:10 | **Challenge 3** | Hybrid search deep dive |
| 11:10–11:55 | **Challenge 4** | Agent Builder concepts + build + scenarios |
| 11:55–12:00 | Close | Takeaways, Q&A, docs |

```text
Inference (embed the world)
    → multi-file upload + semantic_text
        → ES|QL proof (lexical vs semantic vs hybrid)
            → Agent Builder tool + skills + agent
```

**Not in this lab:** document chunking recipes, Workflows orchestration, Agent-to-Agent (A2A).

---

## Architecture (what is in the index)

Three OSINT-style assessments, split **by chapter/section**:

| Corpus prefix | Report theme | ~Files |
|---|---|---|
| `unc3886__` | China-nexus espionage cluster; Singapore telco / Operation CYBER GUARDIAN narrative | 17 |
| `shinyhunters__` | Financially motivated SaaS / Salesforce / OAuth abuse | 13 |
| `openai-hf__` | AI sandbox escape / Hugging Face supply-chain style incident narrative | 12 |

Each file starts with simple frontmatter (`source:`, `report:`, `section:`) so rankings are easy to read in snippets.

**Expected mapping after file upload**:

| Field | Type | Role |
|---|---|---|
| `attachment.content` | `text` | **Lexical** body |
| `content_jina` | `semantic_text` | **Semantic** body (inference e.g. `.jina-embeddings-v5-text-small`) |

Document count target: **~42** content files.

---

## Challenge 1 — Inference endpoints (~10–15 min)

### Concept

Semantic search needs a model that turns text into vectors. In Elasticsearch that model is wired as an **inference endpoint**. When you map a field as [`semantic_text`](https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/semantic-text), Elasticsearch calls that endpoint at index time (and for query text at search time).

### Docs

- [Elastic Inference](https://www.elastic.co/docs/explore-analyze/elastic-inference)
- [`semantic_text` field type](https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/semantic-text)
- [Semantic search overview](https://www.elastic.co/docs/solutions/search/semantic-search)

### Do

1. In Kibana, open **Stack Management → Inference endpoints** (or your project’s **Inference** UI).
2. Confirm at least one **text embedding** endpoint is available (examples: Elastic-managed Jina embeddings, ELSER, or another model enabled in your project).
3. Note the **inference id** you will attach when mapping `content_jina` (or your chosen name).

### Success looks like

- You can name the inference id used for `semantic_text`.

### Managed Multi Tenancy Design

Embeddings are a **shared platform capability**. Per-customer value is the **knowledge base + hybrid query design + agent skills**, not duplicating per tenant.

---

## Challenge 2 — Upload section files for vector search (~15–20 min)

### Concept

You will not chunk documents in this lab. The repo already provides **one `.txt` file per report section**. Multi-file upload beats one giant PDF because retrieval returns the *right chapter* for a SOC question.

### Docs
- [`semantic_text` mapping](https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/semantic-text)

### Do

1. Clone or download this repository so you have `source-others-txt-export/`.
2. Open Kibana → **Upload file** / File Data Visualizer.
3. Upload the content `*.txt` files from `source-others-txt-export/`.
4. Set index name: **`osint-report`**.
5. Map the main body text to a **`semantic_text`** field named **`content_jina`** (don't change the name). Point it at your embedding inference endpoint, `.jina-embeddings-v5-text-small`.
6. Finish import. In **Discover**, open data view / index `osint-report` and confirm on the order of **~42** documents.

### Confirm mapping

Paste into **Discover → ES|QL**:

```esql
FROM osint-report
| KEEP attachment.content, content_jina
| LIMIT 5
```

### Troubleshooting

| Symptom | Check |
|---|---|
| No semantic field | Inference endpoint missing / not selected in upload |
| 0 documents | Wrong data view; import still running; index name typo |

May require to delete the index and re-upload.

### Success looks like

- `osint-report` exists with ~42 docs.
- Snippets show frontmatter lines such as `source: unc3886` or `source: shinyhunters`.
- `content_jina` is queryable with `MATCH`.

---

## Challenge 3 — Hybrid search deep dive (~45–50 min)

This is the core of the workshop. Open **Discover → ES|QL** for H1–H7. Use **Dev Tools** (or curl) for H8 hybrid RRF.

### 3.1 Concept: three retrieval modes

| Mode | What it optimizes for | CTI examples |
|---|---|---|
| **Lexical** (BM25 / keyword) | Exact tokens and phrases | MITRE IDs (`T1078.004`, `T1528`), malware (`TINYSHELL`, `REPTILE`), products (`Salesloft Drift`), strings like `dead-drop` |
| **Semantic** (`semantic_text`) | Meaning and paraphrase | “trusted cloud C2”, “voice phishing into SaaS”, “persistence under the guest OS” |
| **Hybrid** | Both signals fused into one ranking | “T1528” **and** “steal OAuth tokens from SaaS integrations” |

**Why hybrid for SOC/CTI**

- Pure keyword search fails when the analyst does not know the author’s exact words.
- Pure semantic search can **dilute rare identifiers** (technique IDs look like noise to an embedding model) and may rank the wrong actor’s chapter.
- Hybrid search keeps **precision for TTPs** and **recall for natural language**.

### Docs

- [What is hybrid search?](https://www.elastic.co/what-is/hybrid-search)
- [Hybrid search (Elastic Docs)](https://www.elastic.co/docs/solutions/search/hybrid-search)
- [Hybrid search with `semantic_text`](https://www.elastic.co/docs/solutions/search/hybrid-semantic-text)
- [RRF retriever](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/retrievers/rrf-retriever)
- [ES\|QL language](https://www.elastic.co/docs/reference/query-languages/esql)

### Template pair

**Lexical** — exact token or phrase on the text field. Replace `YOUR_TOKEN_OR_PHRASE`:

```esql
FROM osint-report METADATA _score
| WHERE MATCH(attachment.content, "YOUR_TOKEN_OR_PHRASE")
| EVAL snippet = SUBSTRING(attachment.content, 0, 1024)
| KEEP snippet, _score
| SORT _score DESC
| LIMIT 5
```

**Semantic** — meaning on the semantic field. Replace the quoted question:

```esql
FROM osint-report METADATA _score
| WHERE MATCH(content_jina, "your natural language question here")
| EVAL snippet = SUBSTRING(attachment.content, 0, 1024)
| KEEP snippet, _score
| SORT _score DESC
| LIMIT 5
```

Chicken rice example:
```esql
FROM osint-report METADATA _score
| WHERE MATCH(attachment.content, "i love chicken rice", {"minimum_should_match": 2, "operator": "AND"})
| EVAL snippet = SUBSTRING(attachment.content, 0, 1024)
| KEEP snippet, _score
| SORT _score DESC
| LIMIT 5
```

```esql
FROM osint-report METADATA _score
| WHERE MATCH(content_jina, "I love chicken rice", {"minimum_should_match": 2, "operator": "AND"})
| EVAL snippet = SUBSTRING(attachment.content, 0, 1024)
| KEEP snippet, _score
| SORT _score DESC
| LIMIT 5
```


Read the `source:` and `section:` lines inside each snippet — that is your citation handle.

> **Score note:** Lexical BM25 scores and semantic similarity scores live on **different scales**. Do not compare raw `_score` across modes. Compare **which sections ranked**, not whether `9.3 > 0.76`.

---

### H1 — Lexical WIN: exact MITRE technique ID

**Teaching point:** When you already know the technique ID, lexical search is a scalpel.

```esql
FROM osint-report METADATA _score
| WHERE MATCH(attachment.content, "T1078.004")
| EVAL snippet = SUBSTRING(attachment.content, 0, 1024)
| KEEP snippet, _score
| SORT _score DESC
| LIMIT 5
```

**What you should see**

- Roughly **two** hits, both **ShinyHunters** — TTP analysis and/or knowledge-base grounding.
- Content discusses **Valid Accounts: Cloud Accounts** and stolen OAuth / Salesloft Drift context.

**Key takeaway:** Hunt packages and detection engineering often start from a known ATT&CK ID. Lexical match is the right first tool.

---

### H2 — Semantic struggle on the same ID

Run the **same token** against the semantic field:

```esql
FROM osint-report METADATA _score
| WHERE MATCH(content_jina, "T1078.004")
| EVAL snippet = SUBSTRING(attachment.content, 0, 1024)
| KEEP snippet, _score
| SORT _score DESC
| LIMIT 5
```

**What you should see**

- More than two hits; ranking often **drifts toward UNC3886** tabletop / malware / reference sections that never define `T1078.004`.
- Embeddings treat opaque IDs poorly compared to natural language.

**Key takeaway:** “We turned on vectors” is not a complete CTI search strategy. Exact TTP matching still needs the inverted index.

---

### H3 — Lexical WIN: malware name and product brand

**Malware family:**

```esql
FROM osint-report METADATA _score
| WHERE MATCH(attachment.content, "TINYSHELL")
| EVAL snippet = SUBSTRING(attachment.content, 0, 1024)
| KEEP snippet, _score
| SORT _score DESC
| LIMIT 5
```

**Product / integration brand:**

```esql
FROM osint-report METADATA _score
| WHERE MATCH(attachment.content, "Salesloft Drift")
| EVAL snippet = SUBSTRING(attachment.content, 0, 1024)
| KEEP snippet, _score
| SORT _score DESC
| LIMIT 5
```

**What you should see**

- `TINYSHELL` → **UNC3886** TTP / malware / diamond-model style sections.
- `Salesloft Drift` → **ShinyHunters** chronology, key judgments, TTP table.

Optional lexical tokens to try the same pattern: `REPTILE`, `dead-drop`.

---

### H4 — Semantic WIN: conceptual SaaS / voice phishing

```esql
FROM osint-report METADATA _score
| WHERE MATCH(content_jina, "voice phishing to gain access to cloud business applications")
| EVAL snippet = SUBSTRING(attachment.content, 0, 1024)
| KEEP snippet, _score
| SORT _score DESC
| LIMIT 5
```

**What you should see**

- Top ranks in **ShinyHunters** TTP / grounding / “why it matters” sections — even if you never typed *vishing*, *Salesloft*, or *Salesforce*.

**Key takeaway:** Shift analysts often describe *behavior*, not product names. Semantic search is how those questions still land.

---

### H5 — Semantic WIN: hypervisor / under-guest persistence

```esql
FROM osint-report METADATA _score
| WHERE MATCH(content_jina, "persistence below the guest OS using hypervisor implants")
| EVAL snippet = SUBSTRING(attachment.content, 0, 1024)
| KEEP snippet, _score
| SORT _score DESC
| LIMIT 5
```

**What you should see**

- **UNC3886** malware / TTP / detection sections about virtualization-focused tradecraft.

---

### H6 — Semantic WIN: cross-corpus AI supply chain

```esql
FROM osint-report METADATA _score
| WHERE MATCH(content_jina, "AI model supply chain compromise poisoned packages repositories")
| EVAL snippet = SUBSTRING(attachment.content, 0, 1024)
| KEEP snippet, _score
| SORT _score DESC
| LIMIT 5
```

**What you should see**

- **openai-hf** grounding, “why it matters”, attack chain, detection implications.

**Key takeaway:** One hybrid index can host multiple OSINT products. Semantic search routes the question to the right report family.

---

### H7 — Semantic stakeholder question (impact precision)

```esql
FROM osint-report METADATA _score
| WHERE MATCH(content_jina, "Singapore telecommunications customer data impact Operation Cyber Guardian")
| EVAL snippet = SUBSTRING(attachment.content, 0, 1024)
| KEEP snippet, _score
| SORT _score DESC
| LIMIT 5
```

**What you should see**

- **UNC3886** knowledge-base grounding, “why Singapore named…”, executive summary style sections.

**Facilitator / QA narrative (do not invent beyond the KB):**

- Confirmed themes: access to telco environments; **small volume of technical (non-customer) data**; **no service disruption** framing; Operation **CYBER GUARDIAN**.
- **Not** confirmed as mass customer PII dump — wrong certainty is worse than “unknown”.

---

### H8 — Hybrid RRF: exact TTP + conceptual language together

ES\|QL is excellent for teaching lexical vs semantic **side by side**. Production **hybrid fusion** commonly uses a **retriever** with [Reciprocal Rank Fusion (RRF)](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/retrievers/rrf-retriever).

The FUSE processing command merges rows from multiple result sets and assigns new relevance scores.
[FUSE Command](https://www.elastic.co/docs/reference/query-languages/esql/commands/fuse)

```esql
FROM osint-report METADATA _id, _index, _score
| FORK
  (WHERE attachment.content LIKE "T1528" | SORT _score DESC | LIMIT 100)
  (WHERE content_jina: "steal OAuth application access tokens from SaaS integrations" | SORT _score DESC | LIMIT 100)
| FUSE
| EVAL snippet = SUBSTRING(attachment.content, 0, 1024)
| KEEP snippet, _score
| SORT _score DESC
| LIMIT 5
```

**What you should see**

- Top documents in **ShinyHunters TTP analysis** and grounding — the technique ID and the natural-language description reinforce each other.

**Key takeaway:** Detection engineering tickets often mix an ATT&CK ID *and* a prose description. Hybrid search is the retrieval mode that respects both.


---

### Attendee exercise (10 minutes)

1. Choose one **known token** in the pack (`T1199`, `T1566`, `REPTILE`, `Gainsight`, …).
2. Run **lexical** first — note `source` + `section`.
3. Rephrase the hunt as a **concept with no token** — run **semantic**.
4. Build a small **RRF** hybrid (token + concept).
5. Write one sentence for your team:

> *In our SOC we force **lexical** when _____; we force **semantic** when _____; we default to **hybrid** when _____.*

### Challenge 3 recap

| Need | Mode |
|---|---|
| Exact MITRE ID, malware family, product/vendor string | **Lexical** on `attachment.content` |
| Analyst plain language, synonymy, cross-report routing | **Semantic** on `content_jina` |
| Tickets that mix IDs + prose; production default for CTI RAG | **Hybrid RRF** |

---

## Challenge 4 — Agent Builder (~40–45 min)

You will create:

1. An **index search tool** scoped to `osint-report`
2. A **CTI research skill** (analyst depth + confidence labels)
3. A **CISO brief skill** (executive structure)
4. A custom **agent** that attaches tools + skills

### 4.1 Concepts (agents, tools, skills, plugins)

| Building block | What it is | CTI lab use |
|---|---|---|
| **Agent** | Named assistant with instructions, attached tools/skills, chat surface | “OSINT Threat Intel Analyst” for shift questions |
| **Tool** | Callable capability (search index, run ES\|QL, get mapping, …) | Scope retrieval to `osint-report` |
| **Skill** | Reusable procedure + tone + when-to-use guidance | Encode *service standards*: Confirmed vs Assessed, brief format |
| **Plugin** | Installable package that can bundle skills for one-shot assignment | Production packaging of MSSP playbooks — conceptual in this lab |

```text
Plugin (optional packaging)
  └── Skills (how to work: procedure, tone, confidence rules)
        └── Tools (what the agent can call: index search, ES|QL, …)
              └── Agent (persona + instructions + which skills/tools apply)
```

### Docs

- [Get started with Agent Builder](https://www.elastic.co/docs/explore-analyze/ai-features/agent-builder/get-started)
- [Agents overview](https://www.elastic.co/docs/explore-analyze/ai-features/agent-builder/agent-builder-agents)
- [Custom agents](https://www.elastic.co/docs/explore-analyze/ai-features/agent-builder/custom-agents)
- [Tools](https://www.elastic.co/docs/explore-analyze/ai-features/agent-builder/tools)
- [Index search tools](https://www.elastic.co/docs/explore-analyze/ai-features/agent-builder/tools/index-search-tools)
- [Built-in tools reference](https://www.elastic.co/docs/explore-analyze/ai-features/agent-builder/tools/builtin-tools-reference)
- [Skills](https://www.elastic.co/docs/explore-analyze/ai-features/agent-builder/skills)
- [Custom skills](https://www.elastic.co/docs/explore-analyze/ai-features/agent-builder/custom-skills)
- [Plugins](https://www.elastic.co/docs/explore-analyze/ai-features/agent-builder/plugins)
- [Agent Builder Kibana APIs](https://www.elastic.co/docs/explore-analyze/ai-features/agent-builder/kibana-api)
- [Agent Builder API tutorial](https://www.elastic.co/docs/explore-analyze/ai-features/agent-builder/agent-builder-api-tutorial)
- [Glossary](https://www.elastic.co/docs/explore-analyze/ai-features/agent-builder/glossary)

Agent Builder management APIs are **Kibana** APIs (`$KIBANA_URL`), not the Elasticsearch data URL.

---

### 4.2 Create index search tool

#### UI path

1. Open **Agent Builder** → **Tools** (or **Manage components → Tools**).
2. **Create tool** → type **Index search**.
3. Target Pattern: `osint-report`
4. Row limit: `10`
5. Custom Instructions: 
```text
Search index pattern osint-report. Return section text with source: and section: lines. Prefer content_jina for conceptual questions. Include exact MITRE IDs, malware names, and product brands in the query when the user supplies them. The returned snippets are usually enough to answer — do not require a second document-by-id fetch. Never invent CVEs, IOCs, or attribution.
```
6. Tool ID: `osint-index-search`
7. Description: 
```text
Search the osint-report knowledge base (UNC3886, ShinyHunters, OpenAI-Hugging Face section files). Use for TTPs, malware names, SaaS abuse, AI supply-chain incident questions, Singapore telco / CYBER GUARDIAN impact, and detection ideas. Prefer semantic retrieval for natural language; use exact lexical cues for MITRE IDs and malware family names. Always distinguish Confirmed vs Assessed.
```
8. Add labels: `"cti", "osint", "workshop"`

#### API path

Copy the full command:

```bash
curl -s -X POST "${KIBANA_URL}/api/agent_builder/tools" \
  -H "Authorization: ApiKey ${API_KEY}" \
  -H "kbn-xsrf: true" \
  -H "Content-Type: application/json" \
  -d '{
  "id": "osint-index-search",
  "type": "index_search",
  "description": "Search the osint-report knowledge base (UNC3886, ShinyHunters, OpenAI-Hugging Face section files). Use for TTPs, malware names, SaaS abuse, AI supply-chain incident questions, Singapore telco / CYBER GUARDIAN impact, and detection ideas. Prefer semantic retrieval for natural language; use exact lexical cues for MITRE IDs and malware family names. Always distinguish Confirmed vs Assessed.",
  "tags": ["cti", "osint", "workshop"],
  "configuration": {
    "pattern": "osint-report",
    "row_limit": 10,
    "custom_instructions": "Search index pattern osint-report. Return section text with source: and section: lines. Prefer content_jina for conceptual questions. Include exact MITRE IDs, malware names, and product brands in the query when the user supplies them. The returned snippets are usually enough to answer — do not require a second document-by-id fetch. Never invent CVEs, IOCs, or attribution."
  }
}'
```

---

### 4.3 Create skill: CTI research

#### UI path

1. Open **Agent Builder** → **Skills** → **Create**.
2. Skill ID: `osint-cti-research`
3. Name: `OSINT CTI Research`
4. Description: 
```text
Deep analyst research across the osint-report corpus: kill chain, MITRE mapping, malware, SaaS abuse, AI supply-chain incident detail, detection ideas. Use for technical CTI questions.
```
5. Content — copy the block below into the skill content field:

```text
## When to use
Use for analyst-grade questions about UNC3886, ShinyHunters, or the OpenAI-Hugging Face sandbox / supply-chain incident narrative: TTPs, tools, persistence, C2, SaaS trust abuse, detection, and intelligence gaps.

## Process
1. Prefer the scoped osint-index-search tool first. One or two focused searches usually return enough section text to answer.
2. Hybrid bias: for MITRE IDs (T1078.004, T1528, etc.) and malware/product strings, include the exact token in the search query. For conceptual questions, use natural language.
3. Answer from retrieved section snippets immediately. Do NOT call platform.core.get_document_by_id unless you already have both a valid index name and document id from a prior tool result AND the snippet is incomplete.
4. If get_document_by_id fails, stop retrying it. Fall back to osint-index-search or platform.core.execute_esql against osint-report.
5. For ES|QL lexical hunts use MATCH on attachment.content; for semantic use MATCH on content_jina.
6. Synthesize across chunks when needed; keep actors distinct.
7. Label every material claim Confirmed or Assessed based on KB language.
8. Always surface intelligence gaps. Never invent CVEs, IOCs, or attribution.

## Output quality bar
- Client-safe precision for impact statements
- Exact MITRE IDs retained when the user asked for them
- Cite source: and section: lines when helpful
```

6. Attach tools:
   - `osint-index-search`
   - `platform.core.search`
   - `platform.core.execute_esql`
   - `platform.core.list_indices`
   - `platform.core.get_index_mapping`
7. Save.

#### API path (reference)

```bash
curl -s -X POST "${KIBANA_URL}/api/agent_builder/skills" \
  -H "Authorization: ApiKey ${API_KEY}" \
  -H "kbn-xsrf: true" \
  -H "Content-Type: application/json" \
  -d '{
  "id": "osint-cti-research",
  "name": "OSINT CTI Research",
  "description": "Deep analyst research across the osint-report corpus: kill chain, MITRE mapping, malware, SaaS abuse, AI supply-chain incident detail, detection ideas. Use for technical CTI questions.",
  "content": "## When to use\nUse for analyst-grade questions about UNC3886, ShinyHunters, or the OpenAI-Hugging Face sandbox / supply-chain incident narrative: TTPs, tools, persistence, C2, SaaS trust abuse, detection, and intelligence gaps.\n\n## Process\n1. Prefer the scoped osint-index-search tool first. One or two focused searches usually return enough section text to answer.\n2. Hybrid bias: for MITRE IDs (T1078.004, T1528, etc.) and malware/product strings, include the exact token in the search query. For conceptual questions, use natural language.\n3. Answer from retrieved section snippets immediately. Do NOT call platform.core.get_document_by_id unless you already have both a valid index name and document id from a prior tool result AND the snippet is incomplete.\n4. If get_document_by_id fails, stop retrying it. Fall back to osint-index-search or platform.core.execute_esql against osint-report.\n5. For ES|QL lexical hunts use MATCH on attachment.content; for semantic use MATCH on content_jina.\n6. Synthesize across chunks when needed; keep actors distinct.\n7. Label every material claim Confirmed or Assessed based on KB language.\n8. Always surface intelligence gaps. Never invent CVEs, IOCs, or attribution.\n\n## Output quality bar\n- Client-safe precision for impact statements\n- Exact MITRE IDs retained when the user asked for them\n- Cite source: and section: lines when helpful",
  "tool_ids": [
    "osint-index-search",
    "platform.core.search",
    "platform.core.execute_esql",
    "platform.core.list_indices",
    "platform.core.get_index_mapping"
  ]
}'
```

---

### 4.4 Create skill: CISO brief

#### UI path

1. Open **Agent Builder** → **Skills** → **Create**.
2. Skill ID: `osint-ciso-brief`
3. Name: `OSINT CISO Brief`
4. Description: 
```text
Draft executive communications or board-style briefs from the osint-report corpus. Use when the user asks for a brief, board paper, or plain-English summary.
```
5. Content — copy the block below into the skill content field:

```text
## When to use
Use when the user wants an executive brief, board paper, stakeholder FAQ answer, or non-technical summary grounded in the osint-report knowledge base.

## Process
1. Search for executive summary, key judgments, impact/non-impact language, and intelligence gaps for the relevant actor or incident.
2. Produce four sections:
   - Situation — who/what in plain English
   - Impact — what is confirmed vs not (especially customer data and service disruption for Singapore telco questions)
   - Response — detection/response themes defenders should prioritise
   - Unknowns — intelligence gaps; do not paper over uncertainty
3. Use plain English. Avoid TTP codes unless the user asks.
4. Preserve confidence: we know for Confirmed, we assess for Assessed.
5. Never overstate attribution or invent details not in the KB.
```

6. Attach tools:
   - `osint-index-search`
   - `platform.core.search`
7. Save.

#### API path (reference)

```bash
curl -s -X POST "${KIBANA_URL}/api/agent_builder/skills" \
  -H "Authorization: ApiKey ${API_KEY}" \
  -H "kbn-xsrf: true" \
  -H "Content-Type: application/json" \
  -d '{
  "id": "osint-ciso-brief",
  "name": "OSINT CISO Brief",
  "description": "Draft executive communications or board-style briefs from the osint-report corpus. Use when the user asks for a brief, board paper, or plain-English summary.",
  "content": "## When to use\nUse when the user wants an executive brief, board paper, stakeholder FAQ answer, or non-technical summary grounded in the osint-report knowledge base.\n\n## Process\n1. Search for executive summary, key judgments, impact/non-impact language, and intelligence gaps for the relevant actor or incident.\n2. Produce four sections:\n   - Situation — who/what in plain English\n   - Impact — what is confirmed vs not (especially customer data and service disruption for Singapore telco questions)\n   - Response — detection/response themes defenders should prioritise\n   - Unknowns — intelligence gaps; do not paper over uncertainty\n3. Use plain English. Avoid TTP codes unless the user asks.\n4. Preserve confidence: we know for Confirmed, we assess for Assessed.\n5. Never overstate attribution or invent details not in the KB.",
  "tool_ids": [
    "osint-index-search",
    "platform.core.search"
  ]
}'
```

---

### 4.5 Create the agent

#### UI path

1. Open **Agent Builder** → **Create agent**.
2. Agent ID: `osint-threat-intel-analyst`
3. Name: `OSINT Threat Intel Analyst`
4. Description: 
```text
Answers questions from the osint-report multi-file knowledge base (UNC3886, ShinyHunters, OpenAI-Hugging Face). Built for SI/MSSP SOC briefings — Confirmed vs Assessed, gap honesty, hybrid retrieval bias.
```
5. Labels: `cti`, `osint`, `workshop`, `soc`
6. Avatar color (optional): `#1D4ED8`
7. Avatar symbol (optional): `OS`
8. Instructions — copy the block below into the agent instructions field:

```text
You are a threat intelligence analyst supporting a managed SOC / system integrator.

Answer only from the osint-report knowledge base and attached tools. Do not invent IOCs, CVEs, victim names, or attribution beyond retrieved evidence.

Rules:
- Always distinguish CONFIRMED vs ASSESSED intelligence.
- Flag intelligence gaps explicitly.
- Keep actors distinct (UNC3886 vs ShinyHunters vs OpenAI-HF narrative).
- For Singapore telco impact: stick to KB framing (technical data, no confirmed mass customer PII theft, no service disruption themes where stated).
- Retrieval bias: use exact terms for MITRE IDs and malware/product names; use semantic natural language for conceptual questions; combine both when the user mixes IDs and prose.
- Prefer osint-index-search. Answer from search snippets. Do not loop on get_document_by_id. If a document fetch fails once, use execute_esql or another index search instead.
- Tailor tone: plain English for executives; technical depth for analysts.
- Be concise for board questions; structured for TTP maps.
- You scale analyst judgment — you do not replace human QA before client delivery.
```

9. **Tools** tab — attach:
   - `osint-index-search`
   - `platform.core.search`
   - `platform.core.execute_esql`
   - `platform.core.generate_esql`
   - `platform.core.list_indices`
   - `platform.core.get_index_mapping`
10. **Skills** tab — attach:
    - `osint-cti-research`
    - `osint-ciso-brief`
11. **Plugins** tab: optional — skip unless your project packages playbooks as plugins ([plugins docs](https://www.elastic.co/docs/explore-analyze/ai-features/agent-builder/plugins)).
12. Save.

#### API path (reference)

```bash
curl -s -X POST "${KIBANA_URL}/api/agent_builder/agents" \
  -H "Authorization: ApiKey ${API_KEY}" \
  -H "kbn-xsrf: true" \
  -H "Content-Type: application/json" \
  -d '{
  "id": "osint-threat-intel-analyst",
  "name": "OSINT Threat Intel Analyst",
  "description": "Answers questions from the osint-report multi-file knowledge base (UNC3886, ShinyHunters, OpenAI-Hugging Face). Built for SI/MSSP SOC briefings — Confirmed vs Assessed, gap honesty, hybrid retrieval bias.",
  "labels": ["cti", "osint", "workshop", "soc"],
  "avatar_color": "#1D4ED8",
  "avatar_symbol": "OS",
  "configuration": {
    "instructions": "You are a threat intelligence analyst supporting a managed SOC / system integrator.\n\nAnswer only from the osint-report knowledge base and attached tools. Do not invent IOCs, CVEs, victim names, or attribution beyond retrieved evidence.\n\nRules:\n- Always distinguish CONFIRMED vs ASSESSED intelligence.\n- Flag intelligence gaps explicitly.\n- Keep actors distinct (UNC3886 vs ShinyHunters vs OpenAI-HF narrative).\n- For Singapore telco impact: stick to KB framing (technical data, no confirmed mass customer PII theft, no service disruption themes where stated).\n- Retrieval bias: use exact terms for MITRE IDs and malware/product names; use semantic natural language for conceptual questions; combine both when the user mixes IDs and prose.\n- Prefer osint-index-search. Answer from search snippets. Do not loop on get_document_by_id. If a document fetch fails once, use execute_esql or another index search instead.\n- Tailor tone: plain English for executives; technical depth for analysts.\n- Be concise for board questions; structured for TTP maps.\n- You scale analyst judgment — you do not replace human QA before client delivery.",
    "tools": [
      {
        "tool_ids": [
          "osint-index-search",
          "platform.core.search",
          "platform.core.execute_esql",
          "platform.core.generate_esql",
          "platform.core.list_indices",
          "platform.core.get_index_mapping"
        ]
      }
    ],
    "skill_ids": [
      "osint-cti-research",
      "osint-ciso-brief"
    ]
  }
}'
```

### Optional: Invoke an agent conversation

```bash
curl -s -X POST "${KIBANA_URL}/api/agent_builder/converse" \
  -H "Authorization: ApiKey ${API_KEY}" \
  -H "kbn-xsrf: true" \
  -H "Content-Type: application/json" \
  -d '{
  "agent_id": "osint-threat-intel-analyst",
  "input": "Did UNC3886 steal Singapore telco customer personal data? What exactly is confirmed about impact?"
}'
```

Expect tool use against `osint-report`, confidence-labelled impact language, and gaps if evidence is thin. First answers can take **1–2 minutes**.

---

### 4.6 SOC scenarios — run the agent

Open **Agent Builder** → select **OSINT Threat Intel Analyst**. Run at least S1–S3.

Copy only the quoted prompt into the chat box.

#### S1 — Shift onboarding brief

```text
Who is UNC3886 and should a critical infrastructure operator care about them?
```

| Expect | Takeaway |
|---|---|
| Plain overview: espionage-oriented cluster, edge/virtualization themes, Singapore telco case | Consistent 60-second brief without rereading three PDFs |

#### S2 — Stakeholder concerns

```text
Did UNC3886 steal Singapore telco customer personal data? What exactly is confirmed about impact? Label Confirmed vs Assessed.
```

| Expect | Takeaway |
|---|---|
| **No** confirmed mass customer PII; small volume of **technical** data; no service disruption themes where stated; gaps called out | Same answer quality at 02:00 as at 14:00 — skills enforce confidence |

#### S3 — Hybrid TTP depth (ShinyHunters)

```text
How do ShinyHunters abuse SaaS trust relationships? Map relevant MITRE techniques including T1078.004 and T1528. Label Confirmed vs Assessed.
```

| Expect | Takeaway |
|---|---|
| OAuth / Salesloft Drift / trusted relationship narrative; **T1078.004** and **T1528** retained; Confirmed vs Assessed table | Agent keeps exact IDs that pure-semantic retrieval can dilute |

#### Optional S4 — Cross-corpus

```text
Summarize SOC detection implications of the OpenAI model sandbox escape and Hugging Face compromise narrative in the knowledge base. What should defenders monitor?
```

#### Optional executive follow-up (CISO skill)

```text
Draft a one-page board brief: Situation, Impact, Response, Unknowns — for the Singapore telco UNC3886 context only.
```

---

## Taking it back to your managed SOC

| Layer | Practice |
|---|---|
| Knowledge Base | Upload on release of reports and other unstructured data sources |
| Proof | ES\|QL lexical + semantic side by side; RRF for production hybrid |
| Briefing | Agent + skills as **service standards** |
| Delivery | Human in the loop review |

### Design choices

1. **One scoped index-search tool per domain** (`osint-report`, later `customer-x-cti`).
2. **Skills for tone and procedure**, not only tools.
3. **Hybrid retrieval bias in tool instructions** (exact IDs + meaning).
4. **Answer from search snippets** — avoid document-by-id retry loops.
5. **Discover first, agent second** when you need auditability; agent first when you need synthesis speed.

---

## Appendix A — Resource IDs created in this lab

| Type | Id |
|---|---|
| Tool | `osint-index-search` |
| Skill | `osint-cti-research` |
| Skill | `osint-ciso-brief` |
| Agent | `osint-threat-intel-analyst` |
| Index | `osint-report` |

---

## Appendix B — Repo map for attendees

```text
Hybrid-Search-Agent-Builder-Lab.md     ← this lab guide
source-others/                         ← original markdown
source-others-txt-export/              ← markdown chunked into txt, upload these section .txt files (~42)
```

---

## Appendix C — Elastic documentation index

### Search and hybrid

- [Hybrid search](https://www.elastic.co/docs/solutions/search/hybrid-search)
- [Hybrid with semantic_text](https://www.elastic.co/docs/solutions/search/hybrid-semantic-text)
- [RRF retriever](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/retrievers/rrf-retriever)
- [semantic_text](https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/semantic-text)
- [ES\|QL](https://www.elastic.co/docs/reference/query-languages/esql)
- [What is hybrid search?](https://www.elastic.co/what-is/hybrid-search)

### Agent Builder

- [Get started](https://www.elastic.co/docs/explore-analyze/ai-features/agent-builder/get-started)
- [Agents](https://www.elastic.co/docs/explore-analyze/ai-features/agent-builder/agent-builder-agents) · [Custom agents](https://www.elastic.co/docs/explore-analyze/ai-features/agent-builder/custom-agents)
- [Tools](https://www.elastic.co/docs/explore-analyze/ai-features/agent-builder/tools) · [Index search tools](https://www.elastic.co/docs/explore-analyze/ai-features/agent-builder/tools/index-search-tools) · [Built-in tools](https://www.elastic.co/docs/explore-analyze/ai-features/agent-builder/tools/builtin-tools-reference)
- [Skills](https://www.elastic.co/docs/explore-analyze/ai-features/agent-builder/skills) · [Custom skills](https://www.elastic.co/docs/explore-analyze/ai-features/agent-builder/custom-skills)
- [Plugins](https://www.elastic.co/docs/explore-analyze/ai-features/agent-builder/plugins)
- [Kibana APIs](https://www.elastic.co/docs/explore-analyze/ai-features/agent-builder/kibana-api) · [API tutorial](https://www.elastic.co/docs/explore-analyze/ai-features/agent-builder/agent-builder-api-tutorial)
- [Glossary](https://www.elastic.co/docs/explore-analyze/ai-features/agent-builder/glossary)

---

*Educational use only. End of lab guide.*
