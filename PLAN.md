# Implementation Plan

## Goals and ownership

 Person 1 owns the numerical core, REST backend, Bell State, and Deutsch-Jozsa. Person 2 owns the React JavaScript workbench, drag-and-drop interaction, Plotly visualizations, and Grover's Search. Architecture/API decisions, integration, and the final demonstration are joint responsibilities.

All work follows `AGENTS.md`, `docs/api_contract.md`, and `.agents/skills/git-workflow/SKILL.md`.

## Week-by-week roadmap

### S1 — Contracts, mathematical core, and visual shell

**Person 1 — `feat/engine-state-gates`**

- Define Little-Endian basis-index helpers and normalized `np.complex128` statevector initialization.
- Implement `I, X, Y, Z, H, S, T, CNOT, CZ, SWAP, CCX` matrices and gate metadata.
- Implement tensor-axis gate application with target/control validation; optionally expose a clearly separated full-matrix teaching helper.
- Add `tests/test_gates.py`: unitarity, dimensions, Pauli/Hadamard behavior, CNOT/SWAP/CCX orientation, invalid qubit handling.

**Person 2 — `feat/frontend-builder`**

- Create the Vite/React/Tailwind JavaScript entrypoint and responsive simulator shell.
- Fetch gate metadata through `services/api.js`; render a gate palette and labeled `q0...q(n-1)` wire grid.
- Use `@dnd-kit/core` draggable palette items and droppable `(qubit, step)` cells; maintain a JSON-compatible circuit state.
- Add operation removal, qubit-count controls, empty/loading/error states, and initial Vitest component tests.

**Joint milestone:** freeze the versioned circuit schema, snapshot semantics, endpoint payloads, and error behavior in `docs/api_contract.md`. Person 1 may expose temporary engine-backed fixtures only through the agreed contract; Person 2 must not reimplement state evolution.

### S2 — Circuit evolution, Bloch/measurement, playback, and persistence

**Person 1 — `feat/engine-circuit-bloch`**

- Implement ordered circuit operations, JSON serialization/deserialization, execution, and independent `Initial -> Step k -> Final` snapshots.
- Implement basis probabilities, Dirac/amplitude representations, single/multi-shot measurement, collapse, and optional seeded sampling.
- Implement reduced density matrices by partial trace, Bloch `(x, y, z)`, vector length, and purity without allocating the full density matrix.
- Add `tests/test_circuit.py` and measurement/Bloch tests, including entangled states and JSON round trips.

**Person 2 — `feat/frontend-playback-io`**

- Add playback controls (`Initial`, previous/next, step slider, `Final`) driven by returned snapshots.
- Render Dirac notation, complex amplitudes, and probability tables with shared formatting utilities.
- Implement client-side `.json` circuit save/load with schema validation, file/error feedback, and no backend filesystem dependency.
- Add tests for playback boundaries, circuit validation, and JSON round trips.

**Joint milestone:** run one small circuit through engine-generated example JSON and confirm the frontend's snapshot indexing and basis-string order match the backend contract.

### S3 — REST integration and algorithms

**Person 1 — `feat/backend-api`, then `feat/algo-deutsch-jozsa`**

- Implement Pydantic v2 schemas, environment loading, CORS, API router, validation-to-HTTP error mapping, and the five `/api/v1` endpoints.
- Implement Bell State presets and Deutsch-Jozsa with constant and balanced oracles.
- Add `tests/test_api.py` and algorithm tests: health/gates, simulate/measure success and errors, deterministic seeded measurements, preset retrieval, Bell probabilities/Bloch purity, and deterministic Deutsch-Jozsa classification.

**Person 2 — `feat/frontend-visuals`, then `feat/algo-grover`**

- Build Plotly probability and measurement-shot bar charts and 3D Bloch spheres; show vector length/purity to explain mixed reduced states.
- Add shot controls, algorithm-preset selection, responsive visualization states, and Vitest coverage for data transforms and UI behavior.
- Implement Grover oracle/diffusion circuits, optimal iteration defaults, and `tests/test_algorithms.py` coverage for three-qubit marked `|101>` at two iterations (`0.9453125`, approximately `94.53125%`).

