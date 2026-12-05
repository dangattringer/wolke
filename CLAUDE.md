## How we work

Scope source of truth: `docs/v0.md`. Writing or reviewing code: follow `CODING_STANDARDS.md`.

### Tickets

- Work one ticket from `.scratch/v0-aws-discovery/issues/` at a time, as a vertical slice through every layer (migration, API, UI, test).
- `.scratch/` is gitignored, so worktrees don't contain it: read and update tickets in the main checkout's `.scratch/`.
- Claim a ticket by setting `Status: claimed` before starting, so parallel agents pick different tickets.
- Tick acceptance criteria as they pass; set `Status: resolved` when all are ticked.
- An idea outside the ticket becomes a new ticket with `Status: needs-triage`. The current ticket stays as scoped.

### Branches and worktrees

- Each ticket gets its own git worktree on branch `ticket/<NN>-<slug>`, so parallel agents never share a working tree.
- Finish by rebasing onto `main`, rerunning the checks, then fast-forward merging into `main` and removing the worktree.
- Agents commit and merge locally; only the human pushes.

### Commits

- One-line Conventional Commits subject, nothing else: `feat(scan): copy steampipe tables into snapshot`. Types: feat, fix, refactor, test, docs, chore, build.
- Commits carry no author or co-author trailers and no "generated with" lines.
- Small commits: one logical change each, and every commit builds and passes tests on its own.
- Commit each time an acceptance criterion turns green.

### Decisions: one-way and two-way doors

- **Two-way door** (cheap to reverse: naming, internal structure, UI layout, a library swap behind one module): decide, implement, and mention it in the reply.
- **One-way door** (expensive to reverse): stop and ask before acting. In this repo:
  - a migration that changes or drops existing data
  - an API contract the web app already uses
  - a new dependency, especially its licence (Steampipe runs unmodified, as a separate process, because its core is AGPL)
  - anything touching auth, sessions or credentials
  - any AWS permission beyond read-only
- Record each one-way decision, once made, as an ADR in `docs/adr/`.

### Guardrails

- AWS access is read-only, always.
- Fixtures recorded from a real account get scrubbed before commit: replace account IDs, ARNs, IPs and secrets (Lambda environment variables, EC2 user data, tags) with fake values.

## Agent skills

### Issue tracker

Issues and specs live as local markdown files under `.scratch/<feature>/`. See `docs/agents/issue-tracker.md`.

### Triage labels

Default five-role vocabulary (needs-triage, needs-info, ready-for-agent, ready-for-human, wontfix), recorded as a `Status:` line. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: root `GLOSSARY.md` + `docs/adr/`. See `docs/agents/domain.md`.
