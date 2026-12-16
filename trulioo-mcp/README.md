# Trulioo MCP plugin

Use Trulioo tools for business verification and cited product guidance. The
package contains two skills and client configuration, not service credentials
or a local backend. The [GitHub distribution](https://github.com/Trulioo/trulioo-mcp)
is separate from Trulioo's hosted marketplace catalog and the MCP service.

Choose one install route. For `https://mcp.trulioo.com/mcp`, connect with
Trulioo's browser OAuth flow (authorization code + PKCE). Installation, account
access and authorization for a particular verification are separate.


This package has no local backend or npm install step. Connecting to hosted MCP
and performing consequential or billed actions require separate authorization.

## Install

### Claude Code

```
/plugin marketplace add Trulioo/trulioo-mcp
/plugin install trulioo-mcp@trulioo
```

Use `/mcp` to connect. For a version-pinned install or noninteractive shell
commands, follow the [GitHub installation guide](https://github.com/Trulioo/trulioo-mcp#install).

### Claude Cowork and Claude chat

- **Cowork, plugin**: install Trulioo where offered in your Claude plugin
  library. Connect the server under **Connectors**. Cowork loads the skills,
  command and agent; do not use Claude Code install commands in Cowork.
- **Chat, plugin**: if your organization offers Trulioo in **Customize > Plugins**,
  install it and connect the bundled server from **Connectors**. Expect skills
  and commands-as-skills; do not rely on the packaged agent in chat.
- **Chat, tools only**: add `https://mcp.trulioo.com/mcp` as a custom connector,
  then press **Connect**. On Team and Enterprise, an organization Owner adds the
  connector first. This does not install skills, a command, or an agent.

Use one route per app to avoid duplicate tools and OAuth grants.

### OpenAI Codex

Use the [version-pinned marketplace command](https://github.com/Trulioo/trulioo-mcp#install),
then select **Trulioo**, install and enable it in Codex's plugin browser, and
connect the server. Marketplace registration is not installation. Expect the
portable skills, not the Claude command or agent. Use a direct URL connection
instead if you only need tools.

### ChatGPT

For tools only, enable a workspace-approved custom MCP connection to
`https://mcp.trulioo.com/mcp` and complete OAuth. For skills, use an approved
[marketplace import](https://learn.chatgpt.com/docs/enterprise/plugin-management)
and plan to use Desktop. Imports with bundled MCP configuration can be marked
**Desktop only**. A separate workspace package can pair skills with an existing
registered app where supported. Verify the import, connection and active skills
in that workspace. None of these routes implies a public listing.

## Client support by route

These are the intended components. Check what your workspace permits and your
client actually loads. The package does not prove OAuth or rendering.

| Client | MCP tools | Packaged skills, command, agent | MCP Apps UI |
|---|---|---|---|
| Claude Code | Yes | Yes | Not claimed by this projection |
| Claude Desktop (Cowork) | Yes | Yes | Not claimed |
| Claude chat (web/Desktop, plugin route) | Yes, after connection | Skills and commands-as-skills; no agent dependency | Verify actual rendering |
| Claude Desktop (chat, URL connector) | Yes | No | Verify session and client support |
| Codex, marketplace plugin | Yes, after connection | Skills; no Claude command or agent | Not claimed |
| ChatGPT, custom MCP connection | Tools only | No | Verify actual rendering |
| ChatGPT, approved package import | Via the bundled or registered connection | Skills; no Claude command or agent promised | Verify actual rendering |
| Claude API MCP connector | Tools only | No | No |

See [Claude's plugin platform support](https://claude.com/docs/plugins/platform-support)
for organization controls. Advertised resources or raw card HTML do not prove
that your client renders an MCP App.

## Data sent to Trulioo

Browser OAuth uses your Trulioo account and grants the client tokens for the
approved access. Sign in through the browser flow; never paste passwords, API
keys, authorization codes, or tokens into prompts.

Documentation lookup sends your question; keep it free of customer data.
Business workflows send only the details required for the requested checks, such
as business name, jurisdiction, registration number or address, and any required
consent. Follow-up lookups use transaction IDs. Depending on the authorized
checks, results may include ownership, business risk, or other verification data.
The bundle does not store workflow data locally; Trulioo's hosted service handles
service data as described in the [Services Privacy Policy](https://www.trulioo.com/services-privacy-policy).
Your client may retain conversations under its own policies.

## First run: no writes, no customer data

These checks do not require a skill, slash command or agent. Start a fresh
conversation after connecting. Ask the assistant to report the Trulioo tools
visible in the actual session catalog. If `trulioo_health` is available, call
it once and report the observed `auth_status` and `mode`. Say when either is
unavailable; do not infer auth, mode, or entitlement from the URL or tool list.
Do not search or verify a business to test a connection.

In a separate prompt, ask: “Use `ask_docs` to answer: How does KYB verify a
business? Use only citations returned by the tool.” Send no customer data in the
question. If the tool is unavailable, asks for clarification, or finds no answer,
report that result, not a guess. The bounded documentation lookup does not
change verification or account state and is not authorization. Do not label
its answer with a session mode or infer what the account can use from it.

## Separate exercise: synthetic Verify and consent

Use an approved synthetic fixture and a health response showing
`auth_status: "ok"` and `mode: "sandbox"`. Stop if either is missing or different.
Ask for the proposed subject and checks without submitting. Then explicitly
approve one synthetic verification and provide any required datasource consent.
Use the visible schema. A normal prompt or `/trulioo-mcp:kyb-due-diligence` on a
client that loads it can start the workflow; neither supplies authorization or
consent on its own. Report the returned status, `test_mode` and provenance where
present. If the outcome is unknown, retain its reference and do not resubmit.

## What you get

**MCP server `trulioo`** — the actual session catalog determines which direct
KYB tools and documentation lookup you can call. For a clear business and country,
use `kyb_verify` only after authorization and any required consent. Use
`kyb_search` for a requested search or when you need candidate selection. A
search-only request ends with the candidates and limitations. Verify a selected
candidate only when the user selects it and authorizes the reviewed checks.

Keep the transaction ID if returned. `transaction_get` reads its lifecycle;
consult the returned continuation instructions if it is pending. The three
transaction-bound specialty readers return retained UBO Discovery, Web Insights,
or Business Risk evidence without submitting new verification work. If Verify
returns an unknown outcome without a transaction ID, retain the operation
reference for support rather than retrying.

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

**Skills** — two packaged guides:

| Skill | Covers |
|---|---|
| `trulioo-onboarding` | Check the connection and answer general product questions from cited documentation |
| `trulioo-kyb` | Business search, authorization and consent, verification, recovery, and source-attributed results |

**Slash command** - `/trulioo-mcp:kyb-due-diligence`, the guided business
due-diligence sequence end to end.

**Agent `identity-orchestrator`** - answers product questions from cited
documentation and chains the direct-first workflow without turning any single
signal into a decision. Neither the command nor the agent is required for the
portable skills or the tools-only route.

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

The standalone verifier is not included in this plugin folder. Follow the
[GitHub verification guide](https://github.com/Trulioo/trulioo-mcp#verify-who-published-this)
for the matching tagged release and standalone verifier. Issuer verification
checks both the sealed files and the signing key against Trulioo's published JWKS.
An offline check against an embedded key does not establish publisher provenance.

See `com.trulioo.kya/README.md` for the wire format and sealed file set. This
listing README is not signed. Verifying the package does not verify the hosted
service, account authority, or quality of a returned business result.

## This directory is generated

In the published GitHub repository, this directory is release output. Request
changes through Trulioo support instead of editing the distribution. Changes to
sealed files require a new issuer signature. GitHub publication does not update
or qualify the hosted catalog or the MCP service.

If the connection fails, check client/workspace policy and OAuth. Report the
client, failing operation and observed mode, if available. Never share tokens,
credentials or customer data. Reconnecting and observing health does not prove
that a business workflow is available.

Contact [support@trulioo.com](mailto:support@trulioo.com).

## License

Apache License 2.0; see `LICENSE`. Access to Trulioo services is governed
separately by the applicable Trulioo agreement and authentication.
