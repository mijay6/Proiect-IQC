# Quantum Simulator REST API Contract

**Version:** v1 (initial agreement)  
**Backend base URL:** `http://localhost:8000/api/v1`  
**Media type:** `application/json` for requests and responses  
**Frontend environment:** `VITE_API_BASE_URL=http://localhost:8000/api/v1`

This document is the shared contract between the engine/backend and frontend. Implement Pydantic request/response models from it. Changes to field names, meanings, defaults, or endpoint behavior require an explicit PR decision and synchronized updates to schemas, documentation, frontend consumers, and tests.

## 1. Conventions

### Qubits and bit strings

- Qubits are **Little-Endian**: `q0` is the least significant bit and rightmost in Dirac notation `|q(n-1)...q1 q0>`.
- For `n` qubits, a basis index is `i = sum(q_j * 2**j)`. The qubit value at position `j` is `(i >> j) & 1`.
- Measurement keys and `basis` labels contain exactly `n` bits in `q(n-1)...q0` order. For a two-qubit Bell state, only `"00"` and `"11"` occur.
- The statevector array is indexed by the integer basis index, not by display-wire position.

### Circuit operations

A `CircuitPayload` has:

| Field | Type | Required | Rules |
| --- | --- | --- | --- |
| `name` | string | No | Human-readable circuit name; default `"Untitled circuit"` |
| `num_qubits` | integer | Yes | `1..12` initially; backend may lower the limit for resource protection |
| `operations` | array of `Operation` | Yes | Ordered list; may be empty |

An `Operation` has:

| Field | Type | Required | Rules |
| --- | --- | --- | --- |
| `gate` | string enum | Yes | `I`, `X`, `Y`, `Z`, `H`, `S`, `T`, `CNOT`, `CZ`, `SWAP`, `CCX` |
| `targets` | integer array | Yes | Target qubits; arity below |
| `controls` | integer array | No | Default `[]`; controlled-gate arity below |
| `params` | number array | No | Default `[]`; reserved for future parameterized rotations, empty for v1 gates |
| `label` | string | No | Optional UI/algorithm annotation |

Gate arity:

| Gates | `targets` length | `controls` length |
| --- | ---: | ---: |
| `I`, `X`, `Y`, `Z`, `H`, `S`, `T` | 1 | 0 |
| `CNOT`, `CZ` | 1 | 1 |
| `SWAP` | 2 | 0 |
| `CCX` | 1 | 2 |

All target/control indices must be within `0..num_qubits-1`, unique within their respective roles, and mutually disjoint. Unknown gates, wrong arity, duplicate/overlapping qubits, non-integer qubit indices, and unsupported nonempty `params` are validation errors. An empty circuit is valid and returns the initial state.

### Complex amplitudes

JSON has no complex number type. Every amplitude is:

```json
{
  "real": 0.7071067811865476,
  "imag": 0.0,
  "magnitude": 0.7071067811865476,
  "phase_rad": 0.0
}
```

`magnitude = sqrt(real**2 + imag**2)` and `phase_rad = atan2(imag, real)` in radians. A zero amplitude has phase `0.0`. Probability is `magnitude**2`; probabilities sum to `1.0` within floating-point tolerance.

### Snapshots

A circuit with `M` operations returns exactly `M + 1` snapshots:

- index `0`: `label = "Initial"`, no operation applied;
- index `k` for `1 <= k <= M`: state after operation `k - 1`, with its operation summary;
- index `M`: `label = "Final"`.

Each snapshot contains the complete `statevector`, `probabilities`, `dirac`, and per-qubit `bloch` values. This favors a simple academic UI over bandwidth optimization. The frontend selects a snapshot by index and never advances the quantum state itself.

`dirac` is a display string omitting amplitudes whose magnitude is below `1e-9`. Example: `"(0.7071+0.0000i)|00> + (0.7071+0.0000i)|11>"`. It is not a machine-readable interchange format.

### Bloch objects

```json
{
  "qubit": 0,
  "x": 0.0,
  "y": 0.0,
  "z": 1.0,
  "length": 1.0,
  "purity": 1.0
}
```

Values derive from the single-qubit reduced density matrix after tracing out all other qubits. `length = sqrt(x*x + y*y + z*z)` and `purity = (1 + length**2)/2`. For each qubit in a two-qubit Bell state, `(x,y,z) = (0,0,0)`, `length = 0`, and `purity = 0.5`; this is expected, not a normalization error.

## 2. Endpoints

### `GET /health`

No parameters. Useful for local readiness and Docker health checks.

**200 response**

```json
{
  "status": "ok",
  "engine": "quantum_engine",
  "version": "0.1.0"
}
```

