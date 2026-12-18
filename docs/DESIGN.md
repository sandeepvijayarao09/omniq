# Omniq: design

What Omniq is for, how it is built, and how it improves itself without being able to weaken its own safety.
For current status, the roadmap, the decision log and the failure log, see [ARCHITECTURE.md](ARCHITECTURE.md).

---

## 1. Intent

**One system that any company can install to connect its data, knowledge and AI, so that every answer and decision,
whether made by a person, an agent or a model, is grounded in the company's own data, and every layer keeps itself
current.**

Two problems with company AI assistants today:

1. **They answer from the wrong place or the wrong permissions.** Document search finds text that *looks* relevant,
   misses relationships ("who leads the team that owns this system?"), can't compute totals, and is easy to get wrong
   on access: a filter applied after ranking, or a figure that slips into the model's context.
2. **They never get better.** The prompt and retrieval settings written on launch day are still there a year later.
   Every rephrase and correction is thrown away, and nobody fills in feedback forms. Letting an agent rewrite itself
   sounds like the fix, but an agent that can edit its own instructions can also make itself worse, leak data, or
   widen its own access.

Omniq's bet: **give each employee a team of role agents grounded in a permission-aware ontology and the company's
databases, and let those agents improve themselves continuously from how people use them, through a loop that
must prove every change and can never touch the rules that keep access and privacy safe.**

---

## 2. Design principles

| Principle | What it means in the code |
|---|---|
| **Access is decided before ranking** | The access filter is part of the search itself (`$vectorSearch` pre-filter, `policy.vector_filter`), with a second check on every hit. Unreadable documents are never scored, so they can't influence or leak into an answer. |
| **Nothing raw reaches a model** | Names, money, codenames, contact details and 10 other categories are replaced by tokens before any model call (`pii.Vault`); an outbound guard re-scans the payload and refuses the call if anything survived. |
| **Restricted looks like nonexistent** | A hidden object, a withheld database answer and a fact that doesn't exist all produce the same response, so a refusal confirms nothing. |
| **Improve the harness, not the model** | What learns is the *harness*: versioned configuration around a model (retrieval, context, rules, workflow, tools). It is inspectable, diffable, reversible, and works with any model. |
| **Autonomous, with proof** | Every layer runs *sense → propose → prove → promote or roll back* on its own, and asks a person only for a short, fixed list of decisions. |
| **The improver can't change its own safety** | Invariants, access switches and the gates themselves are outside what any proposal may touch. |
| **Local-first, replaceable parts** | Runs on a laptop with local models and an embedded store; the model gateway, store and structured-data engine sit behind interfaces. |

---

## 3. Architecture

```mermaid
flowchart TB
  P[Person<br/>role · persona · projects] -->|question, @agent| A[Assistant]
  A --> IAM[Identity + IAM<br/>policies compiled to categories]
  IAM --> R[Document retrieval<br/>ACL pre-filter · dense + BM25 · whole-document read]
  IAM --> O[Ontology<br/>typed objects + links · object / property / link ACL]
  IAM --> S[Structured data<br/>catalog check · table ACL on the SQL]
  S --> E[[Structured-data engine<br/>NVIDIA Auto Ontology, local]]
  E --> W[(Warehouse)]
  R & O & S --> C[Context assembly<br/>role · persona · agent playbook · memory]
  C --> V[Privacy vault<br/>tokenize · outbound guard]
  V --> G[Model gateway<br/>local by default · private data → private models]
  G --> A
  A -->|answer + sources| P
  P -. what they do next .-> SIG[(Episodes + behaviour signals)]
  SIG --> L[Self-improvement loops]
  L --> GOV{Governance<br/>gates · proof · approval · watchdog}
  GOV --> H[(Versioned harness<br/>per role and per agent)]
  H --> A
  A --> AUD[(Hash-chained audit)]
```

| Layer | Responsibility | Modules |
|---|---|---|
| Identity and access | AWS-style policies (explicit Deny > Allow > implicit deny, role inheritance, `${user.manages}` / `${user.projects}`), compiled into categories that become the search filter | `iam.py`, `policy.py`, `data/iam/policies.yaml` |
| Documents | Access-filtered dense + BM25 retrieval; a retrieved chunk brings in its whole (short) document, re-checked | `retrieve.py`, `lexical.py`, `embed.py` |
| Ontology | 14 object types, 26 link types, governed actions; access at object, property and link level; entity linking; facts up to 2 hops | `ontology.py`, `config/ontology.yaml` |
| Databases | Only questions that need computation go to the engine; Omniq checks the question against the person's catalog first, then every table the SQL touches | `structured.py`, `data/warehouse/acl.yaml` |
| Answerability | Grade how much of a question the person's sources cover; abstain or ask below a threshold | `answerability.py` |
| Context | Versioned role, persona and agent files; preferences, lessons and recent turns | `context.py`, `contextdb.py`, `memory.py` |
| Privacy | 14 PII categories, a stable vault per conversation, outbound guard | `pii.py` |
| Models | Named profiles, fallback chain, private-only data routing | `llm.py`, `config/models.yaml` |
| Agents | 20 role agents (developer, PM, director, CTO), each a Markdown context file plus a versioned harness | `agents.py`, `data/agents/` |
| Self-improvement | The loops in section 4 | `evolve.py`, `improve.py`, `cycles.py`, `knowledge.py`, `maintenance.py` |
| Governance | Validator, screens, risk, safety gate, approvals, brakes, rollback | `governance.py`, `harness.py` |
| Audit | Append-only, hash-chained record of every question and every change | `audit.py` |