**Joint milestone:** integrate all endpoints with the real UI, verify preset-to-grid loading, simulate playback, shot histograms, and Bloch updates. Resolve contract discrepancies in a dedicated, reviewed change rather than silently adapting one side.

### S4 — Hardening and final demonstration

**Person 1 — `fix/engine-validation`**

- Harden malformed circuits, arity/bounds/overlap errors, normalization, sampling edge cases, and excessive-qubit/shot limits.
- Benchmark normal tensor-contraction execution on agreed circuit sizes and document practical memory limits.
- Complete numerical explanations, endpoint examples, and backend test coverage.

**Person 2 — `feat/frontend-presets-polish`**

- Polish the algorithm-preset loader, drag/drop accessibility and operation editing, responsive layout, loading/error/empty states, and large-state display behavior.
- Complete frontend unit/integration tests and production-build verification.
- Prepare the visual walkthrough: Bell entanglement, step playback, Bloch vectors, shots, and Grover amplification.

**Joint — `chore/integration-docker`**

- Run all pytest/Vitest suites and frontend builds in clean environments; verify both setup paths where practical and Docker Compose if Docker is available.
- Review documentation against actual behavior, rehearse the final academic demonstration, and record known limitations without hiding them.
- Final demo: construct/simulate a circuit, inspect every snapshot and Bloch sphere, save/reload JSON, run seeded and random shots, then demonstrate Bell, Deutsch-Jozsa, and Grover.

## Module-by-module implementation checklist

Complete checkboxes only after reviewed merge, not merely after local coding. Branch names are exact; create each from freshly synchronized `main`.

| Order | Owner | Branch | Deliverables and dependencies | Done |
| --- | --- | --- | --- | --- |
| 0 | Joint | `docs/architecture-contract` | Repository bootstrap, architecture, API contract, environment pins, workflows. No runtime code required. | [ ] |
| 1 | P1 | `feat/engine-state-gates` | `gates.py`, `state.py`, `quantum_engine/__init__.py`, `tests/test_gates.py`; depends on task 0. | [ ] |
| 2 | P2 | `feat/frontend-builder` | Vite/Tailwind entrypoint, `api.js`, gate palette, dnd-kit wire grid, circuit state; depends on task 0 and gate contract, can run parallel to task 1. | [ ] |
| 3 | P1 | `feat/engine-circuit-bloch` | `circuit.py`, `measurement.py`, `bloch.py`, tests; depends on task 1. | [ ] |
| 4 | P2 | `feat/frontend-playback-io` | Playback, Dirac/amplitude views, JSON save/load, tests; depends on tasks 2 and the frozen snapshot schema, with integration after task 3. | [ ] |
| 5 | P1 | `feat/backend-api` | `schemas.py`, `main.py`, `routes.py`, backend package init, `tests/test_api.py`; depends on tasks 0 and 3. | [ ] |
| 6 | P1 | `feat/algo-deutsch-jozsa` | `algorithms/bell.py`, `algorithms/deutsch_jozsa.py`, algorithm exports/tests; depends on task 3 and uses backend preset route after task 5. | [ ] |
| 7 | P2 | `feat/frontend-visuals` | Probability/shot charts, 3D Bloch spheres, shot controls, visualization tests; depends on tasks 2, 4, and the API contract. | [ ] |
| 8 | P2 | `feat/algo-grover` | `algorithms/grover.py`, Grover unit tests and preset integration; depends on task 3 and algorithm conventions from task 6. | [ ] |
| 9 | P1 | `fix/engine-validation` | Edge-case corrections and performance validation; branch scopes a specific discovered issue, with additional `fix/<area>-<issue>` branches as needed. Depends on merged core/API. | [ ] |
| 10 | P2 | `feat/frontend-presets-polish` | Preset loader polish, responsive/accessibility improvements, complete UI tests; depends on tasks 5–8. | [ ] |
| 11 | Joint | `chore/integration-docker` | Compose verification, clean installs, all tests/builds, final documentation/demo; depends on tasks 1–10. | [ ] |

