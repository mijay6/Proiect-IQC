# Engineering Rules for Developers ad nAI Agents

These rules apply to the whole repository. Read `README.md`, `PLAN.md`, and `docs/api_contract.md` before implementing a task. The repository root is the working directory for Python commands.

## 1. Architectural boundaries

`quantum_engine/` is a standalone Python 3.11+ numerical library. It may use the Python standard library and NumPy. It **must not** import from `backend`, FastAPI, Pydantic, Uvicorn, HTTPX, Flask, Django, Qiskit, or any web framework. Do not add HTTP concerns, environment-variable parsing, or browser serialization dependencies to the engine.

Dependency direction is one-way:

```text
React JavaScript UI -> HTTP/JSON -> FastAPI backend -> quantum_engine -> NumPy
```

The frontend never reimplements quantum state evolution. The backend validates transport contracts and delegates simulation to the engine. Algorithms construct ordinary engine circuits and do not call backend routes. No Qiskit dependency is permitted for simulation.

## 2. Mathematical invariants

- Use **Little-Endian qubit indexing** everywhere. `q0` is the least significant bit and is rightmost in `|q_{n-1} ... q_1 q_0>`. Basis index `i` has qubit `j` equal to `(i >> j) & 1`; `i = sum(q_j * 2**j)`. The UI may display wires top-to-bottom as `q0 ... q(n-1)`, but must label them explicitly.
- Statevectors and gate matrices use `np.complex128`. A statevector for `n` qubits has shape `(2**n,)`, starts at `|0...0>`, and satisfies `sum(abs(psi)**2) = 1` within numerical tolerance.
- Every named gate matrix `U` must satisfy `U @ U.conj().T == I` within a documented tolerance. Test the identity, not just matrix dimensions.
- Validate target/control bounds, uniqueness, disjointness, and arity before applying an operation. Preserve the order of circuit operations.
- Prefer tensor-axis contraction for applying gates to an `n`-qubit state tensor; do not build a full `2**n x 2**n` operator on the normal simulation path. A full-matrix expansion may be offered solely as an explicitly documented pedagogical/test helper.
- Execution returns an initial snapshot plus one snapshot per operation. Snapshots are values, not mutable aliases to the final state.
- Bloch vectors come from the **single-qubit reduced density matrix**, obtained by tracing out all other qubits. For `rho = [[a, b], [c, d]]`, use `x = 2*Re(b)`, `y = 2*Im(c)`, and `z = a - d`. Do not calculate a Bloch vector from two amplitudes of an entangled global state. Include `purity = Tr(rho @ rho)`; an entangled pure global state can yield an interior Bloch vector with length below one.
- Measurement samples from normalized basis probabilities. Multi-shot histogram keys are `n`-bit strings in `q(n-1)...q0` order. An optional seed makes tests reproducible. Collapse renormalizes the post-measurement state and must not mutate the input circuit/state unexpectedly.
- Numerical comparisons use explicit tolerances such as `np.allclose`; never require exact floating-point equality for normalization, unitarity, or probabilities.

## 3. Code conventions

Python follows PEP 8, with type hints and docstrings for public modules, classes, and functions. Docstrings explain mathematical conventions and return shapes where useful. Keep functions focused and avoid mutable default arguments. Use `snake_case` for Python names.

Frontend code is React functional components in **JavaScript only**: `.jsx` for JSX and `.js` for other modules. Use JSDoc for component props and non-obvious data shapes. TypeScript, `.ts`, `.tsx`, and type-only build tooling are forbidden. Use Tailwind CSS for styling; keep reusable formatting and API logic in `src/utils/` and `src/services/`.

Do not overwrite unfamiliar user changes. Keep implementation consistent with the agreed API contract; any contract change updates schemas, `docs/api_contract.md`, consumers, and tests in the same PR.

## 4. MCP integration: Context7 documentation

The project-level OpenCode V2 configuration is `opencode.json`, with the remote server under `mcp.servers.context7`. It is not a runtime dependency of the simulator.

Before implementing or upgrading an external library API, follow `.agents/skills/context7-docs/SKILL.md`: resolve the library ID, then query focused documentation. Verify OpenCode-specific fields against the OpenCode V2 docs. Never commit Context7 credentials or send secrets in documentation queries. If verification is unavailable, disclose that limitation.

## 5. Testing mandate

Every module PR requires relevant, passing tests. Run `pytest` from the repository root for engine/backend work. Frontend tests use Vitest with `npm test -- --run` in `frontend/`; run `npm run build` before merging frontend work.

Required mathematical coverage includes:

- gate unitarity and known state transitions;
- Little-Endian CNOT, SWAP, and CCX behavior;
- state normalization and independent step snapshots;
- measurement counts, deterministic seeded sampling, and valid collapse;
- Bloch coordinates for basis states, superpositions, and entangled states;
- circuit JSON round trips and malformed-input rejection;
- Bell State, Deutsch-Jozsa classification, and Grover's `|101>` two-iteration probability of approximately `0.9453125` (`94.53125%`);
- API success and validation-error responses.

A test that has not been executed must not be described as passing. Configuration-only or empty-scaffold changes should be identified honestly rather than claiming simulation coverage.

## 6. Git and commit enforcement

Read `.agents/skills/git-workflow/SKILL.md` before committing. Use the exact scoped branches in `PLAN.md`, atomic Conventional Commits, and `.github/pull_request_template.md`.

**Direct pushes to `main` are forbidden.** Every change requires the other teammate's review, passing automated checks, **Squash and Merge**, and deletion of the merged branch. Do not commit or push unless the user explicitly asks for that operation.
