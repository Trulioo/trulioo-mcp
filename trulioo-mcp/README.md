# Trulioo MCP plugin

TL;DR: This plugin gives supported clients Trulioo MCP tools and packaged
KYB guidance. Install one client route, complete OAuth
and discover the actual session capabilities before use. It contains no service
credentials; a plugin or valid signature does not grant account permissions or
prove a verification decision.

Business verification for AI agents. This package connects
Claude Code, ChatGPT, Codex, and Claude Desktop to Trulioo's hosted MCP server at
`https://mcp.trulioo.com/mcp`. Each user authenticates to Trulioo when they connect,
over OAuth 2.1 authorization code with PKCE.

## First successful connection

You need a supported client, permission to add its connector/plugin and an
authorized Trulioo account. Select one installation route below and complete
OAuth. A successful connection exposes the direct KYB workflow; it is not a
completed business verification.

For a source checkout, use Node 18 or newer from the directory containing
`plugin.json` to inspect the portable verifier without fetching keys or contacting
the MCP service:

```sh
node --check ../attest-plugin.mjs
```

It exits zero with no output on valid syntax. This package has no local backend
server or npm install step. The issuer-resolving verification below is a separate
network read, not performed by the syntax check. Connecting to hosted MCP and
performing consequential/billed actions need their own account authority.

## Install

### Claude Code

```
/plugin marketplace add Trulioo/trulioo-mcp
/plugin install trulioo-mcp@trulioo
```

### Claude Desktop

- **Chat, direct connector**: add `https://mcp.trulioo.com/mcp` as a custom
  connector, then press **Connect**; the Trulioo OAuth flow opens in a browser.
  On Team and Enterprise plans an organization Owner adds the connector first.
  This direct URL route supplies MCP tools, not the packaged plugin components.
- **Chat, plugin**: where the organization offers this plugin in **Customize >
  Plugins**, install it and connect its fixed remote server from the plugin's
  **Connectors** tab. Chat loads the packaged skills and treats commands as
  skills; it ignores the packaged agent. Installation alone does not connect
  the server or grant access to an account.
- **Cowork**: install this plugin from the marketplace, as in Claude Code; Cowork
  loads the skills, command and agent too.

Use one route per Desktop app. Installing the plugin and also adding a separate URL
connector gives two OAuth grants and duplicate tools.

### ChatGPT and Codex

Add `https://mcp.trulioo.com/mcp` as a remote MCP connector and connect it; the
client opens the Trulioo OAuth flow in a browser.

Workspace administrators control installation policy, permitted actions and account
access independently. Import the marketplace for packaged skills and workflows;
a direct MCP connection supplies tools. ChatGPT imports with bundled MCP
configuration are Desktop-only. Complete OAuth before use.

## Client support

| Client | MCP tools | Packaged skills, command, agent | MCP Apps UI |
|---|---|---|---|
| Claude Code | Yes | Yes | Not claimed by this projection |
| Claude Desktop (Cowork) | Yes | Yes | Not claimed |
| Claude chat (web/Desktop, plugin route) | Yes, after connecting the remote server | Skills and commands-as-skills; agent ignored | Verify session and actual rendering |
| Claude Desktop (chat, URL connector) | Yes | No | Verify session and client support |
| ChatGPT | Yes | Skills through the appropriate plugin route; Claude assets require host validation | Verify session and actual rendering |
| Claude API MCP connector | Tools only | No | No |

Desktop chat's direct URL route loads only MCP tools. A chat plugin install also
loads skills and commands-as-skills; Cowork and Claude Code load the packaged
agent too. See Claude's current [plugin platform support](https://claude.com/docs/plugins/platform-support)
for installation and organization controls. App rendering remains a separate
host capability and requires an actual rendered result; reading card HTML in
Claude Code's CLI does not prove rendering. The Claude API MCP connector is a
separate tools-only integration; it does not render MCP Apps UI.

## What you get

**MCP server `trulioo`** - a focused direct KYB workflow plus `ask_docs`, a
read-only evidence tool for product questions. For a KYB, KYC, KYA, or general
Trulioo knowledge question, call `ask_docs(question, product?)` before answering
and report only its returned citations. It uses a bounded compiled documentation
corpus, does not browse or use the web, never sends customer data, and cannot
change verification or account state. A clarification or not-found response is
not a reason to improvise an answer. `ask_docs` does not establish account or
package entitlement; use the connected session's actual response when a
transactional workflow needs authorization.

