# Prompt Experiments — node-express-realworld-example-app

A comparison of vague vs. structured prompts across five tasks performed during this session. Each experiment documents both prompt versions, what each actually produced, and a technical explanation of why structure changed the output.

---

## Experiment 1 — Codebase Exploration

### Vague prompt

> "Look at this codebase and tell me what you find."

### Structured prompt (used in this session)

> Explore this repository without changing files first. Identify:
> 1. Tech stack
> 2. Entry points
> 3. Main modules
> 4. Request flow
> 5. Auth flow
> 6. Data model
> 7. Database access pattern
> 8. Testing strategy
> 9. Configuration files
> 10. Potential bugs or risks
>
> Cite exact files and functions for every finding. Do not invent anything.

### Result comparison

**Vague prompt — likely output**

A paragraph-level summary: "This is a Node.js Express API using TypeScript and Prisma. It has routes for users, articles, and tags. Auth is handled with JWT." Possibly 200–400 words. No file references. No line numbers. No security findings unless they happen to be obvious. High probability of omitting the `demo` flag behavior, the double-`await` defect, and the non-atomic tag update.

**Structured prompt — actual output**

A 1,200-word report organized into ten named sections. Every finding cited a file path and line number. The bug table contained 12 distinct issues with severity ratings, including non-obvious ones such as: the `'superSecret'` fallback appearing in *two* files (`auth.ts:16,21` and `token.utils.ts:4`), the dead 403 branch in `deleteComment`, and the `@default(now())` vs `@updatedAt` distinction in `schema.prisma`. The testing section named specific test counts per file and flagged the one TODO stub in `tag.service.test.ts`.

### Why the structured prompt performed better

**Enumerated scope eliminates drift.** The ten numbered items act as a checklist the model works through sequentially. Without them, the model satisfies "tell me what you find" as soon as it has enough material to form a coherent paragraph — typically after covering the obvious layers (framework, routing) and stopping before the subtle ones (data model edge cases, test coverage gaps).

**"Cite exact files and functions"** shifts the output contract from prose to evidence. This single instruction changed the format from "Express handles auth with JWT middleware" to "`auth.ts:15–19` exports `auth.required` using `expressjwt({secret: process.env.JWT_SECRET || 'superSecret', ...})`". The specific quote is what surfaced the hardcoded fallback; a prose description would have said "JWT is used" and moved on.

**"Do not invent anything"** is a negative constraint that suppresses plausible-but-unverified claims. Without it, a model that has seen dozens of Express codebases will fill gaps from training-data pattern-matching — e.g. stating that `helmet` is used for security headers (it is not present in `package.json`) or that `express-validator` handles input validation (also absent).

---

## Experiment 2 — Documentation (CLAUDE.md)

### Vague prompt

> "Write a README for this project."

### Structured prompt (used in this session)

> Create a CLAUDE.md for this repository. Include:
> - Project overview
> - Tech stack
> - Key folders and files
> - Architecture summary
> - Important commands
> - Environment variables
> - Request flow
> - Auth/data flow
> - Testing and validation commands
> - Coding conventions
> - Notes for future Claude Code sessions
>
> Save it as CLAUDE.md.

### Result comparison

**Vague prompt — likely output**

A generic README with an installation section, a "Usage" section showing `npm start`, and a short description copied from the project name. Would likely omit: the `npx prisma generate` prerequisite, the `NODE_ENV=development` Prisma caching behavior, the exact JWT secret fallback risk, the `auth.required` vs `auth.optional` distinction, and the fact that `npm test` delegates to `nx test` (not raw Jest). High probability of fabricating a `.env.example` file format that doesn't exist in the repo.

**Structured prompt — actual output**

A 700-word CLAUDE.md with twelve named sections. Commands table verified against `package.json` scripts (confirmed all three delegate to `nx`). Environment variable table included the exact default value (`'superSecret'`) with an inline warning. Architecture section included the service-layer constraint ("controllers must not import `prisma-client` directly") as a coding convention. The "Notes for future Claude Code sessions" section captured non-obvious operational details: Prisma client global caching only activates under `NODE_ENV=development`, and the seed script calls `ts-node` via the `prisma.seed` key rather than via the `nx` executor.

### Why the structured prompt performed better

**File name as contract.** "Save it as CLAUDE.md" is not cosmetic. CLAUDE.md is a file Claude Code reads at session start to orient itself. Naming it explicitly communicates the intended reader and purpose, which changes the register: the content should be machine-actionable (commands that can be copy-pasted, exact variable names) rather than human-marketing (paragraph prose about how the project is "a full-featured API"). The vague prompt "write a README" anchors to a different genre entirely.

**Section titles as output types.** Each bullet in the structured prompt specifies a *kind* of content, not just a topic. "Important commands" implies a table or code block with runnable strings. "Notes for future Claude Code sessions" implies operational gotchas a developer wouldn't know from reading the source — a different information type than "Architecture summary". A vague prompt produces one undifferentiated genre; a structured prompt produces a document with distinct, purposeful sections.