### Dependency rules and implementation order

1. Agree on contracts before writing competing circuit representations.
2. Gate/state correctness precedes circuits; circuit/measurement/Bloch correctness precedes API simulation and algorithms.
3. Frontend work proceeds in parallel using fixtures that match `docs/api_contract.md`; replace fixtures with real HTTP calls during integration.
4. Backend schemas mirror the contract rather than leaking NumPy arrays or complex objects directly into JSON.
5. Algorithms return normal circuits, use engine gates only, and expose configurable parameters through the preset endpoint.
6. Merge small PRs frequently. Do not accumulate S1–S4 in one long-lived branch.

## Team Git and GitHub collaboration workflow

### 1. Synchronize `main`

```powershell
git checkout main
git pull origin main
```

Confirm your working tree is clean or safely stash unrelated work. Never build a new branch on top of an unmerged teammate branch unless both teammates explicitly agree on the dependency.

### 2. Create a scoped branch

```powershell
git switch -c feat/engine-state-gates
```

Use the exact task branch above, or:

- `feat/<area>-<module>`
- `fix/<area>-<issue>`
- `docs/<topic>`
- `chore/<area>-<task>`

One branch covers one coherent task. Keep ownership boundaries clean and coordinate before editing shared contracts.

### 3. Implement and make atomic commits

- Follow `AGENTS.md`, the mathematical invariants, and JavaScript-only frontend conventions.
- Use Context7 MCP according to `.agents/skills/context7-docs/SKILL.md` before new library APIs or upgrades.
- Run relevant tests and review `git status --short` plus `git diff`.
- Stage only intended files and commit using `<type>(<scope>): <imperative description>`.

Valid types: `feat`, `fix`, `test`, `docs`, `refactor`, `chore`. Valid scopes: `engine`, `backend`, `frontend`, `algo`, `tests`, `repo`.

Example:

```powershell
git add quantum_engine/gates.py quantum_engine/state.py tests/test_gates.py
git commit -m "feat(engine): add little-endian statevector gates"
```

### 4. Push and open a pull request

```powershell
git push -u origin feat/engine-state-gates
```

Open a PR on GitHub targeting `main`. Complete `.github/pull_request_template.md`: summary, exact PLAN.md task, test commands/results, architectural checks, review focus, and an explicit breaking-API decision. Request the other teammate as reviewer.

### 5. Peer review and automated checks

The other teammate reviews mathematical correctness, API compatibility, test quality, scope, and documentation. Automated pytest/frontend checks must pass. Address comments in the same branch with focused commits, rerun checks, and request re-review when behavior changes. Do not self-merge without peer review.

### 6. Squash and Merge, then clean up

After approval and green checks, choose **Squash and Merge** on GitHub. Give the squash commit a valid Conventional Commit subject. Delete the merged remote branch when GitHub offers it, then synchronize locally:

```powershell
git checkout main
git pull origin main
git branch -d feat/engine-state-gates
git fetch --prune
```

Use `git branch -D` only for a branch you intentionally discard after confirming its work is merged or no longer needed. Configure GitHub branch protection to require a pull request, one approving review, and status checks before merging; enforce these rules for administrators as well where practical.

## Definition of done for every module

- The implementation respects decoupling, Little-Endian indexing, `complex128`, normalization/unitarity, and the frozen API.
- Public Python code has type hints/docstrings; React modules are functional JavaScript with JSDoc and Tailwind styling.
- Relevant unit and integration tests exist and have actually been run successfully.
- API/algorithm changes include success and error cases; frontend changes include loading/error states.
- Context7 was consulted for new external APIs, with versions kept compatible.
- PR documentation is complete, the teammate approved, automated checks passed, and the branch was squash-merged and deleted.
