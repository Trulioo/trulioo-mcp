# Trulioo MCP plugin

Give an AI agent business verification, ownership and research evidence from
Trulioo, with the source, coverage and limitations returned by each check.

This repository is the public, installable distribution of **Trulioo** - a portable
[Agent Plugins](https://agent-plugins.org) 1.0.0 bundle that connects Claude Code,
ChatGPT, OpenAI Codex, and Claude Desktop to Trulioo's hosted MCP server. It ships
the tool surface plus the skills, the guided command, and the orchestration agent
that tell a model how to read the results correctly.

The connected account determines available capabilities, coverage and required
inputs. `trulioo_health` reports the selected connection's mode and availability.
The agent keeps execution within your requested business workflow. The server
exposes a small fixed set of direct tools - business search and verification
(`kyb_search`, `kyb_verify`), transaction reads (`transaction_get` and the
UBO Discovery, Web Insights and Business Risk readers), documentation
(`ask_docs`) and account analytics - with no discovery indirection.

## Install

**Claude Code** - the full plugin (MCP server + skills + command + agent):

```
/plugin marketplace add Trulioo/trulioo-mcp
/plugin install trulioo-mcp@trulioo
```

**OpenAI Codex:**

```
codex plugin marketplace add Trulioo/trulioo-mcp --ref v0.7.11
```

Then open Codex's plugin browser, select **Trulioo** from the added marketplace,
and install and enable it. Adding the marketplace only registers the source.

**Claude chat (web/Desktop)** - where your organization offers Trulioo under
**Customize > Plugins**, install it and connect its server from **Connectors**.
Chat loads the skills and commands-as-skills; it ignores the packaged agent.
Alternatively, add `https://mcp.trulioo.com/mcp` as a custom connector and press
**Connect** for tools only. On Team and Enterprise plans an organization Owner
adds the connector first. In Cowork, the plugin also loads the packaged agent.
Choose one route per app to avoid duplicate tools and OAuth grants.

**ChatGPT** - add the hosted MCP server as a remote connector by URL:
`https://mcp.trulioo.com/mcp`.

Workspace administrators control installation policy, permitted actions and account
access independently. Import the marketplace for packaged skills and workflows;
a direct MCP connection supplies tools. ChatGPT imports with bundled MCP
configuration are Desktop-only. Complete OAuth and check health before use.

Every client connects to the same hosted endpoint. Complete Trulioo's OAuth 2.1
flow (authorization code + PKCE) and choose **Sandbox** to try synthetic results
without Trulioo API credentials. Live verification requires your own credentials
or an authorized staff sign-in. The agent explains
consequential actions and obtains required review and consent. Server scopes,
entitlements and trusted-review requirements enforce authority independently.

For a quick CLI sandbox with no sign-in:

```sh
claude mcp add --transport http trulioo-sandbox https://mcp.trulioo.com/mock/mcp
codex mcp add trulioo-sandbox --url https://mcp.trulioo.com/mock/mcp
```

For the canonical connection:

```sh
claude mcp add --transport http trulioo https://mcp.trulioo.com/mcp
# In Claude, run /mcp and authenticate Trulioo.
codex mcp add trulioo --url https://mcp.trulioo.com/mcp
codex mcp login trulioo
```

Choose Sandbox in the browser. A direct tester with only an Auth Header field
cannot complete OAuth; use `/mock/mcp` with the header empty, or supply a valid
MCP access token for `/mcp`.

## Client support

| Client | MCP tools | Packaged skills, command, agent | MCP Apps UI |
|---|---|---|---|
| Claude Code | Yes | Yes | Not claimed by this projection |
| Claude Desktop (Cowork) | Yes | Yes | Not claimed |
| Claude chat (web/Desktop, plugin route) | Yes, after connection | Skills and commands-as-skills; agent ignored | Verify session and actual rendering |
| Claude Desktop (chat, URL connector) | Yes | No | Verify session and client support |
| ChatGPT | Yes | Skills through the appropriate plugin route; Claude assets require host validation | Verify session and actual rendering |
| Claude API MCP connector | Tools only | No | No |

Desktop chat's direct connector loads tools only; its plugin route also loads
skills. Cowork installs the full plugin. The Claude API MCP connector is tools
only and does not consume MCP resources or render MCP Apps UI.

## First run

Ask the agent to read its own contract before anything else:

> Call `trulioo_health` and tell me what this session can do.

`trulioo_health` reports the session's **mode** - `sandbox`, `test`, or `live`. The
mode is bound to the credential you authenticated with, not to the URL, so read it
rather than assuming it: a `live` session verifies real businesses against real
data. Inspect result `test_mode` and provenance, where returned, so an agent can distinguish a
synthetic result from a real one inline.

Then try the bundled command:

```
/trulioo-mcp:kyb-due-diligence Acme Corporation US
```

## Verify who published this

The bundle carries a `com.trulioo.kya` attestation: an Ed25519 signature over a
content digest of the manifest, skills, command, and agent. Released bundles are
signed by the **Trulioo KYA issuer** - the same authority that signs agent
identities - so the signing key id resolves in the issuer's published JWKS.

```sh
git clone https://github.com/Trulioo/trulioo-mcp && cd trulioo-mcp
node attest-plugin.mjs --verify --resolve
```

Node 18+, no install step, standard library only. It fails closed unless both hold:
the bytes on disk match what was signed, and the signing key resolves in Trulioo's
JWKS.

`--resolve` is the half that checks provenance, over the network. Omit it on a
released bundle and the run stops and tells you to add it - deliberately, because an
attestation verified against a key carried inside its own file proves integrity and
says nothing about who published it.

See [`trulioo-mcp/com.trulioo.kya/README.md`](trulioo-mcp/com.trulioo.kya/README.md)
for the wire format (RFC 8785 JCS canonicalization, RFC 7515 §7.2 JWS, RFC 7638
key ids).

## What the skills are for

A tool schema says what arguments to send. It does not say that business search
returns `RecordStatus: "nomatch"` while real candidates sit in the response, or
that an ownership graph is a supplier's assertion rather than a register
filing. Those are the mistakes that
produce a confidently wrong answer, and the skills exist to head them off.

| Skill | Covers |
|---|---|
| `trulioo-onboarding` | Read the session's contract first: health, capabilities, packages, country context |
| `trulioo-kyb` | Business search, verification, source-attributed ownership, Web Insights, Business Risk and reports |

Plus one slash command, `/trulioo-mcp:kyb-due-diligence`, and the
`identity-orchestrator` agent, which picks the tools the session advertises and
never turns a single signal into a decision.

Support: <support@trulioo.com>.

## License

[Apache License 2.0](LICENSE). Access to Trulioo services is governed separately by
the applicable Trulioo agreement and authentication.
