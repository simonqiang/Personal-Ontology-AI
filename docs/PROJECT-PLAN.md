# Project plan: local Mac implementation

## Outcome

Build a private, single-user workflow where Pi can Learn from one cleared Markdown source, prepare evidence-backed changes, let the owner approve and publish them through a separate script, then retrieve the resulting knowledge in a fresh Ask session. This is the first vertical slice. Dates are intentionally omitted; complete each milestone by its acceptance criteria.

## Milestones and task list

### M0 — Prepare a clean local project

| ID | Task | Depends on | Acceptance |
|---|---|---|---|
| M0-T1 | Create a dedicated project folder and initialize local Git | — | `git status` is clean; no personal vault data is present |
| M0-T2 | Install Pi using the current official Mac instructions; connect one API provider | M0-T1 | `pi --version` works; `/model` shows the selected model; a simple prompt returns |
| M0-T3 | Choose DeepSeek `deepseek-flash` **or** Z.AI `glm-4.7` after checking current ID, endpoint, account access, cost, and Pi compatibility | M0-T2 | A short prompt and a tool-using prompt both succeed; key is not in project files |
| M0-T4 | Create `.gitignore` before adding local content | M0-T1 | Inbox, archive, review, vault, state, credentials, and sessions are excluded; ignore behavior is inspected |

### M1 — Establish minimal data and skills

| ID | Task | Depends on | Acceptance |
|---|---|---|---|
| M1-T1 | Create the folders in `DESIGN.md`; add a tiny ontology vocabulary and note templates | M0-T4 | Empty project structure opens as a vault in Obsidian (optional) and as plain files |
| M1-T2 | Write Learn, Ask, Reflect skills and `AGENTS.md` using the stated rules | M1-T1 | Pi discovers all three project skills; each says draft only and requires evidence |
| M1-T3 | Define stable ID, source locator, assertion-kind, and relationship formats | M1-T1 | Two sample notes link by IDs and have resolvable source evidence |
| M1-T4 | Add a minimal local `state.json` shape and document which fields are permitted | M1-T1 | State contains only operational cursor/deduplication data and is ignored by Git |

### M2 — Implement the first vertical slice

| ID | Task | Depends on | Acceptance |
|---|---|---|---|
| M2-T1 | Add one short, public or explicitly cleared Markdown source to `inbox/` | M1-T1 | Source metadata includes origin, date/accessed date where relevant, and clearance basis |
| M2-T2 | Run Learn manually; prepare one batch in `review/` without touching approved notes | M1-T2, M1-T3, M2-T1 | Batch proposes only useful claims/objects; each relationship includes a source ID and precise locator/excerpt; duplicates/conflicts are explicit |
| M2-T3 | Inspect batch; correct/reject unsupported items; record the owner’s approval | M2-T2 | A human-readable approved batch is distinct from raw source and approved vault |
| M2-T4 | Implement deterministic validator and owner-run publisher; dry-run first, then explicit apply | M2-T3 | Dry run shows exact changes; invalid schema, evidence, endpoint, path, or unapproved item is rejected; no LLM is called during publish |
| M2-T5 | Commit the accepted result locally; deliberately recover a test note from Git history | M2-T4 | Approved files are committed; restore procedure succeeds without altering unrelated files |
| M2-T6 | Start a fresh Pi session and Ask one question whose answer requires the new knowledge | M2-T5 | Answer cites the published source and locator, distinguishes inference, and works without relying on the Learn session |

### M3 — Make the manual loop dependable

| ID | Task | Depends on | Acceptance |
|---|---|---|---|
| M3-T1 | Repeat M2 with a second cleared source including one duplicate or conflicting claim | M2 | Existing IDs remain stable; conflict is preserved for owner resolution; rejected changes never publish |
| M3-T2 | Capture a meaningful task outcome with Reflect | M2 | Reflect proposes a concise lesson only when evidence supports it; approval required before it affects memory or skills |
| M3-T3 | Record retrieval misses, review effort, and error types for representative everyday questions | M3-T1 | Notes identify observed problems; no infrastructure is added without evidence |
| M3-T4 | Create a local encrypted backup and verify recovery | M3-T1 | A sample vault file can be restored from backup; backup is not public GitHub |

