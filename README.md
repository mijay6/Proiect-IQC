# Quantum Circuit Simulator

An academic from-scratch quantum circuit simulator. A standalone NumPy statevector engine powers a FastAPI REST API and an interactive React workbench. The project supports universal gates, step-by-step execution, Bloch-sphere visualization, measurement shots, JSON save/load, Bell States, and algorithms likeDeutsch-Jozsa and Grover's Search.

**Simulation uses NumPy only—Qiskit is not a simulation dependency.** The frontend is JavaScript (`.js`/`.jsx`), not TypeScript.


## Architecture

```text
+--------------------------------------------------------------+
| Browser: React 18 + JavaScript + Vite + Tailwind CSS        |
| dnd-kit circuit grid | step playback | JSON save/load       |
| Plotly probabilities + shots + 3D Bloch spheres             |
+-------------------------- HTTP/JSON --------------------------+
                             |
                             v
+--------------------------------------------------------------+
| FastAPI backend: validation, CORS, REST routes               |
| GET health/gates/algorithms | POST simulate/measure          |
+--------------------------------------------------------------+
                             |
                             v
+--------------------------------------------------------------+
| Standalone quantum_engine (Python 3.11+ / NumPy complex128)  |
| Little-Endian statevectors | universal gates | snapshots     |
| measurement/collapse | partial trace | circuit JSON          |
| Bell State | Deutsch-Jozsa | Grover's Search                 |
+--------------------------------------------------------------+
```

Circuit evolution stays in Python; the frontend renders returned values and never duplicates the numerical simulation.

### Mathematical conventions

- `q0` is the least significant bit, rightmost in `|q(n-1)...q1 q0>`; basis index `i = sum(q_j * 2**j)`.
- Statevectors and matrices are `np.complex128`, with explicit numerical tolerances.
- `M` operations produce `M + 1` snapshots: `Initial`, one after each operation, ending at `Final`.
- Bloch coordinates are calculated from a reduced single-qubit density matrix after tracing out the other qubits. Entangled qubits can have Bloch vectors inside the sphere, not on its surface.
- The normal simulation path uses tensor contractions rather than allocating full `2**n x 2**n` matrices.

## Tech stack

| Area | Tools |
| --- | --- |
| Quantum engine | Python 3.11+, NumPy 2.1.3, `complex128` |
| Backend | FastAPI, Pydantic v2, Uvicorn, environment-driven CORS |
| Frontend | React 18.3.1, Vite 7, JavaScript, Tailwind CSS 3 |
| Interaction/visualization | `@dnd-kit/core`, Plotly.js via `plotly.js-dist-min` + `react-plotly.js` |
| Testing | pytest, HTTPX/FastAPI test client, Vitest, Testing Library |
| Environments | `venv` + pinned requirements, Node 20.19.5 LTS via `.nvmrc` |
| Optional orchestration | Docker Compose v2 development containers |
| AI documentation | Context7 remote MCP via project `opencode.json` |

Dependency versions are pinned in `requirements.txt` and `frontend/package.json`. A generated `frontend/package-lock.json` and use `npm ci` for clean setups and CI.

## Repository layout

```text
.
├── .agents/skills/                 # agent instructions
├── .github/                        # pull request template
├── quantum_engine/                 
│   └── algorithms/                
├── backend/                        
├── frontend/                      
│   └── src/{components,pages,services,utils}/
├── tests/                          
├── docs/api_contract.md            # Versioned JSON API agreement and examples
├── .env.example                    
├── requirements.txt                # Canonical pinned Python environment
├── opencode.json                   # Project-local opencode config
├── docker-compose.yml              
├── AGENTS.md                       
└── PLAN.md                         
```

## Prerequisites

- Python 3.11 or newer.
- Node.js **20.19.5** and npm. With `nvm`, run `nvm install` and `nvm use` from the repository root; `.nvmrc` selects the version. On Windows, `nvm-windows` is a separate tool with equivalent commands.
- Git and a GitHub repository
- Optional: Docker with Compose v2.

## Local environment setup

Run backend/Python commands from the repository root with your `venv` active.

### Backend / Python (`venv`)

Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
Copy-Item .env.example .env
Copy-Item frontend\.env.example frontend\.env.local
```

macOS/Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
cp .env.example .env
cp frontend/.env.example frontend/.env.local
```