### `GET /gates`

Returns supported gate metadata. `matrix` contains row-major complex entries for display/teaching and is not required for frontend circuit execution.

**200 response (abridged to one entry; actual response contains all 11 gates)**

```json
{
  "gates": [
    {
      "id": "H",
      "name": "Hadamard",
      "category": "single-qubit",
      "num_qubits": 1,
      "num_targets": 1,
      "num_controls": 0,
      "description": "Creates an equal superposition from a computational basis state.",
      "matrix": [
        [{"real": 0.7071067811865476, "imag": 0.0}, {"real": 0.7071067811865476, "imag": 0.0}],
        [{"real": 0.7071067811865476, "imag": 0.0}, {"real": -0.7071067811865476, "imag": 0.0}]
      ]
    }
  ]
}
```

Every gate follows this schema. Multi-qubit gates such as `CNOT` use larger nested `matrix` arrays with the same `{real, imag}` entries. Gate IDs are stable and case-sensitive.

### `POST /simulate`

Runs the circuit without measurement collapse and returns the final state plus every snapshot.

**Request example: one-qubit superposition**

```json
{
  "name": "Single Qubit Superposition",
  "num_qubits": 1,
  "operations": [
    {"gate": "H", "targets": [0], "controls": [], "params": [], "label": "Create superposition"}
  ]
}
```

**200 response (complete)**

```json
{
  "num_qubits": 1,
  "final_state": {
    "statevector": [
      {"real": 0.7071067811865476, "imag": 0.0, "magnitude": 0.7071067811865476, "phase_rad": 0.0},
      {"real": 0.7071067811865476, "imag": 0.0, "magnitude": 0.7071067811865476, "phase_rad": 0.0}
    ],
    "probabilities": [0.5, 0.5],
    "dirac": "(0.7071+0.0000i)|0> + (0.7071+0.0000i)|1>",
    "bloch": [
      {"qubit": 0, "x": 1.0, "y": 0.0, "z": 0.0, "length": 1.0, "purity": 1.0}
    ]
  },
  "steps": [
    {
      "step": 0,
      "label": "Initial",
      "operation": null,
      "statevector": [
        {"real": 1.0, "imag": 0.0, "magnitude": 1.0, "phase_rad": 0.0},
        {"real": 0.0, "imag": 0.0, "magnitude": 0.0, "phase_rad": 0.0}
      ],
      "probabilities": [1.0, 0.0],
      "dirac": "(1.0000+0.0000i)|0>",
      "bloch": [
        {"qubit": 0, "x": 0.0, "y": 0.0, "z": 1.0, "length": 1.0, "purity": 1.0}
      ]
    },
    {
      "step": 1,
      "label": "Final",
      "operation": {"index": 0, "gate": "H", "targets": [0], "controls": [], "params": []},
      "statevector": [
        {"real": 0.7071067811865476, "imag": 0.0, "magnitude": 0.7071067811865476, "phase_rad": 0.0},
        {"real": 0.7071067811865476, "imag": 0.0, "magnitude": 0.7071067811865476, "phase_rad": 0.0}
      ],
      "probabilities": [0.5, 0.5],
      "dirac": "(0.7071+0.0000i)|0> + (0.7071+0.0000i)|1>",
      "bloch": [
        {"qubit": 0, "x": 1.0, "y": 0.0, "z": 0.0, "length": 1.0, "purity": 1.0}
      ]
    }
  ],
  "execution": {"operation_count": 1, "snapshot_count": 2}
}
```

For a Bell State, use `num_qubits: 2` and operations `H(targets:[0])` followed by `CNOT(targets:[1], controls:[0])`; the same response shape then contains four amplitudes and two Bloch objects per snapshot. `steps[0].operation` is `null`, and `final_state` duplicates the state payload of the last snapshot for convenient access.

### `POST /measure`

Executes the circuit and samples complete computational-basis outcomes. It does not return every step; use `/simulate` for playback.

Request fields: all `CircuitPayload` fields plus:

| Field | Type | Default | Rules |
| --- | --- | --- | --- |
| `shots` | integer | `1024` | `1..100000` |
| `seed` | integer or null | `null` | Optional deterministic PRNG seed for reproducible tests |

**Request**

```json
{
  "num_qubits": 2,
  "operations": [
    {"gate": "H", "targets": [0]},
    {"gate": "CNOT", "targets": [1], "controls": [0]}
  ],
  "shots": 1000,
  "seed": 42
}
```

**200 response (counts are illustrative, not a promised seeded sequence)**

