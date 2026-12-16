---
name: Git Workflow
description: Use when creating branches, committing changes, pushing, or opening pull requests in the quantum simulator repository.
---

# Git Workflow

## Non-negotiable rules

- Never push directly to `main`; all changes arrive through a reviewed pull request.
- Keep each branch scoped to one PLAN.md task. Do not mix unrelated engine, backend, frontend, or documentation work.
- Make atomic commits: one logical change per commit, with its relevant tests.
- Read the diff before committing. Never commit `.env`, secrets, `node_modules`, virtual environments, generated build output, or unrelated user changes.
- Ask before committing or pushing unless the user has explicitly requested that operation.

## Branch protocol

```powershell
git checkout main
git pull origin main
git switch -c feat/engine-state-gates
```

Use these branch forms:

- `feat/<area>-<module>` — new functionality
- `fix/<area>-<issue>` — a specific correction
- `docs/<topic>` — documentation only
- `chore/<area>-<task>` — tooling or maintenance

The planned branch names in `PLAN.md` take precedence over invented names.

## Conventional Commit format

```text
<type>(<scope>): <imperative description>
```

The subject is lowercase except for proper nouns, imperative, and ideally no more than 72 characters. Do not end it with a period.

Valid types:

| Type | Purpose |
| --- | --- |
| `feat` | New user-facing or module functionality |
| `fix` | Correct a defect |
| `test` | Add or modify tests without production behavior changes |
| `docs` | Documentation only |
| `refactor` | Internal restructuring without external behavior changes |
| `chore` | Dependencies, configuration, CI, or maintenance |

Valid scopes: `engine`, `backend`, `frontend`, `algo`, `tests`, `repo`.

Examples:

```text
feat(engine): initialize little-endian statevectors
fix(backend): reject overlapping control and target qubits
test(algo): verify Grover two-iteration success probability
docs(repo): document Conda environment setup
refactor(frontend): extract playback controls from simulator page
chore(repo): pin reproducible Python dependencies
```

Use a body when the reason or mathematical convention is not obvious. A breaking API change requires `!` after the scope and a `BREAKING CHANGE:` footer explaining the migration.

## Verification before every commit

1. Review `git status --short` and `git diff`; stage only intended paths.
2. For Python behavior: activate the project environment and run `pytest` from the repository root.
3. For frontend behavior: run `npm test -- --run` in `frontend/` and `npm run build` before the PR.
4. Check gate unitarity, normalization, Little-Endian indexing, and JSON round trips for engine changes.
5. Check `docs/api_contract.md` for any endpoint contract change.
6. Follow `.agents/skills/context7-docs/SKILL.md` when using or changing a library API.
7. Ensure the source tree has no TypeScript, Qiskit, or forbidden `quantum_engine` imports of backend/web libraries.

## Commit and pull request

```powershell
git add <specific-files>
git commit -m "feat(engine): add statevector initialization"
git push -u origin feat/engine-state-gates
```

Open a PR against `main` using `.github/pull_request_template.md`. Link the exact PLAN.md task, list executed test commands and their results, and explicitly state whether the API breaks. Request review from the other teammate. Do not merge your own PR without that review and passing checks. Use **Squash and Merge**, then delete the remote and local branch after synchronizing `main`.