If PowerShell blocks activation, use the Python interpreter at `.venv\Scripts\python.exe` directly or adjust the user execution policy according to your institution's security guidance.

### Frontend

From the repository root:

```powershell
Set-Location frontend
nvm use
npm ci
Set-Location ..
```

`npm ci` installs the exact dependency graph from the included `package-lock.json` into `node_modules`. Use `npm install` only when intentionally changing dependencies, then review and commit the updated lockfile.

### Environment variables

Root `.env.example`:

```dotenv
BACKEND_HOST=0.0.0.0
BACKEND_PORT=8000
FRONTEND_PORT=5173
CORS_ORIGINS=http://localhost:5173,http://127.0.0.1:5173
```

`frontend/.env.example`:

```dotenv
VITE_API_BASE_URL=http://localhost:8000/api/v1
```

The backend implementation must load the root `.env` (the pinned `python-dotenv` is provided) and parse `CORS_ORIGINS` as a comma-separated allowlist. Vite reads `frontend/.env.local`; only `VITE_` variables are exposed to browser code. Restart Vite after changing its environment. If ports change, update both CORS and the frontend API URL. Never commit `.env` or `.env.local`.

## Run the applications

These commands are the agreed startup interface. They will work after the corresponding application files are implemented; the current scaffold intentionally has no server or React entrypoint.

Terminal 1—backend, from the repository root with the Python environment active:

```powershell
uvicorn backend.main:app --reload --host 0.0.0.0 --port 8000
```

Terminal 2—frontend:

```powershell
Set-Location frontend
npm run dev
```

Open <http://localhost:5173>. FastAPI interactive documentation will be at <http://localhost:8000/docs> and the health check at <http://localhost:8000/api/v1/health>.

## Tests and verification

Once tests and application modules exist:

```powershell
# Repository root, active venv environment
pytest

# Frontend
Set-Location frontend
npm test -- --run
npm run build
```

`pytest.ini` places the repository root on `pythonpath`, so imports such as `quantum_engine` and `backend` resolve consistently across shells.

## Optional Docker Compose development

Install Docker with Compose v2, copy the environment templates, implement the application modules, then run from the root:

```powershell
docker compose up --build
```

The backend binds host port `8000` and the frontend `5173` by default. Compose mounts the source tree, keeps frontend `node_modules` in a named volume, and starts the frontend after the backend health check passes. The frontend's `VITE_API_BASE_URL` defaults to `http://localhost:8000/api/v1`, which is the URL used by your browser. Stop with `Ctrl+C`; remove containers with `docker compose down`. This file targets development, not production deployment.

## AI-assisted development and Context7 MCP

The repository includes a project-local OpenCode V2 configuration in `opencode.json` using the documented `mcp.servers` structure. It connects to Context7 at `https://mcp.context7.com/mcp`; it does not add Context7 to the simulator runtime.

From the repository root:

```powershell
opencode mcp list
```

If Context7 shows `needs authentication`, open OpenCode, run `/mcps`, select **context7**, and sign in interactively. OAuth is the default; do not invent or commit an API key. If your installation explicitly requires a key, configure it outside source control and follow the current OpenCode documentation for an environment-backed header.

AI agents should follow [.agents/skills/context7-docs/SKILL.md](.agents/skills/context7-docs/SKILL.md): resolve the library ID, query focused current documentation, then implement against it. This applies to NumPy, FastAPI/Pydantic, React/Vite/Tailwind, Plotly, dnd-kit, Vitest, dependency upgrades, and tool-specific debugging. Context7 is unnecessary for pure project logic or general quantum mechanics. Never send secrets, `.env` contents, personal data, or proprietary code in queries.

## Team roles and collaboration

- **Person 1:** NumPy quantum engine, FastAPI backend, Bell State, Deutsch-Jozsa, backend/API tests.
- **Person 2:** React JavaScript frontend, dnd-kit builder, Plotly visualizations, Grover's Search, frontend tests.
- **Joint:** architecture and API contract, integration, Docker verification, final demonstration.

Work in the module order and exact branches in [PLAN.md](PLAN.md). Every change uses a scoped branch, atomic Conventional Commits, the PR template, the other teammate's review, passing checks, and Squash and Merge. Direct pushes to `main` are forbidden. See [.agents/skills/git-workflow/SKILL.md](.agents/skills/git-workflow/SKILL.md) for commit rules.
