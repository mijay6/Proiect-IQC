---
name: Context7 Documentation
description: Use before implementing, upgrading, configuring, or troubleshooting NumPy, FastAPI, Pydantic, React, Vite, Tailwind, Plotly, dnd-kit, Vitest, Docker, OpenCode, or other external tools.
---

# Context7 Documentation Mandate

Use Context7 MCP for current documentation before writing library-specific code or making claims about external APIs, versions, defaults, or supported features. Training knowledge is not a substitute for current documentation.

## Connection

Project configuration is in `opencode.json` under `mcp.servers.context7`. From the repository root, verify with:

```powershell
opencode mcp list
```

If OpenCode reports `needs authentication`, open OpenCode, run `/mcps`, select **context7**, and complete authentication interactively. Never put an API key in `opencode.json`, `.env.example`, documentation, commits, or a Context7 query.

## Two-step lookup

1. Call **Resolve Context7 Library ID** with the official library name and a focused description of the required topic. Skip this only when a known `/org/project` ID is supplied below or by the user.
2. Call **Query Documentation** with that ID and one specific concept. Include the language and the pinned package version when relevant. If the question spans routing, authentication, and caching, make focused queries rather than one broad query.
3. Implement against the returned documentation, not against memory. Record any relevant version constraint in the PR.

Preferred IDs (re-resolve if stale or if results are not relevant):

| Tool | Context7 ID |
| --- | --- |
| NumPy | `/numpy/numpy` |
| FastAPI | `/websites/fastapi_tiangolo` |
| Pydantic | `/pydantic/pydantic` |
| React | `/reactjs/react.dev` |
| Vite | `/vitejs/vite` |
| Tailwind CSS | `/tailwindlabs/tailwindcss.com` |
| Plotly.js | `/plotly/plotly.js` |
| React Plotly.js | `/plotly/react-plotly.js` |
| dnd-kit | `/clauderic/dnd-kit` |

For OpenCode configuration, first follow the OpenCode skill and its V2 documentation at <https://opencode.ai/docs/>. For Docker Compose, use the official Docker Compose specification.

## Boundaries and fallback

Context7 is not needed for language syntax, general quantum mechanics, reviewing project-only code, or edits that use only APIs already present in the repository. It **is** required for new library usage, migrations, dependency upgrades, and library error messages.

Do not send proprietary code, personal information, credentials, `.env` contents, or secrets in queries. If Context7 is unavailable, say what could not be verified, use official documentation if appropriate, and do not pretend that a lookup occurred.