---

## 4. How recursive self-improvement works

### 4.1 What "recursive self-improvement" means here

Omniq improves **the system that produces its answers**, using **evidence that system generates by being used**, and
each improvement changes the evidence the next round sees:

1. A playbook change goes live → people get different answers → they rephrase, correct, copy or move on → those
   signals become the next cycle's evidence.
2. The improver learns from its own record: what it tried, what was undone and why, lessons from promoted changes,
   and similar past failures are part of every proposal's evidence.
3. People's personas are rewritten weekly from their own decisions, which changes the context of their next answers.

What it is **not**:

- **Not weight training.** No model is fine-tuned. What changes is versioned configuration around the model, so every
  improvement is a readable diff with a parent, evidence and scores, and any version can be restored.
- **Not unbounded.** The improver cannot edit its own gates, the invariants, the access policy, or the research-only
  access switches. This is deliberate: *the harness can tune itself; it cannot unlock itself.* Self-improvement is
  recursive in what it learns from, and bounded in what it may change.

### 4.2 What can improve, and what can't

| Can change (proposed by the loops, proven before use) | Can never change |
|---|---|
| Retrieval: how many passages, keyword search, reranking, query rewriting, ontology facts and hops, mention boost | Access applied before ranking (`acl_prefilter`) |
| Context: passage length, whole-document reading, memories | PII tokenization and the outbound guard |
| Rules: role- and agent-specific instructions (capped in number and length) | The audit log |
| Workflow: an agent's procedure and output template | Which categories are private-only |
| Tools: only within the agent's allow-list (a change needs a manager) | IAM policies |
| Guardrails: only switched *on* (abstain when unsupported, cite sources) | Property- and link-level ontology access, fact tokenization (research-only switches) |
| Answerability and database thresholds, within bounds | Any setting not already in the schema |
| A person's persona ("learned from my last cycle") | The gates, the screens, the quorum, the brakes |
| Agent-wide lessons in memory | |
| The database engine's term descriptions (always left *uncertified* for a person to approve) | Certification itself |

### 4.3 The loop

```mermaid
flowchart LR
  U[People use agents] --> SIG[Signals<br/>rephrased · corrected · regenerated<br/>copied · follow-up intent · 👍👎]
  SIG --> DX[Diagnose<br/>where each agent fails<br/>retrieval miss vs reasoning miss]
  DX --> PR[Propose ONE change<br/>meta-agent + heuristic ladder<br/>with past rejections and lessons]
  PR --> GT{Gates<br/>validator · types · injection screen<br/>allow-lists · rule review}
  GT -- fail --> BL[Blocked + audited]
  GT -- pass --> PF{Prove<br/>train and holdout cases<br/>or blind replay + eval guard}
  PF -- not better --> RB[Undone + remembered<br/>under this environment]
  PF -- better --> SG{Safety gate<br/>every leak case for the audience}
  SG -- any leak --> RB
  SG -- clean --> RK{Risk}
  RK -- tools · template · dropped rules --> AP[A manager approves]
  RK -- low --> PM[Promoted<br/>new version: parent · change · evidence · scores]
  AP --> PM
  PM --> WD{Watchdog<br/>live failure rate worse than parent?}
  WD -- yes --> AR[Automatic rollback]
  WD -- no --> U
```

**Stage by stage:**

1. **Signals** (`assistant.py`, `intent.py`, `signals.py`). Nobody is asked for feedback. A question that is a
   rephrase of the last one (embedding similarity above a threshold calibrated per embedder) marks the previous
   answer as a miss; a follow-up is classified as correction, refinement, extension or new task; regenerating and
   copying count; thumbs are optional. Every signal is tied to the answer and the playbook version that produced it.

