# Trulioo MCP plugin

Give an AI agent business verification, ownership and research evidence from
Trulioo, with the source, coverage and limitations returned by each check.

This GitHub repository distributes the **Trulioo**
[Agent Plugins](https://agent-plugins.org) 1.0.0 bundle. The package provides
skills and client configuration; Trulioo hosts the tools separately. Installing
one does not authorize the other. The separately hosted marketplace catalog is
not this GitHub release and may list a different version.

## Install

**Claude Code** — install the full package (connector, skills, command and agent)
from the GitHub marketplace in an interactive session:

```
/plugin marketplace add Trulioo/trulioo-mcp
/plugin install trulioo-mcp@trulioo
```

For a pinned pilot, add `Trulioo/trulioo-mcp#v0.7.12` instead. For
noninteractive setup, use `claude plugin marketplace add` and `claude plugin install`
with the same arguments. Start a fresh session and use `/mcp` to connect Trulioo.

**OpenAI Codex** — register the GitHub marketplace for the portable skills:

```
codex plugin marketplace add Trulioo/trulioo-mcp --ref v0.7.12
```

Then select **Trulioo** in Codex's plugin browser, install and enable it, and
connect its server. Marketplace registration alone does not install the plugin.
The Codex route does not promise Claude's native command or agent.

**Claude Cowork** — install Trulioo where offered in your Claude plugin library
and connect its bundled server under **Connectors**. Cowork supports the skills,
command and agent. Use the library's install controls, not Claude Code commands.

**Claude chat (web/Desktop)** — if Trulioo is available under
**Customize > Plugins**, install it and connect the bundled server from
**Connectors**. Expect skills and commands-as-skills; do not rely on the packaged
agent in chat. For tools only, add `https://mcp.trulioo.com/mcp` as a custom
connector and press **Connect**. On Team and Enterprise, an organization Owner
adds the custom connector first. Choose one route per app to avoid duplicate tools
and OAuth grants.

**ChatGPT** — for tools only, use a workspace-approved [custom MCP connection](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)
to `https://mcp.trulioo.com/mcp`. This does not install the repository's skills.
For skills, use an administrator-approved [marketplace import](https://learn.chatgpt.com/docs/enterprise/plugin-management)
and plan to use Desktop: an import with bundled MCP configuration may be marked
**Desktop only**. A separate workspace package can pair the skills with an
existing registered app where supported. Verify web availability and active
components in that workspace; neither route implies a public directory listing.

Workspace policy controls installation and actions. Connect to `/mcp` using
Trulioo's browser OAuth flow (authorization code + PKCE). Choose **Sandbox** if
available for a synthetic pilot, then confirm the actual mode in the session.
OAuth is not authorization to run a verification.

For a separate tools-only sandbox demo in Claude Code:

```sh
claude mcp add --transport http trulioo-sandbox https://mcp.trulioo.com/mock/mcp
```

The demo accepts unauthenticated requests from compatible clients. If your client
prompts for OAuth, stop and use the approved authenticated connection instead.

For the authenticated CLI tools-only route instead of the plugin:

```sh
claude mcp add --transport http trulioo https://mcp.trulioo.com/mcp
# In Claude, run /mcp and authenticate Trulioo.
codex mcp add trulioo --url https://mcp.trulioo.com/mcp
codex mcp login trulioo
```

The demo does not validate the authenticated connection or install any skills.
Inspect its own tool list; it may omit tools available on `/mcp`.

## Client support by route

This table describes the intended package or connection. It does not certify
installation, OAuth, skill activation, or rendering in your client or workspace.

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

A resource in the advertised catalog does not prove that a client renders it.

## First run: no writes, no customer data

Start a fresh conversation after connecting. This works without the bundled
skills or command. Ask for two separate checks:

> Check the Trulioo connection without running a search or verification. Report
> the Trulioo tools actually visible in this session. If `trulioo_health` is
> available, call it once and report only its observed `auth_status` and `mode`.
> If a tool or field is absent, say so. Do not infer what the account can use.

> Use `ask_docs` to answer “How does KYB verify a business?” Cite only sources
> returned by the tool. If the tool is unavailable, needs clarification, or
> returns no answer, say so. Send no customer data and do not run a verification.

Health reports connection facts, not account entitlements. Do not infer auth or
mode from the endpoint, the tool list, or the documentation answer. A docs answer
is product guidance, not a sandbox or live verification result.

## Separate exercise: synthetic Verify and consent

Only after the no-write checks, use an approved synthetic fixture and a health
response showing `auth_status: "ok"` and `mode: "sandbox"`. Stop if either is
missing or different. Ask the agent to review the subject and checks without
submitting. Then explicitly authorize one synthetic verification and supply
any required datasource consent. Use the advertised schema. In Claude Code,
`/trulioo-mcp:kyb-due-diligence` is optional and grants no permission. Inspect the
returned status, `test_mode` and provenance where present. If the outcome is
unknown, retain the returned reference and do not resubmit.

## Verify who published this

The bundle carries a `com.trulioo.kya` attestation: an Ed25519 signature over a
content digest of the manifest, skills, command, and agent. Released bundles are
signed by the **Trulioo KYA issuer** - the same authority that signs agent
identities - so the signing key id resolves in the issuer's published JWKS.

```sh
git clone --branch v0.7.12 https://github.com/Trulioo/trulioo-mcp && cd trulioo-mcp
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
| `trulioo-onboarding` | Check the connection and answer general product questions from cited documentation |
| `trulioo-kyb` | Business search, authorization and consent, verification, recovery, and source-attributed results |

Plus one slash command, `/trulioo-mcp:kyb-due-diligence`, and the
`identity-orchestrator` agent, which picks the tools the session advertises and
never turns a single signal into a decision.

Support: <support@trulioo.com>.

## License

[Apache License 2.0](LICENSE). Access to Trulioo services is governed separately by
the applicable Trulioo agreement and authentication.
