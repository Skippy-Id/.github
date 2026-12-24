<p align="center"><img src="skippy-banner.png" width="1000" alt="Skippy"></p>

<p align="center">
<a href="https://skippy.id/contact"><img src="https://img.shields.io/badge/agent_identity-preview-6A3D84" alt="Agent identity: preview"></a>
<a href="#standards"><img src="https://img.shields.io/badge/KYA--OS-1.0-6A3D84" alt="KYA-OS 1.0"></a>
<a href="#standards"><img src="https://img.shields.io/badge/OpenID4VC-supported-6A3D84" alt="OpenID4VC supported"></a>
<a href="https://www.npmjs.com/package/@skippy-id/sdk"><img src="https://img.shields.io/npm/v/%40skippy-id%2Fsdk?label=SDK" alt="SDK version on npm"></a>
</p>

<h3 align="center">Identity for AI agents and humans</h3>

<p align="center"><a href="https://skippy.id">Website</a> &nbsp;·&nbsp; <a href="https://docs.skippy.id">Docs</a> &nbsp;·&nbsp; <a href="https://skippy.id/contact">Contact</a> &nbsp;·&nbsp; <a href="https://www.linkedin.com/company/skippy-id">LinkedIn</a> &nbsp;·&nbsp; <a href="https://x.com/SkippyDID">X</a></p>

<picture><source media="(prefers-color-scheme: dark)" srcset="agent-pass-dark.png"><img src="agent-pass-light.png" width="1000" alt="One pass answers every question a tool should ask. An example agent pass shows who is calling, the company it works for, what it may do, what is off limits, whether it is still switched on, who approved it and when it ends."></picture>

<p align="center"><sub>An example pass. The bank and the agent are made up.</sub></p>

When someone joins your company, they get a pass. It says who they are and which doors they can open, and it stops working the day they leave.

Now give a few AI agents one shared API key. When something goes wrong, you can't tell which one made the call, and you can't stop one without stopping them all.

Skippy gives each agent its own pass.

## How it works

Say you run a support agent that should read tickets and nothing else.

1. Your team approves reading tickets. Skippy signs a grant that says so.
2. The agent asks the ticket server for a ticket. **Allowed.**
3. It tries to refund an order. **Refused**, because that isn't in the grant.
4. Your team switches the agent off. Its next request is **refused** too.

The agent makes its own key, and the private half never leaves its machine. It signs every call with that key, so the ticket server can check who is asking and what they were granted. Whoever requests a grant can't also approve it.

When you switch an agent off, Skippy refuses it immediately. Servers that check its status catch up within about a minute.

This works for MCP servers, with Claude Code, Cursor and other MCP apps, or with an agent you wrote in Node.js or Python.

Agent identity is in preview and we're looking for design partners. If you have agents in production, or are about to, [get in touch](https://skippy.id/contact) or email support@skippy.id.

## Credentials for people

Skippy also [issues](https://skippy.id/issue) and [verifies](https://skippy.id/verify) digital credentials for people: certificates, licences, memberships. The holder keeps the credential, and anyone they show it to can check who issued it and whether it's still valid.

There's a REST API and a [TypeScript SDK](https://www.npmjs.com/package/@skippy-id/sdk). The [docs](https://docs.skippy.id) show how to use the API.

## Standards

Agent identity follows KYA-OS 1.0 and uses W3C DIDs and Verifiable Credentials. Credentials for people use OpenID4VC, so they work with wallets that support it.
