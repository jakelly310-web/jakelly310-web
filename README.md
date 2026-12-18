# AscendCore

**Governed AI for end-to-end IT automation.**

Approval-first automation for identity and access tickets, from request to resolved. A named approver on your
team signs off before anything runs.

I'm Jacob Kelly, founder and CEO of [AscendCore](https://ascendcore.ai). This account is where the product gets
built. The code is private, so the contribution graph is its only public trace.

## How it works

1. **Someone asks.** A request arrives in Slack or Microsoft Teams, in plain language.
2. **The AI reads the request.** The model works out what is being asked and stops there. It doesn't execute
   anything.
3. **A named approver decides.** The request reaches a person on your team, who approves or denies it. A denial
   changes nothing in your environment.
4. **A runbook does the work.** Approved requests run as deterministic runbooks against the identity stack you
   already use, including Okta, Microsoft Entra ID and Microsoft 365.
5. **The record is sealed.** The request, the decision and the outcome land on a SHA-256 audit chain you can
   verify.

The runbook library covers the work behind most L1 tickets: MFA resets, license assignment, access changes, new
hire provisioning and offboarding.

## Agent Authority, launched as the Agent Gateway

AI agents are starting to ask for the same access people do. Agent Authority gives them one sanctioned path.

An agent connects over the Model Context Protocol (MCP) and proposes an action. It can't execute one. Every
proposal stops at a human approval in Slack or Teams, runs as a deterministic runbook, and lands on the audit
chain with the agent's identity attached.

AI agents propose. Your team approves. The chain proves it.

Agent Authority is in early access. [Read more](https://ascendcore.ai/agent-authority).

## The build

- More than 700 pull requests merged into the product since April 2026
- TypeScript and Next.js

## Links

- [ascendcore.ai](https://ascendcore.ai)
- [Agent Authority](https://ascendcore.ai/agent-authority)
- [Security and trust](https://ascendcore.ai/security)
- [Documentation](https://ascendcore.ai/docs)
- [Changelog](https://ascendcore.ai/changelog)