```json
{
  "num_qubits": 2,
  "shots": 1000,
  "seed": 42,
  "counts": {"00": 507, "11": 493},
  "frequencies": {"00": 0.507, "11": 0.493},
  "collapsed_sample": {
    "outcome": "11",
    "probability_before_collapse": 0.5,
    "statevector": [
      {"real": 0.0, "imag": 0.0, "magnitude": 0.0, "phase_rad": 0.0},
      {"real": 0.0, "imag": 0.0, "magnitude": 0.0, "phase_rad": 0.0},
      {"real": 0.0, "imag": 0.0, "magnitude": 0.0, "phase_rad": 0.0},
      {"real": 1.0, "imag": 0.0, "magnitude": 1.0, "phase_rad": 0.0}
    ],
    "dirac": "(1.0000+0.0000i)|11>"
  }
}
```

`counts` sums exactly to `shots`; zero-count outcomes may be omitted. Each frequency is `count / shots`. `collapsed_sample` is one independently sampled outcome with its corresponding normalized collapsed state. Tests may assert count invariants and exact outputs for a fixed engine/seed, but the API does not guarantee cross-version random sequences.

### `GET /algorithms/{name}`

Returns a loadable circuit JSON object. This endpoint constructs a preset; it does not execute it. The frontend then calls `/simulate` or `/measure`.

| Name | Query parameters | Defaults and rules |
| --- | --- | --- |
| `bell` | `variant` | `phi_plus`; allowed `phi_plus`, `phi_minus`, `psi_plus`, `psi_minus`; always 2 qubits |
| `deutsch_jozsa` | `num_qubits`, `oracle_type` | `3`, `balanced`; `num_qubits >= 2`; allowed `constant_zero`, `constant_one`, `balanced` |
| `grover` | `num_qubits`, `marked_state`, `iterations` | `3`, `"101"`, optimal iteration count `floor((pi/4)*sqrt(2**n))`; marked string exactly `n` bits |

Unknown algorithm names produce `404`; invalid parameter values produce `422`. For three-qubit Grover, the default is two iterations and ideal marked-state probability `0.9453125` (`94.53125%`).

**Request**

```http
GET /api/v1/algorithms/grover?num_qubits=3&marked_state=101&iterations=2
```

**200 response (operation list abbreviated)**

```json
{
  "algorithm": "grover",
  "description": "Grover search amplifying the marked basis state |101>.",
  "parameters": {"num_qubits": 3, "marked_state": "101", "iterations": 2},
  "circuit": {
    "name": "Grover |101>",
    "num_qubits": 3,
    "operations": [
      {"gate": "H", "targets": [0], "controls": [], "params": [], "label": "Initialize uniform superposition"}
    ]
  },
  "expected": {"marked_state": "101", "marked_probability": 0.9453125}
}
```

The actual `operations` array contains every initialization, oracle, and diffusion operation in execution order and can be passed directly as the circuit portion of `/simulate` or `/measure`. Algorithm labels are informational and do not change gate semantics.

## 3. Errors and validation

Malformed JSON and Pydantic validation failures use FastAPI's standard **422 Unprocessable Entity** structure:

```json
{
  "detail": [
    {
      "type": "value_error",
      "loc": ["body", "operations", 1, "targets"],
      "msg": "Value error, CNOT requires exactly one target qubit",
      "input": [0, 1]
    }
  ]
}
```

Semantically invalid but well-formed engine requests also use `422` with a clear `detail` message. Unknown algorithms use `404`. Unexpected internal errors use `500` and must not expose stack traces to the browser.

The frontend displays a concise readable message, retains the user's circuit, and never treats a failed request as a successful empty simulation. Error response schemas should be consumed generically because validation `loc` and `input` details vary by failure.

## 4. JSON save/load versus REST transport

The Save/Load feature downloads and imports only the `CircuitPayload` (`name`, `num_qubits`, `operations`), not snapshots, simulation results, API base URLs, or environment variables. File extension: `.json`; MIME type: `application/json`.

The frontend must validate loaded JSON before placing it in the grid and then rely on backend validation as the authoritative check. Unknown fields are rejected consistently (backend Pydantic schemas use `extra="forbid"` and return `422`). An optional future `schema_version` field may be introduced only through an explicit contract update.

## 5. Resource and numerical limits

- Initial supported circuit size: `1..12` qubits. Every state/snapshot scales exponentially; the UI should avoid rendering enormous amplitude tables without pagination or filtering.
- `shots`: `1..100000`.
- Gate unitarity, normalization, probabilities, Bloch expectations, and algorithm probabilities use explicit `np.allclose` tolerances in tests, not exact decimal equality.
- Floating-point JSON values need not be rounded for transport. Formatting to four decimal places is a presentation concern only.
