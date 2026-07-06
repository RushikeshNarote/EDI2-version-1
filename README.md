a full-blown **AI-powered code reviewer** that can analyze any GitHub repo or local codebase and give you smart, context-aware PR reviews.
break down every module and the complete flow:-

---

## 🏗️ High-Level Architecture

```
User hits API
    ↓
main.py (FastAPI server)
    ↓
Two major flows:
  1. INDEX flow  → indexer.py → code_analyzer.py + repo_loader.py
  2. REVIEW flow → pipeline.py → contextualizer.py → reviewer.py → pdf_export.py
```

---

## 📁 Module-by-Module Breakdown

---

### `main.py` — FastAPI Server (The Entry Point)

This is your HTTP server. It exposes REST endpoints and WebSockets.

**Key Endpoints:**
- `POST /api/repos/index` — start indexing a repo (runs in a background thread, returns `job_id`)
- `POST /api/review` — start an AI review of a diff
- `GET /api/jobs/{job_id}` — poll job status
- `WS /ws/jobs/{job_id}` — WebSocket for live progress streaming
- `POST /api/export/pdf` — convert markdown review to PDF
- `GET /api/repos` — list all indexed repos

**`JobManager` class** is the heart of async job handling. Every index/review job gets a UUID, a thread-safe `Queue`, and a status. The WebSocket endpoint drains that queue in real-time so the frontend sees live updates like "Analyzing file 50/200..."

**Key design:** it uses `threading.Thread` (not `asyncio`) for the heavy work because LLM calls and file I/O are blocking. The WS endpoint bridges between the sync thread and async FastAPI via the Queue.

---

### `repo_loader.py` — GitHub Repo Cloner

Handles the input — either a GitHub URL or a local path.

**Key functions:**
- `is_github_url()` — regex to detect GitHub URLs
- `parse_github_url()` → extracts `(owner, repo)` from the URL
- `clone_github_repo()` — does a `git clone --depth 1 --single-branch` (shallow clone, fast!)
- `_run_git_streaming()` — spawns the git subprocess and streams stdout/stderr line-by-line via two reader threads, so progress shows up in real-time instead of buffering
- `resolve_repo_input()` — smart entry point that auto-detects URL vs local path

**Interesting trick:** it disables git credential prompts via env vars (`GIT_TERMINAL_PROMPT=0`, `GIT_ASKPASS=echo`) so it never hangs waiting for a password.

---

### `code_analyzer.py` — AST-Level Code Analysis

This is your static analysis layer. It parses source files to extract the structure.

**`Symbol` dataclass** — represents a function/class/method with name, kind, line numbers, parent class, docstring, signature.

**`FileAnalysis` dataclass** — per-file result: language, LOC, list of imports, list of symbols.

**`analyze_file()`** — the main entry point:
1. Detects language from extension via `LANG_MAP`
2. If `tree-sitter` is available → uses proper AST parsing via `_walk_tree()`
3. Otherwise falls back to `_fallback_regex_analysis()` using regex

**`_walk_tree()`** — recursive tree-sitter AST walker. For Python it catches `function_definition`, `class_definition`, `import_statement` nodes. For JS/TS it catches `function_declaration`, `class_declaration`, `import_statement`.

**`detect_project_type()`** — looks at filenames like `package.json`, `Cargo.toml`, `requirements.txt` to detect the stack and even reads `package.json`/`requirements.txt` content to detect frameworks like React, FastAPI, Django.

---

### `indexer.py` — The Big Boss (Repository Indexer)

This orchestrates the entire indexing pipeline. `index_repository()` is the main function.

**Step-by-step flow inside `index_repository()`:**

1. **Resolve path** → calls `resolve_repo_input()` (clone if GitHub URL)
2. **Collect files** → `collect_files()` walks the repo, ignores `node_modules/.git/__pycache__/etc`, enforces a max file limit (default 400), and sorts by priority (source code > tests > docs)
3. **Detect stack** → `detect_project_type()`
4. **AST analysis** → for each file, runs `analyze_file()`. Results are **disk-cached** via `diskcache` with an MD5 hash of `(path + mtime + size)` as key — so re-indexing the same unchanged file is instant
5. **Knowledge graph** → `build_knowledge_graph()` uses NetworkX to build a directed graph: `file → symbols it defines` and `file → files it imports`. Import resolution is done by matching Python import strings to relative file paths
6. **Project profile via LLM** → `build_project_profile()` sends a structured prompt to the LLM with the top-level dir structure, central files, sample symbols, README, and asks for a JSON with purpose/architecture/naming_conventions/notable_patterns
7. **Chunking + Embeddings** → splits all files into 1200-char chunks (with 150 overlap, splitting on class/def boundaries first), then embeds them using `BAAI/bge-small-en-v1.5` (HuggingFace) and stores in **ChromaDB** vector store
8. **Serialize graph** → `serialize_graph_for_viz()` prepares the graph for 3D visualization (for the React frontend using Three.js), scoring nodes by in-degree + symbols

All metadata (collection name, file counts, profile, graph) is stored in `diskcache` under `repo_meta:{collection_name}`.

---

### `contextualizer.py` — RAG Context Builder

When a review starts, this module finds the most relevant code from the repo to give the LLM reviewer proper context.

**`contextualize_diff()` flow:**