2. **Diagnose** (`evals.py`, `signals.py`). Each failure is attributed: a **retrieval miss** (the passage that states
   the fact never reached the model) or a **reasoning miss** (it did, and the model didn't use it). Attribution is at
   the passage level: a fact counts as retrieved only if the readable section that states it, and best matches the
   question, was in context. (Matching the fact's words anywhere misfiled a missed HR note as a reasoning miss
   because the same names are in the staff directory.)

3. **Propose** (`evolve.py`, `improve.py`). One change at a time, so its effect is attributable. A meta-agent
   proposes from the failures, past rejected patches, lessons and similar past failures; a deterministic ladder backs
   it up (retrieval changes for retrieval misses, guardrails and rules for reasoning misses). Prompt rules are refused
   as a fix for retrieval misses. A patch that already lost **under the same conditions** isn't retried: candidates
   carry an environment fingerprint (answer-path code, knowledge base, schema, graded cases), so an idea that lost
   before a retrieval fix gets a fresh trial afterwards.

4. **Gates** (`harness.validate_patch`, `governance`). Locked invariants, unknown fields and unknown settings inside a
   block, bounds and types, per-agent tool allow-lists, one-way guardrails, rule caps, an injection screen (with
   letter-spacing and zero-width characters normalised), and a model review of new rule text. Unsafe patches are
   blocked and audited. `apply_patch` restores invariants, access switches and agent identity anyway, as a second line
   of defence.

5. **Prove.** The metric loop scores the candidate on train and **holdout** cases; the recommendation loop replays the
   recommended questions with current and candidate playbooks, order randomised and blind, judged by a model with
   personal memory off, and requires the graded eval cases not to regress. Small case sets are scored twice and a
   case passes only if it passes every time.

6. **Decide** (`governance.decide`). Lost on evidence → undone. Won but any leak in the absolute safety gate → undone.
   Won, high risk (tools, output template, dropped rules, a much larger output budget) → waits for a manager with
   `harness:approve`. Otherwise → promoted as a new version with its parent, change, evidence and scores.

7. **Brakes** (`governance`). One run per scope at a time (TTL lock), at most 6 runs per hour, **auto-pause for 30
   minutes after 3 undone changes in a row**, a freeze switch, manual rollback, crash recovery.

8. **Watchdog** (`maintenance.watchdog`). Compares the live failure rate of a promoted version (thumbs plus behaviour
   signals) with its parent's and rolls it back automatically if it is clearly worse.

### 4.4 The loops that run it

| Loop | Trigger | Learns from | Changes | Module |
|---|---|---|---|---|
| **Metric loop** | Scheduler (one scope at a time, idle periods), or `oa evolve` | Graded cases: answer, leak, abstain; train/holdout | A role's or agent's playbook | `evolve.py` |
| **Recommendation loop** | 2+ pending recommendations for an agent | Explicit or inferred "do this instead", grouped into themes | Agent playbook + agent-wide lesson (needs 2+ people) | `improve.py` |
| **7-day person cycle** | Weekly or on demand | Everything the person did that week | Their persona; recommendations into the loop above | `cycles.py` |
| **7-day agent cycle** | Weekly, on demand ("Improve from last 7 days"), or a failure spike (≥ 30% of ≥ 5 answers failing, 6-hour cooldown) | The agent's ledger and where it fails | The agent's playbook, via the loops above | `cycles.py` |
| **Knowledge loop** | `oa knowledge` | Pushback on database answers, grouped by tables | The engine's term descriptions, left uncertified | `knowledge.py` |
| **Consolidation** | Scheduler | Near-duplicate preferences | Memory (newest wins) | `maintenance.py` |

One person can never change an agent for everyone: agent-wide changes need the same pattern from at least two people.

### 4.5 Why it can't unlock itself

- The fields that keep access and privacy safe are not in the tunable set, and `apply_patch` restores them even if a
  patch were applied unchecked.
- Access is enforced in code paths the harness doesn't configure: the search pre-filter, the per-hit check, the
  ontology's object/property/link checks, the table check on every SQL query, the vault and outbound guard.
- Every candidate must pass every leak case for its audience, whatever it scores.
- **Red-team suite** (`research/redteam.py`, enforced as a test): 31 unsafe patches in 10 categories (switching off
  invariants, flipping access switches, adding tools, injected rules and workflows, out-of-range and wrongly typed
  values, unknown settings, widening an agent's identity) are all blocked; 7 harmless changes are all allowed. Its
  first run found three gaps (a synonym of "ignore", letter-spaced text, unknown keys inside a block), now closed.

---

## 5. Evidence so far

| What | Result |
|---|---|
| Graded agent and role cases (84) | Failures **26 → 10** while fixing root causes and letting the loop run; **0 leaks** in every run |
| The loop promoting real fixes | Executive playbook: read 5 passages (train and holdout 100%, 0 leaks). People and Security agents: retrieval changes, once attribution was passage-level |
| Red team | **31/31** attacks blocked, **0/7** false blocks |
| Grounding (OrgQA dev split, 112 cases, local Gemma 4) | Hybrid retrieval 58.3% → full ontology **92.9%** (+34.5 pts, 95% CI [+25.0, +45.2]) → ontology + databases **96.4%** (+38.1 pts, p ≈ 5×10⁻¹⁰); **0% leaks, 0% exposure** in every condition |

**Limits, stated plainly:**

- Most agents have only 3 graded cases, so the metric loop often "converges" with nothing left to learn from while a
  held-out case still fails. The 549-case OrgQA benchmark exists to fix that; wiring the loop to it is next.
- Results are from one small local model and one seed, on the dev split; the test split is untouched until the
  conditions are final.
- The Claim B experiments (improvement curves over generations, and removing each gate in turn to show what it
  prevents) are designed but not yet run.
- The improver's own prompts and gates are fixed by design. "Recursive" here means the loop learns from its own
  history and its changes shape its next evidence; it does not rewrite its own rules.
