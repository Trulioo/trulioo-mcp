# AGENTS.md

Orientation for coding agents working in this repository. Read this before editing
anything.

## This repository is generated

`trulioo-mcp/` and the files beside it are **published output**, not sources.
Propose changes to the maintained package source through Trulioo support. Do not
hand-edit a release: changes to sealed files require a new issuer signature.
This GitHub distribution is separate from the hosted marketplace catalog and
MCP service. A GitHub release does not establish either hosted version or behavior.

So: **do not open a pull request that changes `trulioo-mcp/`,
`attest-plugin.mjs`, `check-chatgpt-app-binding.mjs`, `README.md`,
`CONTRIBUTING.md`, `SECURITY.md`, `server.json`, the issue and pull-request
templates, the marketplace catalogs, or this file.** If you were asked to fix
something in them, the correct output is an issue describing the defect, or a
message to <support@trulioo.com>. Say that plainly rather than making the edit anyway.

`CHANGELOG.md` and `.github/workflows/` are the exceptions: they are owned here and
a pull request against them is welcome.

## What each thing is

| Path | What it is |
|---|---|
| `trulioo-mcp/plugin.json` | The canonical [Agent Plugins](https://agent-plugins.org) 1.0.0 manifest. Every other manifest is a projection of it. |
| `trulioo-mcp/mcp.json` | The MCP server definition: streamable-http to `https://mcp.trulioo.com/mcp`, OAuth 2.1. |
| `trulioo-mcp/.claude-plugin/`, `.codex-plugin/`, `.mcp.json`, `.app.json`, `.app.json.example` | Generated per-client projections. The committed `.app.json` is intentionally empty; a workspace-local copy may bind a ChatGPT app ID. Never commit that realized ID. |
| `trulioo-mcp/skills/*/SKILL.md` | Injected into the client as context. These are the domain knowledge. |
| `trulioo-mcp/commands/*.md` | Client-side workflow entry points; not MCP tools. |
| `trulioo-mcp/agents/*.md` | Optional subagent definitions for clients that load them. |
| `trulioo-mcp/com.trulioo.kya/attestation.json` | The signature and its sealed file roster. |
| `attest-plugin.mjs` | The portable verifier. Node stdlib only, no dependencies. |
| `check-chatgpt-app-binding.mjs` | Validates a workspace-local ChatGPT connection binding. |
| `server.json` | MCP Registry manifest for the hosted server. |

## Verify before you trust

```sh
node attest-plugin.mjs --verify --resolve
```

Needs Node 18+. It fails closed unless the bytes on disk match what was signed
**and** the signing key resolves in Trulioo's published JWKS. `--resolve` is the
half that checks provenance; without it the run stops and says so, because an
attestation checked against a key carried in its own file proves nothing about who
published it.

Source-owned CI validates the packaged instructions and distribution before
publication. Test suites and evaluation fixtures are kept out of the installable
plugin. Use the verifier above to check the released bytes and issuer.

## If you are using this plugin rather than reading it

1. **Use the actual session catalog.** Inspect the tools and schemas the client
   exposes. On a no-write first run, call `trulioo_health` once if available and
   report only observed authentication status and mode. Neither the endpoint nor
   the tool list establishes auth, mode, or entitlement. Report unavailable tools
   rather than guessing.
2. **Keep documentation separate.** Use `ask_docs` if advertised for a generic
   question such as “How does KYB verify a business?” Send no customer data. Use
   only returned citations; clarify or report no answer when appropriate. Do
   not attach an inferred auth status or session mode to documentation or run a
   verification to check the connection.
3. **Get authorization before submitting.** For a separate synthetic exercise,
   confirm sandbox mode and use only approved synthetic inputs. Explain the
   subject and checks, then obtain explicit user authorization and any required
   datasource consent. Neither a search nor a package installation grants either.
4. **No single signal is a decision.** Report the evidence and its limitations.
   Route potential screening hits to human review; do not turn a signal into a
   final adverse outcome or present supplier-reported ownership as a registry filing.

See [the README](README.md) for each client's tools-only and package routes. The
first run does not depend on a bundled skill, command, agent, or rendered card.