### M4 — Optional automation, only after manual success

| ID | Task | Depends on | Acceptance |
|---|---|---|---|
| M4-T1 | Decide whether local scheduled preparation would remove a demonstrated repetitive step | M3 | Written problem and benefit; if none, leave launchd out |
| M4-T2 | Add a launchd job that only prepares a review batch, never publishes | M4-T1 | Idempotent, observable, easy to unload; no-op when there is no eligible input; manual approval remains required |

## Build order and implementation notes

1. Create structure and ignore rules before putting any personal content in it.
2. Keep early content synthetic or public. Do not use private historical conversation exports as initial data.
3. Implement the batch format and validator before any publisher write behavior. Fail closed.
4. Keep the publisher small: validate IDs, allowed operation types, evidence pointers, endpoints, and vault-relative target paths; show a diff; require explicit approval/apply; write only under `vault/`; report changed paths. Do not allow arbitrary shell or model-generated paths.
5. Use Markdown, standard library/runtime facilities, and Pi’s existing file/search tools. Add no dependency unless the standard library is insufficient and the reason is documented.
6. Version every schema change with a migration note. Keep schema and skills protected from automatic modification.
7. After each approved batch, make a local Git checkpoint. Git commits are manual or owner-initiated, never an automatic side effect of Learn.

## Acceptance scenarios

- **Unsupported inference:** Learn cannot publish a relationship lacking a source locator and evidence.
- **Duplicate entity:** Learn reuses a stable ID or flags a possible duplicate; it does not silently create a second approved object.
- **Conflict:** two sources disagree; both are retained with provenance and the claim remains unresolved until owner review.
- **Unsafe batch:** an unapproved operation, path traversal, missing endpoint, or unknown type is rejected before any write.
- **Recovery:** restore one edited note from Git and verify other notes remain unchanged.
- **Fresh-session retrieval:** Ask cites an approved note and its source evidence in a new session.
- **Privacy:** a clean Git status after adding sample personal runtime files shows they are ignored; inspect the proposed commit contents before every push.
- **No-op:** an empty inbox produces no review batch and no provider call in any later automation.

These are project acceptance checks, not tests run on the owner’s Mac. The plan author has not installed or exercised this system on the owner’s machine.

## Mac setup notes

Use the commands in `README.md`. Pi’s current installer is `curl -fsSL https://pi.dev/install.sh | sh`; the alternative npm install currently requires Node.js 22.19 or newer and uses `@earendil-works/pi-coding-agent`. Prefer the installer unless there is a reason to manage Pi through npm. Connect the API from inside Pi using `/login` or the provider’s supported environment mechanism; do not commit keys. Obsidian is optional and can open the `vault/` folder.

Before model setup, verify from primary docs:

- Pi supports the target API transport and current model/provider metadata.
- DeepSeek’s documented API ID is `deepseek-flash` (current model line DeepSeek-V4.1-Flash-1017); or Z.AI’s documented model is `glm-4.7`.
- Account access, region, billing, context limits, tool calls, privacy terms, retention, and applicable data rules suit the actual source material.

The provider API receives the text sent for inference. Local file storage does not make hosted inference local.

## GitHub package and publishing

Keep the remote private by default. Publish only `README.md`, `docs/`, `TODO.md`, `AGENTS.md`, reviewed skills, scripts, templates, and an appropriate `.gitignore`. Exclude the real `vault/`, `inbox/`, `archive/`, `review/`, `state.json`, Pi session/config directories and files, API keys, auth files, and source files. Never use `git add .` until ignore rules and `git status --ignored` have been inspected.

When ready, from the implementation folder:

```sh
git status --short
git diff --cached --stat
git diff --cached
gh auth status
gh repo create personal-ontology-ai --private --source=. --remote=origin
git push -u origin main
```

Stage only reviewed paths before running this sequence. The first command creates a **private** remote; the second pushes the current branch. If GitHub CLI is not installed, create a private empty repository through GitHub’s website, add its remote, inspect it, and push explicitly. Do not add a README/license/gitignore on GitHub if the local repository already contains them. Make a GitHub public only after a separate content review and explicit decision.

