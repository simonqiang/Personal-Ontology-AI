# Design: Personal Ontology AI v1.0

**Status:** minimal adaptive architecture and implementation baseline  
**Scope:** one person, one Mac, manual workflow first  
**Decision rule:** add infrastructure only after a repeated, measured limitation demonstrates the need.

## 1. Goal and operating model

The system should help one person collect cleared information, extract useful knowledge, connect it to existing knowledge, answer questions with evidence, and learn selectively from outcomes. The ontology is a useful layer over ordinary notes; not every document or fact needs to become an object.

Daily loop:

1. Put a permitted source in `inbox/` or ask Pi to Learn from it.
2. Pi reads and searches the vault, then drafts a grouped change batch in `review/`.
3. The owner checks evidence, conflicts, proposed links, and scope.
4. The owner invokes the separate publish script. It validates the reviewed batch and applies only approved changes.
5. Use Ask in a new or existing Pi session; cite evidence and mark uncertainty.
6. Use Reflect after meaningful outcomes to propose a small lesson or improvement for review.

The default is **draft, review, publish**. No model call, skill, timer, or file watcher may publish knowledge or modify core skills automatically.

## 2. Minimal architecture

| Part | Responsibility |
|---|---|
| Pi | Conversation, native file and shell tools, loading project skills |
| One hosted API model | Reasoning and extraction for the first implementation; no router |
| Obsidian-readable Markdown | Portable approved knowledge and sources |
| Learn / Ask / Reflect | Prompt and procedure guidance, loaded when relevant |
| Small scripts | Stable ID creation, validation, search helpers if needed, owner-run publication |
| `state.json` | Local-only processing cursor/deduplication metadata; not knowledge authority |
| Git | Local history and recovery checkpoints |
| launchd | Optional later trigger for preparing work; never an approval bypass |

No server, database, vector index, browser app, Docker, multi-agent design, or separate agent framework. Prefer ripgrep and Pi’s native tools for initial retrieval. If ordinary Markdown retrieval fails repeatedly, record examples before proposing any index.

## 3. Files and boundaries

```text
PersonalOntologyAI/
├── AGENTS.md
├── README.md
├── TODO.md
├── .gitignore
├── .pi/
│   └── skills/
│       ├── learn/SKILL.md
│       ├── ask/SKILL.md
│       └── reflect/SKILL.md
├── inbox/                 # local source drop; private by default
├── archive/               # original source material; private by default
├── review/                # pending proposals; private by default
├── vault/
│   ├── Ontology/          # schema and relationship vocabulary
│   ├── Objects/           # stable-ID entity notes
│   ├── Knowledge/         # curated claims, concepts, decisions, lessons
│   ├── Sources/           # source metadata and evidence pointers
│   ├── Experience/        # approved outcome-based lessons
│   └── Memory/            # bounded USER.md and MEMORY.md
├── scripts/               # deterministic local helpers
└── state.json             # ignored runtime state
```

The design documents and skills may be kept in GitHub. The actual vault, inbox, archive, review batches, state, credentials, and Pi sessions stay local unless the owner separately clears specific material. Use `.gitignore` as a second guard, not as the only privacy control.

## 4. Knowledge model

Keep the vocabulary small and let it evolve through reviewed proposals. A source is evidence; an object is a reusable entity; a knowledge note records a claim, concept, decision, or experience. A relationship is a typed assertion between stable IDs. Do not make a new object merely to summarize a document.

Minimum fields for a published object or claim:

```yaml
id: obj_01J...              # stable; never recycle
type: Person                # from the reviewed type vocabulary
label: Example
status: approved            # proposed | approved | deprecated
source_ids:
  - src_01J...
```

Minimum relationship record:

```yaml
id: rel_01J...
type: DECIDED_TO_USE
from: obj_01J...
to: obj_01K...
status: approved
evidence:
  source_id: src_01J...
  locator: "Heading: Decision; paragraph 2"
  excerpt: "We chose the Markdown-first approach..."
assertion_kind: user_decision # observed_fact | user_decision | opinion | inference
```

IDs are generated deterministically or once at draft creation and retained across edits. Labels and file paths may change; IDs do not. Every published relationship must resolve both endpoints and point to evidence. A model inference stays labeled as inference and cannot silently become a verified fact. Preserve disagreement as competing claims with separate provenance instead of overwriting it.

Use ordinary Markdown with YAML front matter. Keep the schema intentionally small. JSON state is operational metadata only; it must not duplicate the vault or contain personal content needed for recovery.

## 5. Three skills

- **Learn:** inspect one or more cleared sources; summarize only what is useful; search for existing entities and claims; draft additions, links, updates, duplicates, conflicts, and source pointers as one review batch. Never edit approved files directly.
- **Ask:** search relevant approved notes and source pointers; answer with source IDs and locators; distinguish evidence from inference; mention stale or conflicting information; propose a knowledge gap instead of inventing an answer.
- **Reflect:** after a meaningful task, identify a demonstrated outcome, correction, decision, or reusable lesson; propose a concise experience or skill change. Do not infer a general preference from one event; do not edit protected skills or memory automatically.

Skills are instructions, not a security boundary. The project instructions and the separate script must enforce the publication boundary.

## 6. Model and Pi integration

Start with one provider and one model. The current DeepSeek API chat-completions ID for its V4.1 Flash model line is `deepseek-flash` (the branded model version is DeepSeek-V4.1-Flash-1017). Z.AI documents `glm-4.7` as an alternate API model. Use a provider-native Pi integration if available; otherwise Pi documents OpenAI-compatible endpoints via `models.json`. Do not copy example credentials into project files. Confirm current endpoint, authentication, tool-calling and reasoning compatibility in the provider docs and Pi’s `/model` before relying on it.

Pi’s project skills live under `.pi/skills/`; project context can be given in `AGENTS.md`. Project-local Pi configuration and skills are executable/instructional inputs: review them and trust the folder only when you understand what will load. Use native Pi tools before creating extensions. No extension is required for the first slice.

## 7. Security and privacy

- Only ingest public material or content the owner has explicitly cleared for this use. “On my Mac” does not mean private from the inference provider: prompts and selected source text are sent to its API.
- Never give Pi API keys as file content or place them in Git. Keep Pi credentials in Pi’s user-level credential store or another protected secret mechanism.
- Do not feed personal, confidential, health, financial, employer, client, or licensed material unless its owner, terms, and provider policy clearly permit it.
- Keep the first run in a dedicated project directory. Review proposed shell commands, file writes, skills, scripts, and project settings. Avoid granting broad access to unrelated folders.
- The publish script is deterministic and owner-operated. It should accept only a reviewed batch, validate schema and evidence, show a dry-run diff by default, require an explicit apply flag, restrict writes to the vault, and fail closed on unknown operation types, duplicate IDs, missing endpoints, or invalid paths.
- Git is not a backup if the only copy is the same disk. After the manual workflow stabilizes, keep an encrypted backup outside the Mac. Do not sync personal vault content to GitHub as a backup.

## 8. Adaptation gates

Retain Markdown retrieval until real misses recur. Consider SQLite FTS only after recorded search misses or latency; semantic retrieval only after keyword search is insufficient on representative questions; a graph engine only after important queries cannot be expressed maintainably. Consider launchd only after manual runs are reliable and idempotent. Each change needs a concrete problem, a comparison, and a rollback path.

