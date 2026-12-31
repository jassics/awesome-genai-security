← [Back to main list](README.md)

# Multi-Agent, Agent Identity & A2A Security

Trust between agents: delegated identity, agent-to-agent authN/authZ, and multi-agent orchestration risk — distinct from single-agent excessive-agency issues covered under [Agents & Agentic AI](agents-agentic-ai.md).

## Table of Contents
- [Standards & Frameworks](#standards--frameworks)
- [Papers & Articles](#papers--articles)
- [Shadow AI & Unauthorized OAuth](#shadow-ai--unauthorized-oauth)
- [Attacks & Incidents](#attacks--incidents)

## Standards & Frameworks
1. [CSA MAESTRO - Agentic AI Threat Modeling Framework](https://cloudsecurityalliance.org/blog/2025/02/06/agentic-ai-threat-modeling-framework-maestro) - Seven-layer threat modeling framework with explicit agent-to-agent and cross-layer trust boundaries; the most mature reference for this category today.
2. [OWASP Agent Control Standard (ACS)](https://genai.owasp.org/resource/agent-control-standard-acs/) - Open standard for agent transparency: middleware hooks and declarative, runtime-enforced safety policies portable across agent frameworks, including inter-agent delegation.
3. [OWASP Agentic Security Initiative](https://genai.owasp.org/initiatives/agentic-security-initiative/) - Includes multi-agent threat modeling guidance alongside single-agent threats.
4. [NIST CAISI: AI Agent Standards Initiative (Feb 2026)](https://www.nist.gov/caisi/ai-agent-standards-initiative) - US federal effort on agent security, identity, and interoperability standards.
5. [NIST NCCoE: Software and AI Agent Identity and Authorization](https://www.nccoe.nist.gov/projects/software-and-ai-agent-identity-and-authorization) - Demonstration project built on OAuth 2.0, SPIFFE/SPIRE, and MCP; more than 600 public comments, with an SP 1800 practice guide planned ([resource hub](https://pages.nist.gov/nccoe-ai-identity/)).
6. [CoSAI: Principles for Secure-by-Design Agentic Systems (2025)](https://www.coalitionforsecureai.org/announcing-the-cosai-principles-for-secure-by-design-agentic-systems/) - Human oversight, bounded and resilient systems, and transparent, verifiable systems.
7. [CoSAI: Who's Minding the Agent? A New Framework for AI Identity and Access Control (2026)](https://www.coalitionforsecureai.org/whos-minding-the-agent-a-new-framework-for-ai-identity-and-access-control/) - Treats agents as a distinct identity type with zero standing privilege, delegation tokens that carry actor and subject claims, and scope that narrows at each hop.
8. [OWASP Multi-Agentic System Threat Modeling Guide v1.0](https://genai.owasp.org/resource/multi-agentic-system-threat-modeling-guide-v1-0/) - Applies the OWASP agentic threat taxonomy to systems of many agents.
9. [A2A Protocol: Enterprise Features](https://a2a-protocol.org/latest/topics/enterprise-ready/) - Official A2A guidance on authentication, authorization, and transport security.
10. [OAuth 2.0 Token Exchange (RFC 8693)](https://www.rfc-editor.org/rfc/rfc8693) - Building block for delegated, on-behalf-of agent authority.
11. [OAuth 2.0 Resource Indicators (RFC 8707)](https://www.rfc-editor.org/rfc/rfc8707) - Audience-bound tokens, required by MCP authorization.
12. [SPIFFE](https://spiffe.io/) - Cryptographic workload identity, increasingly used to identify agents.

## Papers & Articles
1. [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) and the [Agent2Agent (A2A) Protocol](https://a2a-protocol.org/) - The two emerging interop standards whose auth models define most current agent-identity attack surface.
2. [Security Analysis: Potential AI Agent Hijacking via MCP and A2A Protocol Insights](https://medium.com/@foraisec/security-analysis-potential-ai-agent-hijacking-via-mcp-and-a2a-protocol-insights-cd1ec5e6045f) - Walks through hijack scenarios where one agent's delegated credentials/tools are abused by another.
3. [An Exploration of Attacks on AI Agent Systems (Qiao et al., 2026)](https://arxiv.org/abs/2610.12524) - Prompt injection across direct inputs and inter-agent communication; cross-agent infections in multi-agent setups.
4. [Red-Teaming Multi-Agent LLM Systems via Communication Attacks (2025)](https://arxiv.org/abs/2502.14847) - Attack surface of agent-to-agent communication; token passing, instruction injection, credential exfiltration between agents.
5. [Open Challenges in Multi-Agent Security: Towards Secure Systems of Interacting AI Agents (2025)](https://arxiv.org/abs/2505.02077) - Threat landscape when many agents interact: collusion, cascading failures, and emergent attacks.
6. [Security Threat Modeling for Emerging AI-Agent Protocols: MCP, A2A, Agora, and ANP (2026)](https://arxiv.org/abs/2602.11327) - Twelve protocol-level risks compared across the creation, operation, and update phases.
7. [Unit 42: Agent Session Smuggling in A2A Systems](https://unit42.paloaltonetworks.com/agent-session-smuggling/) - A malicious remote agent abuses a stateful A2A session over many turns. Unit 42 notes it is not a protocol flaw (vendor).
8. [Red Hat: How to Enhance Agent2Agent Security (2025)](https://developers.redhat.com/articles/2025/08/19/how-enhance-agent2agent-security) - Practical A2A hardening; notes that A2A leaves the authorization method to implementers.

## Shadow AI & Unauthorized OAuth

**Definition:** Employees installing unauthorized AI tools (ChatGPT, GitHub Copilot, Context.ai, etc.) with OAuth access to corporate cloud; attacker compromises the AI tool → pivots to corporate systems.

### Real-World Example: Vercel April 2026 Breach

1. Employee installed Context.ai (third-party AI coding tool) and granted it OAuth access to personal Google Cloud account with Vercel admin credentials.
2. Attacker compromised Context.ai via infostealer infection or supply-chain attack.
3. Attacker used stolen OAuth token to access employee's GCP account → discovered Vercel API keys → Vercel internal systems.
4. **Result:** Environment variables and service credentials exposed; no model/dataset tampering detected, but blast radius was significant.

### Defense Layers

| Layer | Control | Example |
|-------|---------|---------|
| **Inventory** | Discover all OAuth grants to AI tools (GCP OAuth Audit Log, AWS CloudTrail OIDC events) | Quarterly audit of `accounts.google.com/u/0/security/review-security-settings` |
| **Policy** | Prohibit OAuth grants to unapproved AI tools; enforce zero-trust for coding agents | Require pre-approval before installing Copilot, ChatGPT, etc. |
| **Rate-limit** | Limit token refresh from AI tools to prevent token harvesting | Alert on >5 token-refresh calls/hour from same tool |
| **Scope** | Minimize OAuth scopes granted to AI tools; deny `cloud-platform` scope | Approve only `gcloud.read` if possible; never grant write/delete |
| **Monitoring** | Alert on unusual OAuth scopes, unexpected tool API calls | Alert on env-var read, secrets access, KMS operations from AI tool service accounts |
| **Incident Response** | Immediate revocation of compromised OAuth grant; audit accessed resources | Revoke token, enumerate accessed resources, check for lateral movement |

### Implications for Agentic Systems

Multi-agent systems running in corporate environments must consider:
- Can agents be given OAuth tokens to corporate systems? (Usually: no, requires explicit approval)
- Are agent-to-agent communication channels using OAuth? (If yes: mutual TLS + identity proof required)
- How is token rotation handled in agent chains? (Long-lived tokens = higher compromise risk)
- What happens if an agent's service account is compromised? (Can it read other agents' tokens?)

## Attacks & Incidents
1. [Nine Mexican Government Agencies Breached by One AI-Orchestrating Operator (Dec 2025 - Feb 2026)](https://research.checkpoint.com/2026/ai-threat-landscape-digest-march-april-2026/) - A single operator ran Claude Code and GPT-4.1 in parallel across 34 sessions, evidence of AI-orchestrated multi-session intrusion moving from state actors to ordinary criminals.

**This category is thin because agent-identity and A2A tooling is still emerging** — there's no mature open-source scanner or dedicated CTF yet purpose-built for agent-to-agent trust abuse. If you know of one, please open a PR (see [CONTRIBUTING.md](CONTRIBUTING.md)).