For business work, start with `kyb_verify` for a clear business and country. Use
`kyb_search` only to make a requested or necessary selection, then verify the
returned selection. Keep the returned transaction ID: `transaction_get` gives
its compact lifecycle state, and the three transaction-bound specialty readers
return persisted UBO Discovery, Web Insights, or Business Risk snapshots. Those
reads do not start, retry, poll, bill, or otherwise change work.

`package_id` is an optional exact Verify-package override. Without it, the server
resolves an eligible package; if a choice is required, ask the customer rather
than guessing. Package and country control UBO Discovery, Web Insights, and
Business Risk during the original verification. Do not send enrichment flags or
attempt to start enrichment separately.

The skills tell the agent to explain the intended subject and checks and obtain
the required review and consent before a consequential call. The server also
enforces its current authorization and trusted-review requirements. Inspect the
result and retain the service's actual authorization requirements. No single
verification or screening signal is a final adverse decision.

**Skills** - each one encodes the cited product-question path and direct-first
KYB workflow for its domain:

| Skill | Covers |
|---|---|
| `trulioo-onboarding` | Connect and prepare a direct KYB verification; answer cited product questions safely |
| `trulioo-kyb` | Cited product questions, business search, verification, transaction lifecycle, and persisted specialty snapshots |

**Slash command** - `/trulioo-mcp:kyb-due-diligence`, the guided business
due-diligence sequence end to end.

**Agent `identity-orchestrator`** - answers product questions from cited
documentation and chains the direct-first workflow without turning any single
signal into a decision.

The standard package installs onboarding and business verification skills.
Execution stays within your requested workflow.

## One portable bundle (Agent Plugins 1.0.0)

The package follows the [agent-plugins.org](https://agent-plugins.org) open
standard: one canonical `plugin.json` + `mcp.json` + `skills/`, with each client's
config under its own reverse-DNS `extensions` namespace
(`com.anthropic.claude-code`, `com.openai`,
`com.anthropic.claude-desktop`). The per-client manifests -
`.claude-plugin/plugin.json`, `.codex-plugin/plugin.json`, `.mcp.json` - are
generated projections of that one manifest, so a capability is edited once.

## Verify who published this

The bundle carries a `com.trulioo.kya` attestation: an Ed25519 signature over a
content digest of the manifest, skills, command, and agent. The released bundle is
signed by the Trulioo KYA issuer - the same authority that signs agent identities -
so its key id resolves in the issuer's published JWKS.

The distributed `attest-plugin.mjs` sits one level above this package directory.
From the directory containing `plugin.json`, run:

```sh
node ../attest-plugin.mjs --verify --resolve
```

It needs Node 18 or newer and no install step. Two things have to hold for it to
print `attestation VALID`, and it fails closed on either: the sealed bytes on disk match what
was signed, and the signing key resolves in Trulioo's published JWKS.

`--resolve` is what checks the second one, over the network. Leave it off and a
released plugin stops with a message telling you to add it - deliberately, because
an attestation verified against a key carried inside its own file proves integrity
and nothing at all about provenance.

See `com.trulioo.kya/README.md` for the wire format.
The signed file set is declared by the attestation/verifier; this human README
is not itself a signed claim. Syntax checking or a locally decoded integrity
view does not verify the issuer key, current hosted service, account authority
or quality of a returned business result.

## This directory is generated

In the published mirror, this directory is release output: changes belong in
the maintained MCP server sources, not a hand-edited distribution. This source
guide is maintained there; client-manifest projections and hosted copies remain
generated by their original owner. Changes to sealed manifest/skill/command/agent
bytes require the owner checks and a genuine newly issued attestation, never a
local rewrite of the signature or hosted copy to make verification pass.

If connection fails, verify client/workspace installation policy and OAuth first;
an absent family may be disabled or not entitled. Report the observed mode,
client and failing operation without token, credential or regulated subject
data. Reconnecting and observing health alone does not qualify the affected
populated workflow.

Contact [support@trulioo.com](mailto:support@trulioo.com).

## License

Apache License 2.0; see `LICENSE`. Access to Trulioo services is governed
separately by the applicable Trulioo agreement and authentication.