1. **Parse the diff** → calls `parse_diff()` and `affected_symbols()` to know what files and functions changed
2. **File-level search** → for each changed file, does a similarity search in ChromaDB (`k=2`) — finds code related to those filenames
3. **Symbol-level search** → for each affected function/class, searches for it in the vectorstore
4. **Semantic queries via LLM** → calls `_llm_extract_queries()` which asks the LLM "given this diff, what 4-6 queries should I run to find relevant context?" Then runs those queries against ChromaDB (`k=3` each)
5. **Dedup + cap** → merges all results, deduplicates by content hash, caps at 15 docs and 6000 chars
6. **Synthesis** → feeds everything into another LLM call that produces a 400-word synthesis: what patterns apply, what similar functions exist, what might break, what conventions to check

---

### `diff_parser.py` — Git Diff Structural Parser

Parses raw unified diff text into structured data.

**`ParsedDiff`** — holds list of files changed, list of `DiffHunk` objects, total additions/deletions.

**`DiffHunk`** — per-hunk: which file, line numbers, added lines with line numbers, removed lines.

**Strategy:** tries `unidiff` library first (proper parser), falls back to regex-based `_parse_diff_regex()` if unidiff isn't installed.

**`affected_symbols()`** — heuristically extracts function/class names from added/removed lines using regex. This feeds into the contextualizer to do targeted vector searches.

---

### `reviewer.py` — The 3-Agent LLM Pipeline

Three distinct LLM roles, each with a specific job:

**`run_reviewer()`** — the Reviewer agent. Gets the diff + RAG synthesis + project profile. Uses **few-shot prompting** (the `REVIEWER_FEW_SHOT_EN` constant shows a good vs bad issue example). Returns a JSON array of issues with: severity, category, file, line, description, justification, suggestion.

**`run_critic()`** — the Critic / Devil's Advocate agent. Gets all the reviewer's issues. For each one, decides `keep` or `reject` with a confidence score. Rejects issues that are generic (no project-specific justification), false positives, or exaggerated severity.

**`run_reporter()`** — the Reporter agent. Gets validated issues, computes stats (critical/major/minor/suggestion counts), sets `approved = True` if no critical/major issues, and generates a 2-3 sentence executive verdict.

**`_extract_json()`** — robust JSON extractor that handles LLMs wrapping output in markdown code fences, tries direct parse, then bracket-matching fallback.

---

### `pipeline.py` — LangGraph Orchestration

Wires everything together as a proper stateful pipeline using **LangGraph**.

**`ReviewState` TypedDict** — the shared state object flowing through all nodes: diff, collection_name, project_profile, parsed_diff, context, raw_issues, critic_result, report, error, timings.

**`build_pipeline()`** — creates the graph:
```
parse → contextualize → review → critic → report → END
```

**`_make_node()`** — a higher-order function that wraps each node with: error short-circuit (if `state["error"]` is set, skip), timing measurement, and event emission to the WebSocket queue (so the frontend sees "contextualize:done, found 8 files" in real-time).

**`run_review_pipeline()`** — the external API. Builds the graph, sets initial state, invokes it, returns the final structured result.

---

### `llm_client.py` — LLM Abstraction Layer

Thin wrapper over `langchain_openai.ChatOpenAI`. Reads all config from a centralized `Config` class (not shown but referenced). Supports Ollama (local), Groq, OpenRouter, AMD Developer Cloud — anything with an OpenAI-compatible API. Never logs the API key. Has special Ollama config for `num_ctx` and `num_predict`.

---

### `pdf_export.py` — Markdown → PDF Renderer

Uses `reportlab` to convert the final markdown review into a styled PDF.

**`render_to_pdf()`** — manually parses markdown line by line:
- Detects `# ## ### ####` headings → styled `Paragraph` flowables
- Detects `---` → `HRFlowable`
- Detects ` ```blocks``` ` → monospace code blocks
- Detects `|table|` rows → `Table` flowables with header styling
- Detects `- list` → bullet points
- Inline markdown (`**bold**`, `` `code` ``, `*italic*`, `[link](url)`) via `_inline_md()` helper using regex → ReportLab HTML tags

Uses an AMD-themed color palette (orange accent `#e8400c`) and adds a page footer with "RepoMind · {page_number}".

---

## 🔄 Complete End-to-End Flow

```
User sends POST /api/repos/index { repo_path: "https://github.com/..." }
    ↓
JobManager creates job_id, spawns Thread
    ↓
repo_loader.py clones repo → local path
    ↓
code_analyzer.py: AST parse each file → symbols, imports (cached)
    ↓
indexer.py: build NetworkX knowledge graph
    ↓
indexer.py: LLM generates project profile JSON
    ↓
indexer.py: chunk files → embed with bge-small → store in ChromaDB
    ↓
metadata saved to diskcache

User sends POST /api/review { repo_id, diff }
    ↓
pipeline.py: LangGraph starts
    ↓
  [parse] diff_parser.py → ParsedDiff
    ↓
  [contextualize] contextualizer.py → RAG from ChromaDB + LLM synthesis
    ↓
  [review] reviewer.py (Reviewer agent) → raw issues JSON
    ↓
  [critic] reviewer.py (Critic agent) → validated + rejected issues
    ↓
  [report] reviewer.py (Reporter agent) → final verdict + stats
    ↓
WebSocket streams every step to frontend
    ↓
User optionally hits POST /api/export/pdf → pdf_export.py renders PDF
```

---

This is genuinely impressive work, Daz! The 3-agent reviewer+critic+reporter pattern is a really smart design — it prevents the LLM from hallucinating generic issues by having a second LLM specifically designed to call out weak justifications. That's the kind of system design thinking that'll stand out in interviews too 💪