**Precluding harmful defaults.** The explicit section list left no room for the model to substitute its own defaults — e.g. adding a "Contributing" section (generic filler) or a "License" section (already in `package.json`). Every section had a clear purpose tied to this specific repo and this specific use case (in-session AI assistance).

---

## Experiment 3 — Diagram Generation

### Vague prompt

> "Make some diagrams for this codebase."

### Structured prompt (used in this session)

> Create three Mermaid diagrams and save them under docs/diagrams:
>
> 1. `docs/diagrams/architecture.md` — High-level architecture diagram
> 2. `docs/diagrams/request-sequence.md` — Sequence diagram for a typical API request
> 3. `docs/diagrams/er-or-state.md` — ER diagram or state diagram based on the Prisma schema/data model
>
> Use only code-verified relationships.

### Result comparison

**Vague prompt — likely output**

One diagram, probably a simple flowchart: `Client → Express → Database`. No sequence detail, no Prisma model fields, no error paths. Saved to an arbitrary filename like `diagram.md` or embedded inline in the chat. High probability of inventing relationships not present in the code — e.g. drawing a direct connection from `auth.controller` to `prisma-client` (which doesn't exist; controllers call services, which call Prisma).

**Structured prompt — actual output**

Three files at exact paths. The architecture diagram (21 nodes, verified edges) included the global error handler as a side-path, the `auth.optional` vs `auth.required` split at the controller level, and the static-asset server as a separate branch. The sequence diagram traced `POST /api/articles` through all five layers — including the `connectOrCreate` tag upsert inside `prisma.article.create` — plus a second diagram for the JWT failure path. The ER diagram reproduced all four Prisma models with exact field types and the `@unique`, `FK`, and `optional` annotations, plus a table of all three cascade-delete rules with their direction.

### Why the structured prompt performed better

**"Three diagrams" prevents false completeness.** A vague request is satisfied by the first reasonable artifact produced. Specifying three forces the model to produce representations at different levels of abstraction: topology (architecture), temporal flow (sequence), and data structure (ER). These three types answer different questions and expose different classes of bugs — the sequence diagram surfaced the `connectOrCreate` tag behavior; the ER diagram surfaced the `@default(now())` vs `@updatedAt` issue.

**Diagram type names carry format contracts.** "Sequence diagram" in Mermaid means `sequenceDiagram` syntax with `participant`, `->>`  and `-->>` arrows. "ER diagram" means `erDiagram` syntax with cardinality notation. Specifying the type removed the model's discretion to represent everything as a generic `flowchart TD`, which would have obscured the temporal and relational structure.

**"Use only code-verified relationships"** is the most impactful single constraint. Diagrams are a high hallucination-risk output type because they look authoritative. Without this constraint, plausible-but-wrong edges appear: a controller importing a model directly, a service calling another service, middleware touching the database. The constraint forced re-reading import headers immediately before drawing each edge, which is why the final diagram correctly shows `article.service.ts` importing `profile.utils` (for `profileMapper`) but not importing `profile.service` — a subtle distinction that a pattern-matching approach would have gotten wrong.

---

## Experiment 4 — Bug Audit

### Vague prompt

> "What bugs are in this code?"

### Structured prompt (used in this session)

> Audit this repository conservatively for possible bugs or risks.
>
> For each finding include:
> - ID
> - Severity: High / Medium / Low
> - File reference
> - Description
> - Evidence from code
> - Verification status: Confirmed / Suspected / Not verified
> - Hallucination risk: Low / Medium / High
> - Suggested fix
>
> Do not list issues unless there is code evidence.

### Result comparison

**Vague prompt — likely output**

A bullet list of 3–5 issues, probably: "no input validation", "JWT secret could be stronger", "no rate limiting", "error handling could be improved". All phrased at the category level, none citing specific lines. Would likely miss: the dead 403 branch in `deleteComment` (BUG-003 — requires understanding the query filter interaction), the non-atomic tag update (BUG-007 — requires understanding Prisma transaction scope), and the `getCurrentUser` null cast (BUG-009 — requires reading the `as User` typecast on line 143). High probability of listing "SQL injection" as a risk despite the codebase using Prisma, which parameterizes all queries.

**Structured prompt — actual output**

Thirteen findings, each with a prose description, a verbatim code excerpt at the exact line, a suggested fix with corrected code, and explicit `Hallucination risk` and `Verification status` fields. The output correctly distinguished between `Confirmed` (defect visible in static reading alone) and `Suspected` (depends on Prisma P2025 runtime behavior). BUG-006 was the only `Suspected / Medium` finding — `favoriteArticle` throwing P2025 is a well-documented Prisma behavior, but was not runtime-tested. Every other finding was `Confirmed / Low` because the defect was fully visible in the source.

### Why the structured prompt performed better

**A required schema forces completeness per finding.** When the output format mandates a "Evidence from code" field, the model cannot emit a finding without locating a quote. This filters out pattern-matched assumptions ("probably has no input validation") because a quote either exists or it doesn't. Requiring a verbatim excerpt also catches errors in the model's own reasoning: if the code quote contradicts the described bug, the finding is discarded.

**`Hallucination risk` field as self-audit.** Asking the model to explicitly rate its own hallucination risk on each finding creates a metacognitive step that surfaces uncertainty rather than hiding it. BUG-006 (Prisma P2025 behavior) was correctly marked `Medium` because it depends on Prisma's documented but not locally-observed error codes. Without this field, the finding would have been stated with the same confidence as findings derived from literal source text.

**"Do not list issues unless there is code evidence"** is a hard negative constraint that works differently from "be accurate". It shifts the burden from the model's confidence to the existence of artifact: the question is not "am I confident this is a bug?" but "can I paste a quote right now?" This rejected several plausible-sounding issues — missing HTTPS enforcement, missing helmet middleware, absence of request-id tracing — that are legitimate concerns but have no evidence in the `src/` files.

**Severity scale defined in the prompt, not assumed.** Defining "High = can compromise security, data integrity, or cause silent data loss" rather than leaving the model to apply its own severity rubric produced consistent triage. The hardcoded JWT secret was correctly rated High (security compromise) while the double-`await` was Low (no runtime effect). Without an explicit scale, severity ratings across a 13-item list tend to cluster in the middle due to regression-to-the-mean in language model confidence.

---

## Experiment 5 — Exploration Log

### Vague prompt

> "Keep a log of what you did."

### Structured prompt (used in this session)

> Create docs/exploration-log.md.
>
> Include timestamped entries with:
> - Prompt used
> - Files inspected
> - Findings
> - Confidence level
> - Follow-up questions or uncertainties

### Result comparison

**Vague prompt — likely output**

A short chronological list: "Explored the codebase. Created CLAUDE.md. Made three diagrams. Made a visualization." No file-level detail. No uncertainty captured. No confidence ratings. The document would be informative for about 24 hours and then become noise with no actionable residue.

**Structured prompt — actual output**

A 1,400-word log with four timestamped entries. Each entry contained a table of every specific file read (not just the module name — exact paths like `src/tests/services/tag.service.test.ts`) and a finding-level confidence rating. The "Follow-up questions" sections surfaced five non-obvious uncertainties that static analysis alone cannot resolve: whether `JWT_SECRET` is set in the deployment environment; whether `updatedAt` on `Article` is ever explicitly set in `updateArticle` (it is — `updatedAt: new Date()` on line 354 — but this was noted as worth verifying); whether a single author can create two articles with the same title without hitting the unique-slug constraint; and whether the Prisma global cache causes issues outside `NODE_ENV=development`. The log closes with a cross-entry summary table of all six open questions with a suggested verification method for each.

### Why the structured prompt performed better

**Timestamped entries create audit trail, not activity summary.** "Keep a log" produces a retrospective summary — it describes what happened at a high level. Timestamped entries with a fixed schema produce a record that can be replayed: given entry 1, you can reconstruct what was known before entry 2 started. This distinction matters when a follow-up session needs to know not just *what* was found but *what was read when* and *what was uncertain at that point*.

**"Files inspected" as a separate required field.** A findings summary buries the epistemics: "we found X" vs "we found X by reading file Y at line Z". The separate "Files inspected" table makes the evidence chain explicit. In this session it also revealed a gap: no controller files were read during the CLAUDE.md authoring step (entry 2), which correctly scoped the confidence of the command documentation.

**"Follow-up questions or uncertainties" as a first-class field.** Most documentation prompts implicitly reward completeness and penalize admissions of uncertainty. Adding this as a required field inverts the incentive: the model is rewarded for surfacing what it does *not* know. The result was five specific, actionable uncertainties — each with a concrete resolution method — rather than the implicit false-completeness of a log that records only findings.

---

## Summary: principles extracted

| Principle | Vague pattern | Structured pattern |
|---|---|---|
| **Scope completeness** | "tell me what you find" — satisfied by first coherent response | Numbered checklist — each item must be addressed |
| **Output contract** | Implied by genre (README, diagram, list) | Explicit per section ("cite exact files", "evidence from code") |
| **Negative constraints** | Absent — model fills gaps with plausible defaults | "Do not invent", "only code-verified relationships", "do not list without evidence" |
| **Uncertainty surfacing** | Not requested — model defaults to confident tone | Required field — "confidence level", "hallucination risk", "follow-up questions" |
| **Format as epistemics** | One undifferentiated block | Required fields force the model to locate evidence before asserting |
| **File path as destination** | Optional / inferred | Explicit — changes intended reader, register, and genre |
