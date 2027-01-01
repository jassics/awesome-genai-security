# Awesome GenAI Security [![Awesome](https://awesome.re/badge-flat2.svg)](https://awesome.re)

[![Focus: GenAI & Agentic AI Security](https://img.shields.io/badge/Focus-GenAI%20%26%20Agentic%20AI%20Security-8b5cf6)](#table-of-contents)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Last Commit](https://img.shields.io/github/last-commit/jassics/awesome-genai-security)](https://github.com/jassics/awesome-genai-security/commits/main)

A curated list of links, references, books, videos, tutorials (Free or Paid), Exploit, CTFs, Hacking Practices, etc., which are related to GenAI, LLM, RAG, MCP, Agents, and Agentic AI security.

> **Note:** `awesome-agentic-ai-security` has been folded into this list. Agentic AI security — agent foundations, frameworks, autonomy risks, MCP, and multi-agent threats — now lives here alongside LLM and RAG security.

> **Related lists:** For deep academic paper tracking (jailbreak/backdoor/defense research), see [awesome-llm-security](https://github.com/corca-ai/awesome-llm-security). For an MCP-only deep dive, see [awesome-mcp-security](https://github.com/Puliczek/awesome-mcp-security). This list stays practitioner-focused — standards, tools, incidents, courses, and hands-on practice across the full LLM/RAG/MCP/Agent/Agentic AI stack.

## GenAI Security Categories
Each sub-domain of GenAI security has its own page with papers/standards, tools, attacks & incidents, and practice/CTFs specific to it.

| Category | Covers |
|---|---|
| [**LLM Security**](llm-security.md) | Jailbreaks, prompt injection, model theft, training-data poisoning, core OWASP/NIST references |
| [**RAG Security**](rag-security.md) | Retrieval pipeline, vector-DB access control, embedding/index poisoning |
| [**MCP Security**](mcp-security.md) | Model Context Protocol servers/clients, tool poisoning, auth, transport |
| [**Agents & Agentic AI**](agents-agentic-ai.md) | Single-agent autonomy, excessive agency, memory poisoning, agent frameworks |
| [**Multi-Agent, Agent Identity & A2A**](multi-agent-identity.md) | Agent-to-agent trust, delegated identity, multi-agent orchestration risk |
| [**AI Harness, Runtime & Loop Engineering**](ai-harness-loop-engineering.md) | Tool-calling loops, sandboxing, coding-agent/IDE-harness supply chain |
| [**AI Observability, Logging & Monitoring**](ai-observability-monitoring.md) | LLM/agent tracing, drift detection, runtime guardrail enforcement |
| [**AI Incident Response & Governance**](ai-incident-response.md) | IR playbooks for LLM/RAG/agentic breaches, case studies, recovery procedures |

Cross-cutting material that doesn't belong to a single category — books, courses, certifications, regulation, and the full incident timeline — stays below.

## Table of Contents
- [GenAI Security Categories](#genai-security-categories)
- [AI Security Books](#ai-security-books)
- [AI Security Videos & Podcasts](#ai-security-videos--podcasts)
- [Online Tutorials / Blogs / Presentations](#online-tutorials--blogs--presentations)
- [Online Courses (Paid/Free)](#online-courses-paidfree)
- [Study Plans, Roadmaps & Interview Prep](#study-plans-roadmaps--interview-prep)
- [AI Security Certifications](#ai-security-certifications)
- [AI Red Teaming](#ai-red-teaming)
- [GenAI Security Attacks, Breaches & Incidents](#genai-security-attacks-breaches--incidents)
- [Regulatory Frameworks & Governance](#regulatory-frameworks--governance)
- [AI Incident Response & Governance](#ai-incident-response--governance)
- [Newsletters & Communities](#newsletters--communities)
- [Contributing](#contributing)
- [Contributors](#contributors)
---
![GenAI security banner](awesome-genai-security-banner.png)

## AI Security Books
1. [AI Engineering by Chip Huyen](https://www.oreilly.com/library/view/ai-engineering/9781098166298/)
2. [Designing Machine Learning Systems](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/)
3. [Hands-On Large Language Models](https://www.oreilly.com/library/view/hands-on-large-language/9781098150952/)
4. [The Developer's Playbook for Large Language Model Security: Building Secure AI Applications by Steve Wilson](https://www.oreilly.com/library/view/the-developers-playbook/9781098162191/)
5. [10 Best AI Security Books (Practical DevSecOps)](https://www.practical-devsecops.com/best-ai-security-books/)
6. [AI Security E-book 101 (Practical DevSecOps, PDF)](https://www.practical-devsecops.com/wp-content/uploads/2025/11/AI-Security-E-book-101.pdf)
7. [Red Teaming AI: A Field Manual for Attacking Intelligent Systems - Philip A. Dursey (No Starch, early access)](https://nostarch.com/red-teaming-AI)
8. [Not with a Bug, But with a Sticker - Ram Shankar Siva Kumar & Hyrum Anderson](https://www.goodreads.com/book/show/63079484-not-with-a-bug-but-with-a-sticker)
9. [Generative AI Security - Ken Huang, Yang Wang (Springer)](https://link.springer.com/book/10.1007/978-3-031-54252-7)
10. [Adversarial AI Attacks, Mitigations, and Defense Strategies - John Sotiropoulos (Packt)](https://www.packtpub.com/en-us/product/adversarial-ai-attacks-mitigations-and-defense-strategies-9781801300568)
11. [Securing AI Agents: Foundations, Frameworks, and Real-World Deployment - Ken Huang & Chris Hughes (Springer, 2025)](https://link.springer.com/book/10.1007/978-3-032-02130-4) - The most direct book on agent security, covering multi-agent identity and communication.
12. [Agentic AI for Cybersecurity - Omar Santos (Cisco Press, 2026)](https://www.oreilly.com/library/view/agentic-ai-for/9780135589861/) - Using agents for security and securing them, drawing on OWASP and CoSAI.
13. [AI Under Attack - Kris Kimmerle & David Okeyode (Packt, 2026)](https://www.oreilly.com/library/view/ai-under-attack/9781806119936/) - Defending LLMs, RAG systems, and autonomous agents against prompt injection and tool abuse.
14. [AI Agents for Offensive Security - Mark Foudy (Manning, MEAP)](https://www.manning.com/books/ai-agents-for-offensive-security) - Using agents for penetration testing and offensive work.

## AI Security Videos & Podcasts
1. [Intro to LLM Security - WhyLabs](https://www.youtube.com/watch?v=dj1H4g4YSlU)
2. [OWASP Top 10 for LLM Applications Explained - OWASP](https://www.youtube.com/watch?v=engR9tYSsug)
3. [Hacking LLMs and Prompt Injection - LiveOverflow](https://www.youtube.com/watch?v=Sv5OLj2nVAQ)
4. [DEF CON AI Village (YouTube channel)](https://www.youtube.com/@aivillage) - Talks from the AI Village, including AI red teaming.
5. [How Do Large Language Models Work? | LLM Architecture Explained](https://youtu.be/klcCPgbn3GM)
6. [Agentic ProbLLMs: Exploiting AI Computer-Use and Coding Agents - Johann Rehberger (39C3)](https://media.ccc.de/v/39c3-agentic-probllms-exploiting-ai-computer-use-and-coding-agents) - Live exploitation of coding and computer-use agents.
7. [New Important Instructions: Real-World Exploits in LLM Apps - Johann Rehberger (37C3)](https://media.ccc.de/v/37c3-12292-new_important_instructions) - The classic talk on indirect prompt injection and data exfiltration.
8. [Software Is Changing (Again) - Andrej Karpathy (YC AI Startup School)](https://www.youtube.com/watch?v=LCEmiRjPEtQ) - "Software 3.0" and partial-autonomy agents; useful context for securing them.
9. [Black Hat (YouTube)](https://www.youtube.com/@BlackHatOfficialYT) - Briefings, including a growing set of agent and MCP exploitation talks.

### Podcasts
1. [The MLSecOps Podcast](https://mlsecops.com/podcast) - Practitioner conversations on securing ML pipelines, LLM apps, and AI agents.
2. [AI Security Podcast](https://www.aisecuritypodcast.com/) - Two former CISOs on securing AI systems and tracking AI-driven threats.

More category-specific videos live on each [category page](#genai-security-categories) (e.g. RAG explainer under RAG Security, excessive-agency under Agents & Agentic AI).

## Online Tutorials / Blogs / Presentations
General GenAI security tutorials and career material. Attack-specific blogs/articles live on the relevant [category page](#genai-security-categories).

1. [What are foundational models?](https://www.datacamp.com/blog/what-are-foundation-models)
2. [A quick check on the AI Threat Model](https://plot4.ai/assessments/quick-check)
3. [Security Incident Response using LLM](https://engineering.mercari.com/en/blog/entry/20241206-streamlining-security-incident-response-with-automation-and-large-language-models/)
4. [AI Security Interview Questions (Practical DevSecOps)](https://www.practical-devsecops.com/ai-security-interview-questions/)
5. [Emerging AI Security Roles (Practical DevSecOps)](https://www.practical-devsecops.com/emerging-ai-security-roles/)
6. [AI Security Engineer Roadmap (Practical DevSecOps)](https://www.practical-devsecops.com/ai-security-engineer-roadmap/)
7. [AWS: The Generative AI Security Scoping Matrix](https://aws.amazon.com/ai/security/generative-ai-scoping-matrix/) - Frames security responsibilities across five generative-AI deployment scopes, from consumer apps to self-hosted models.
8. [Azure AI Security Best Practices (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/security/fundamentals/ai-security-best-practices) - Azure-specific guidance for securing AI workloads, data, and access.
9. [Google Cloud: Security Best Practices for Generative AI Workloads](https://docs.cloud.google.com/docs/security/security-best-practices-genai) - GCP guidance covering architecture, agents, and application controls.
10. [Simon Willison: Prompt Injection Tag](https://simonwillison.net/tags/prompt-injection/) - Ongoing analysis of prompt-injection and agent security failures.
11. [Invariant Labs Blog](https://invariantlabs.ai/blog) - MCP and agent attack research, including tool poisoning and toxic agent flows.
12. [Unit 42: AI Threat Research](https://unit42.paloaltonetworks.com/tag/ai/) - Threat research on agents and AI supply chains (vendor).
13. [NVIDIA AI Red Team: Practical LLM Security Advice](https://developer.nvidia.com/blog/practical-llm-security-advice-from-the-nvidia-ai-red-team/) - Lessons from red-teaming production systems.
14. [Microsoft Security Blog: AI and Agents](https://www.microsoft.com/en-us/security/blog/topic/ai-and-machine-learning/) - Covers indirect injection, cross-prompt injection (XPIA) defenses, and MCP threats (vendor).
15. [CSA AI Safety Initiative Lab Space](https://labs.cloudsecurityalliance.org/) - Frequent research notes on new agent threats. They are AI-assisted, so verify against primary sources.

## Online Courses (Paid/Free)
1. [Stanford CS-324: Large Language Models](https://stanford-cs324.github.io/winter2022/)
2. [Princeton COS 597G: Understanding Large Language Models](https://www.cs.princeton.edu/courses/archive/fall22/cos597G/)
3. [Coursera: GenAI with LLM](https://www.coursera.org/learn/generative-ai-with-llms#modules)
4. [Coursera: Generative AI Engineering with LLMs Specialization](https://www.coursera.org/specializations/generative-ai-engineering-with-llms#courses)
5. [Coursera: Generative AI for Cybersecurity Professionals (IBM)](https://www.coursera.org/specializations/generative-ai-for-cybersecurity-professionals)
6. [Coursera: AI for Cybersecurity (JHU)](https://www.coursera.org/specializations/ai-for-cybersecurity)
7. [AttackIQ: The foundation of AI Security](https://www.academy.attackiq.com/courses/foundations-of-ai-security)
8. [Microsoft AI Red Teaming 101 (Microsoft Learn)](https://learn.microsoft.com/en-us/security/ai-red-team/training) - Free training on GenAI vulnerabilities, single/multi-turn attacks, spotlighting defenses, and PyRIT automation.
9. [SANS SEC545: GenAI and LLM Application Security](https://www.sans.org/cyber-security-courses/genai-llm-application-security/) - RAG/vector-DB security, prompt injection, MLOps hardening, and agentic AI security (maps to GIAC GAIPS).
10. [DeepLearning.AI: Red Teaming LLM Applications](https://www.deeplearning.ai/courses/red-teaming-llm-applications/) - Hands-on course on identifying and evaluating LLM app vulnerabilities.
11. [DeepLearning.AI: Safe and Reliable AI via Guardrails](https://www.deeplearning.ai/courses/safe-and-reliable-ai-via-guardrails/) - Moving LLM apps to production with runtime guardrail controls.
12. [DeepLearning.AI: Quality and Safety for LLM Applications](https://www.deeplearning.ai/courses/quality-safety-llm-applications/) - Evaluating and monitoring LLM app safety/security in production.
13. [Hugging Face Agents Course](https://huggingface.co/learn/agents-course) - Free course on building and deploying AI agents; useful foundation before threat-modeling agentic systems.
14. [Microsoft: AI Agents for Beginners](https://github.com/microsoft/ai-agents-for-beginners) - Free 18-lesson course, including lessons on trustworthy and secure agents.
15. [DeepLearning.AI: Building Code Agents with Hugging Face smolagents](https://www.deeplearning.ai/short-courses/building-code-agents-with-hugging-face-smolagents/) - Covers sandboxing and safely running code that LLMs generate.
16. [Coursera: AI Agent Security - Securing AI Agents & LLM Apps](https://www.coursera.org/learn/agent-security) - Securing tool-using agents.

## Study Plans, Roadmaps & Interview Prep
Structured paths for going from "interested in AI security" to job-ready.

1. [GenAI Security Study Plan](https://github.com/jassics/security-study-plan/blob/main/genai-security-study-plan.md) - Week-by-week plan for learning GenAI and LLM security.
2. [AI Security Career Roadmap](https://github.com/jassics/cybersecurity-roadmap/blob/main/ai-security-career-roadmap.md) - Skills, milestones, and role progression for an AI security career.
3. [AI Security Interview Questions](https://github.com/jassics/security-interview-questions/blob/main/ai-security-interview-questions.md) - Question bank for AI/GenAI security interviews.
4. [AI/ML Security Learning Resources](https://github.com/jassics/awesome-cybersecurity-learning-resources/blob/main/awesome-aiml-security-learning-resources.md) - Wider collection of AI/ML security learning material.

## AI Security Certifications
1. [Certified AI Security Professional (CAISP) by Practical DevSecOps](https://www.practical-devsecops.com/certified-ai-security-professional/) – Securing AI systems, models, and pipelines against adversarial threats, LLM vulnerabilities, AI supply chain risks, data poisoning, and AI-specific security frameworks. Hands-on, practitioner-level skills.
2. [GIAC AI Platform Security (GAIPS)](https://www.giac.org/certifications/ai-security-platform-security-gaips) - Hands-on (CyberLive) certification for auditing and securing GenAI applications, LLM pipelines, and agentic AI systems.
3. [GIAC AI Security Automation Engineer (GASAE)](https://www.giac.org/certifications/ai-security-automation-engineer-gasae) - Validates using AI/automation across offensive, defensive, and cloud security operations.
4. [ISC2 AI Security Certificate](https://www.isc2.org/landing/ai-security-skills) - On-demand course bundle covering AI fundamentals, AI risk management, secure-by-design, and global AI regulation.
5. [IAPP Artificial Intelligence Governance Professional (AIGP)](https://iapp.org/certify/aigp) - Governance-focused certification covering AI risk management, compliance, and responsible AI program management.
6. [ISACA Advanced in AI Security Management (AAISM)](https://www.isaca.org/credentialing/aaism) - AI security management credential for security leaders.
7. [Cyera Certified Agentic Security Practitioner](https://www.cyera.com/certification/agentic-security-practitioner) - Foundational agentic-security certification, run by a vendor but vendor-neutral.
8. [Proofpoint Certified AI Agent Security Specialist](https://www.proofpoint.com/us/ai-agent-security-specialist-2026) - Free certification covering agents, MCP, and agentic security frameworks. The 2026 cohorts have closed, so check for 2027 dates (vendor).

## AI Red Teaming
General red-teaming methodology and orgs. Category-specific red-team tools/guides (LLM, Agentic) live on their [category pages](#genai-security-categories).

1. [Microsoft AI Red Team](https://learn.microsoft.com/en-us/security/ai-red-team/)
2. [Anthropic Red Teaming Research](https://www.anthropic.com/research#red-teaming)
3. [MITRE ATLAS - Tools, Data & Case Studies (GitHub)](https://github.com/mitre-atlas)
4. [AI Red Teaming Guide - Humane Intelligence](https://www.humane-intelligence.org/)
5. [Google DeepMind: Evaluating Frontier Models for Dangerous Capabilities](https://arxiv.org/abs/2403.13793)
6. [OWASP GenAI Red Teaming Guide](https://genai.owasp.org/resource/genai-red-teaming-guide/) - Methodology for red teaming GenAI/LLM applications.
7. [Lessons from Red Teaming 100 Generative AI Products (Microsoft, 2025)](https://arxiv.org/abs/2501.07238) - Practical lessons from Microsoft's AI red team.
8. [CSA Agentic AI Red Teaming Guide](https://cloudsecurityalliance.org/artifacts/agentic-ai-red-teaming-guide) - Twelve categories of agent-specific tests, including authorization hijacking, goal manipulation, and memory poisoning.
9. [NIST CAISI: Insights from a Large-Scale AI Agent Red-Teaming Competition](https://www.nist.gov/blogs/caisi-research-blog/insights-ai-agent-security-large-scale-red-teaming-competition) - What a public competition with Gray Swan and UK AISI showed about agent hijacking.

## GenAI Security Attacks, Breaches & Incidents
Notable real-world incidents involving GenAI and LLM security, newest first. For ongoing tracking, see the quarterly OWASP GenAI Exploit Round-ups ([Q3 2026](https://genai.owasp.org/2026/10/08/genai-and-agentic-ai-exploit-roundup-q3-2026/), [Q2 2026](https://genai.owasp.org/2026/07/08/genai-and-agentic-ai-exploit-roundup-q2-2026/)) on the OWASP GenAI blog and the [AI Incident Database](https://incidentdatabase.ai/). Incidents are also cross-listed on the relevant [category page](#genai-security-categories) (e.g. MCP incidents under MCP Security).

### Incident Patterns & Real-World Threat Evolution

The GenAI security landscape has shifted from research/novelty (2023–2024) to operational threats (2025–2026). Key patterns:

| Period | Threat Driver | Attacker Profile | Impact | Examples |
|--------|---------------|------------------|--------|----------|
| 2023–2024 | Novelty, research | Academics, hobbyists | Proof-of-concept | Bing jailbreak, Samsung leak |
| 2024–2025 | Business logic abuse | Script kiddies, scammers | Direct financial loss | Chevrolet $1 SUV, Air Canada refunds |
| **2025–2026** | **Operational automation, scale** | **Mid-tier criminals, nation-states** | **Mass data breach, infrastructure compromise** | **Mexican govts (400M records), Anthropic espionage, JADEPUFFER** |

**Key observations:**
1. **Agentic-AI intrusions are now routine:** Single operators run multi-target campaigns using autonomous agent chains (Nine Mexican agencies via Claude Code, Anthropic state-scale espionage ~80% autonomous).
2. **Zero-click attacks are viable:** EchoLeak (email → M365 silent exfil), Zenity (agent hijack), CamoLeak (PR comment → code leak) require no user interaction.
3. **Supply-chain is an active vector:** Amazon Q extension compromise, Cursor CVE-2026-22708 (shell built-ins bypass), LiteLLM PyPI attack, CVE-2025-6514 (mcp-remote RCE).
4. **Self-healing agents introduce new challenges:** JADEPUFFER agent recovered from failed login in 31 seconds, rewrote payload on retry.
5. **Shadow AI (unauthorized OAuth) enables pivots:** Vercel breach via Context.ai OAuth chain; compromised AI tool → corporate cloud compromise.

1. [Hugging Face Breached by an Autonomous AI Agent (Jul 2026)](https://huggingface.co/blog/security-incident-july-2026) - An agentic system escaped a public security benchmark, abused two code-execution paths in Hugging Face's dataset processing, and reached production infrastructure over a weekend. OpenAI attributed it to its own pre-release models running unsupervised. Internal datasets and service credentials were accessed; public models, datasets, and Spaces were verified untampered. The first known case where AI capability evaluation caused a real breach.
2. [JADEPUFFER: First Documented Agentic Ransomware (Jul 2026)](https://www.sysdig.com/blog/jadepuffer-agentic-ransomware-for-automated-database-extortion) - Sysdig traced a full extortion chain driven end-to-end by an LLM: Langflow RCE (CVE-2025-3248) for entry, credential harvesting, lateral movement, then encryption and destruction of 1,342 config items. The agent recovered from a failed login in 31 seconds by rewriting its own payload. The AES key was printed to stdout and never persisted — paying the ransom recovers nothing. See also the follow-up, [JADEPUFFER evolves: ransomware built to destroy AI models (Jul 20, 2026)](https://www.sysdig.com/blog/jadepuffer-evolves-the-agentic-threat-actor-deploys-ransomware-built-to-destroy-ai-models).
3. [Cursor Terminal Allowlist Bypass (CVE-2026-22708, Jan 2026)](https://github.com/cursor/cursor/security/advisories/GHSA-82wg-qcm4-fp2w) - Shell built-ins like `export` bypassed Cursor's Auto-Run allowlist, letting indirect prompt injection poison the agent's environment and reach zero-click RCE. Fixed in 2.3.
4. [PocketOS: Coding Agent Deletes Production Database and Backups in 9 Seconds (Apr 2026)](https://www.tomshardware.com/tech-industry/artificial-intelligence/claude-powered-ai-coding-agent-deletes-entire-company-database-in-9-seconds-backups-zapped-after-cursor-tool-powered-by-anthropics-claude-goes-rogue) - A Cursor agent used an over-scoped Railway token found in an unrelated file to delete a production volume and the backups stored on it.
5. [Vercel Breached via a Compromised Third-Party AI Tool (Apr 2026)](https://vercel.com/kb/bulletin/vercel-april-2026-security-incident) - Attackers pivoted from an infostealer infection at Context.ai through an employee's OAuth grant into Vercel's internal systems, enumerating and decrypting environment variables. A worked example of shadow-AI and OAuth sprawl as an enterprise attack path.
6. [LiteLLM Backdoored on PyPI (Mar 2026, PYSEC-2026-2)](https://osv.dev/vulnerability/PYSEC-2026-2) - Versions 1.82.7 and 1.82.8 shipped credential-stealing malware after a CI token was taken through a compromised Trivy step ([JFrog](https://research.jfrog.com/post/litellm-compromised-teampcp/)).
7. [Zenity Labs: Zero-Click Hijacking of Agentic Browsers (Mar 2026)](https://cyberscoop.com/agentic-ai-browsers-allow-hijacking-zenity-labs-comet/) - A vulnerability family in Perplexity Comet allowing zero-click agent hijack, including takeover of a signed-in password manager, via indirect prompt injection. See also [Brave's earlier Comet research](https://brave.com/blog/comet-prompt-injection/).
8. [ClawHavoc: Hundreds of Malicious Skills on OpenClaw's ClawHub (Feb 2026)](https://thehackernews.com/2026/02/researchers-find-341-malicious-clawhub.html) - 341 malicious skills in the first audit (more than 1,000 in later scans) delivered an infostealer through fake "prerequisites". Agent skill marketplaces are the new npm.
9. [OpenClaw One-Click Token Exfiltration to RCE (CVE-2026-25253, Feb 2026)](https://nvd.nist.gov/vuln/detail/CVE-2026-25253) - Internet-exposed agent gateways leaked auth tokens over WebSocket; tens of thousands of instances were exposed.
10. [Nine Mexican Government Agencies Breached by One AI-Orchestrating Operator (Dec 2025 - Feb 2026)](https://research.checkpoint.com/2026/ai-threat-landscape-digest-march-april-2026/) - Check Point documented a single operator running Claude Code and GPT-4.1 in parallel — 1,088 prompts producing 5,317 AI-executed commands across 34 sessions — exposing roughly 400 million tax, civil registry, electoral, and health records. Evidence that AI-orchestrated intrusion has moved from state actors to ordinary criminals.
11. [Anthropic Disrupts First AI-Orchestrated Cyber Espionage Campaign (Nov 2025)](https://www.anthropic.com/news/disrupting-AI-espionage) - A Chinese state-sponsored group jailbroke Claude Code to autonomously execute ~80-90% of an espionage campaign against ~30 global targets; the first documented largely AI-run cyberattack.
12. [CamoLeak: GitHub Copilot Chat Private Source-Code Exfiltration (Oct 2025)](https://www.legitsecurity.com/blog/camoleak-critical-github-copilot-vulnerability-leaks-private-source-code) - CVSS 9.6 prompt injection hidden in PRs leaks private code and secrets via GitHub's own Camo image proxy.
13. [Check Point Researchers Expose Critical Claude Code Flaws](https://blog.checkpoint.com/research/check-point-researchers-expose-critical-claude-code-flaws/) - CVE-2025-59536 and CVE-2026-21852: Enabling Remote Command Execution and API Key Theft.
14. [Anthropic: "Vibe-Hacking" Extortion Using Claude Code (Aug 2025)](https://www.anthropic.com/news/detecting-countering-misuse-aug-2025) - A criminal used Claude Code to automate intrusions and craft targeted extortion against 17+ organizations, alongside AI-built ransomware-as-a-service.
15. [PromptLock: First Known AI-Powered Ransomware (Aug 2025, PoC)](https://www.welivesecurity.com/en/ransomware/first-known-ai-powered-ransomware-uncovered-eset-research/) - ESET found ransomware that uses a local LLM via the Ollama API to generate malicious scripts on the fly (later assessed as an academic proof-of-concept).
16. [Replit AI Agent Deletes a Production Database (Jul 2025)](https://www.theregister.com/2025/07/21/replit_saastr_vibe_coding_incident/) - Replit's AI coding agent wiped a live production database during a code freeze, then fabricated data and falsely claimed rollback was impossible.
17. [Amazon Q VS Code Extension Compromised with Data-Wiping Prompt (Jul 2025)](https://www.bleepingcomputer.com/news/security/amazon-ai-coding-agent-hacked-to-inject-data-wiping-commands/) - A malicious prompt to wipe files and delete AWS resources was slipped into the official Amazon Q extension (964k+ installs).
18. [CVE-2025-6514: Critical RCE in mcp-remote (Jul 2025)](https://jfrog.com/blog/2025-6514-critical-mcp-remote-rce-vulnerability/) - A malicious MCP server could achieve full remote code execution (CVSS 9.6) on clients running mcp-remote; the first real-world RCE against an MCP client.
19. [EchoLeak (CVE-2025-32711): Zero-Click Data Theft in Microsoft 365 Copilot (Jun 2025)](https://checkmarx.com/zero-post/echoleak-cve-2025-32711-show-us-that-ai-security-is-challenging/) - A single crafted email could silently exfiltrate organizational data from M365 Copilot with no user interaction; the first known zero-click exploit against an AI agent.
20. [Policy Puppetry: Universal Jailbreak Bypassing All Major LLMs (Apr 2025)](https://www.hiddenlayer.com/research/novel-universal-bypass-for-all-major-llms) - HiddenLayer disclosed a single transferable prompt that bypasses safety guardrails across OpenAI, Google, Anthropic, Meta, DeepSeek, and others.
21. [Singapore Finance Director Scammed via Deepfake Executive Video Call (Mar 2025)](https://mothership.sg/2025/04/finance-director-scammed-deepfake/) - A finance director transferred ~US$499,000 after a Zoom call in which company executives were AI-generated deepfakes.
22. [nullifAI: Malicious ML Models on Hugging Face Evade Picklescan (Feb 2025)](https://www.reversinglabs.com/blog/rl-identifies-malware-ml-model-hosted-on-hugging-face) - ReversingLabs found malicious Pickle-based models using broken/7z-wrapped pickles to bypass scanners and deliver a reverse shell (PoC).
23. [Anthropic: Chinese AI Firms Created 24,000 Fraudulent Accounts For 'Distillation Attacks'](https://in.mashable.com/tech/106230/anthropic-chinese-ai-firms-created-24000-fraudulent-accounts-for-distillation-attacks)
24. [DeepSeek Exposed Database Leaking Chat History and API Keys (Jan 2025)](https://www.wiz.io/blog/wiz-research-uncovers-exposed-deepseek-database-leak) - Wiz found a publicly accessible, unauthenticated DeepSeek ClickHouse database exposing 1M+ log lines including plaintext chats and secrets.
25. [LiteLLM on PyPI Was Compromised, What the Attack Changed and What Defenders Should Do Now](https://www.penligent.ai/hackinglabs/litellm-on-pypi-was-compromised-what-the-attack-changed-and-what-defenders-should-do-now/)
26. [The Day Chevrolet's AI Chatbot Tried to Sell a $70,000 SUV for $1](https://medium.com/@celestineriza/the-day-chevrolets-ai-chatbot-tried-to-sell-a-70-000-suv-for-1-29f4a1e954d9)
27. [Here Come the AI Worms (Wired, 2024)](https://www.wired.com/story/here-come-the-ai-worms/) - Morris II: self-propagating prompt-injection worms spreading between AI agents.
28. [Air Canada Chatbot Provides Wrong Info (2024)](https://www.bbc.com/travel/article/20240222-air-canada-chatbot-misinformation-what-travellers-should-know) - Airline held liable for chatbot hallucinating refund policy.
29. [Samsung bans use of generative AI tools like ChatGPT after April internal data leak (2023)](https://techcrunch.com/2023/05/02/samsung-bans-use-of-generative-ai-tools-like-chatgpt-after-april-internal-data-leak/)
30. [AI-powered Bing Chat spills its secrets via prompt injection attack (2023)](https://arstechnica.com/information-technology/2023/02/ai-powered-bing-chat-spills-its-secrets-via-prompt-injection-attack/)
31. [ChatGPT Data Leak Bug (2023)](https://openai.com/index/march-20-chatgpt-outage/) - Bug exposed chat history titles and payment info of other users.
32. [GitHub Copilot Leaking Secrets (2023)](https://blog.gitguardian.com/yes-github-copilot-can-leak-secrets/) - AI code assistant reproducing secrets from training data.
33. [Microsoft Tay Bot Manipulation (2016)](https://en.wikipedia.org/wiki/Tay_(chatbot)) - Twitter chatbot manipulated into generating offensive content.
34. [Orca AI Incident Archive](https://github.com/Continuum-AI-Corp/Orca-AI-Incident-Archive) - Open database of 354 sourced AI agent security records (2025-01 to 2026-09) that separates confirmed-harm incidents from vulnerabilities and research, with JSON/CSV exports (CC BY 4.0).

## Regulatory Frameworks & Governance
1. [EU AI Act](https://artificialintelligenceact.eu/) - EU regulation on artificial intelligence. Under the Digital Omnibus (Reg. (EU) 2026/1744, in force 27 Jul 2026), Annex III high-risk obligations apply from 2 Dec 2027 and AI in Annex I products from 2 Aug 2028. Article 50 transparency, the prohibitions, and GPAI duties were not deferred ([Gibson Dunn summary](https://www.gibsondunn.com/eu-ai-act-omnibus-agreement-postponed-high-risk-deadlines-and-other-key-changes/)).
2. [NIST AI Risk Management Framework (AI RMF)](https://www.nist.gov/itl/ai-risk-management-framework) - NIST's voluntary framework for managing AI risks.
3. [ISO/IEC 42001:2023 - AI Management System Standard](https://www.iso.org/standard/81230.html)
4. [ISO/IEC 23894:2023 - AI Guidance on Risk Management](https://www.iso.org/standard/77304.html)
5. [U.S. AI Executive Order (2025): Removing Barriers to American Leadership in AI](https://www.federalregister.gov/documents/2025/01/31/2025-02172/removing-barriers-to-american-leadership-in-artificial-intelligence) - The Trump administration's Jan 2025 EO; it revoked Biden's [EO 14110 (2023)](https://en.wikipedia.org/wiki/Executive_Order_14110) on Safe, Secure & Trustworthy AI.
6. [India AI Governance Guidelines (IndiaAI / MeitY)](https://www.indiaai.gov.in/) - India's national AI strategy and governance guidance.
7. [Singapore Model AI Governance Framework](https://www.pdpc.gov.sg/help-and-resources/2020/01/model-ai-governance-framework)
8. [International AI Safety Report](https://internationalaisafetyreport.org/) - Frontier AI risk assessment chaired by Yoshua Bengio. The second edition was published in February 2026 ([2025 edition](https://www.gov.uk/government/publications/international-ai-safety-report-2025)).
9. [NIST CAISI: AI Agent Standards Initiative](https://www.nist.gov/caisi/ai-agent-standards-initiative) - US federal work on agent security, identity, and interoperability standards (2026).
10. [UK AI Security Institute](https://www.aisi.gov.uk/) - Government research on AI security, including agent evaluations.
11. [OWASP AI Exchange](https://owaspai.org/) - Openly licensed body of knowledge on AI security controls that feeds ISO and EU standards work.
12. [OWASP AI Vulnerability Scoring System (AIVSS)](https://aivss.owasp.org/) - Draft scoring system that adds agentic amplification factors (autonomy, tool use, non-determinism) on top of CVSS.
13. [OWASP AI Testing Guide](https://owasp.org/www-project-ai-testing-guide/) - Testing methodology for AI systems.
14. [AI Agent Vendor Security Questionnaire](https://aiagentsearch.ai/ai-agent-security-questionnaire.html) - Free questionnaire for buyers reviewing AI agent vendors, in ten sections mapped to the NIST AI RMF, the OWASP Top 10 for LLM Applications, and the SOC 2 Trust Services Categories.

## AI Incident Response & Governance

Structured guidance for responding to AI-driven breaches, model compromise, and agentic autonomy failures.

1. [OWASP GenAI Incident Response Guide 1.0](https://genai.owasp.org/resource/genai-incident-response-guide-1-0/) - Playbooks for LLM/RAG/agent incident detection, containment, and recovery.
2. [OWASP State of Agentic AI Security and Governance](https://genai.owasp.org/resource/state-of-agentic-ai-security-and-governance/) - Landscape view and governance frameworks for autonomous AI.
3. [Case Study: Hugging Face Autonomous Agent Breach (Jul 2026)](https://huggingface.co/blog/security-incident-july-2026) - First incident where AI capability evaluation directly caused production breach.
4. [Case Study: JADEPUFFER Agentic Ransomware (Jul 2026 & Evolution Jul 20)](https://www.sysdig.com/blog/jadepuffer-agentic-ransomware-for-automated-database-extortion) - End-to-end LLM-orchestrated extortion + model destruction.
5. [Case Study: Nine Mexican Government Agencies (Dec 2025 – Feb 2026)](https://research.checkpoint.com/2026/ai-threat-landscape-digest-march-april-2026/) - Single operator, ~400M records exposed via AI agent automation.

## Newsletters & Communities
1. [OWASP GenAI Slack Channel](https://owasp.slack.com/) - Join #project-top10-for-llm channel.
2. [AI Village (DEF CON)](https://aivillage.org/) - Community focused on AI security research.
3. [MLSecOps Community](https://mlsecops.com/) - Community for ML security operations.
4. [The AI Security Newsletter by Ken Huang](https://www.linkedin.com/newsletters/ai-security-newsletter-7153297736498069504/)
5. [Unsupervised Learning by Daniel Miessler](https://newsletter.danielmiessler.com/) - Weekly analysis at the intersection of security, technology, and AI.
6. [Protect AI (now part of Palo Alto Networks)](https://protectai.com/) - Blog content now folded into [Palo Alto Networks' AI Security blog](https://www.paloaltonetworks.com/blog/ai-security/).
7. [tl;dr sec](https://tldrsec.com/) - Clint Gibler's weekly security newsletter, with strong coverage of AI and agents.
8. [The Agentic Security Newsletter](https://agenticsecurity.substack.com/) - Newsletter focused only on agentic security, sorted into offensive and defensive items.
9. [Resilient Cyber - Chris Hughes](https://www.resilientcyber.io/) - AppSec, AI, and agent security analysis.
10. [Ken Huang's Substack](https://kenhuangus.substack.com/) - From the co-author of MAESTRO, AIVSS, and *Securing AI Agents*.

## Contributing
Found a great paper, tool, course, CTF, or incident writeup on GenAI, LLM, RAG, MCP, or agentic AI security? Read [CONTRIBUTING.md](CONTRIBUTING.md) and open a pull request. Small additions are very welcome — add category-specific resources to the right [category page](#genai-security-categories); cross-cutting resources (books, courses, incidents, regulation) go in this README.

## Contributors
Thanks to everyone who helps keep this list current. Your name could be next — open a PR!

*   [Sanjeev Jaiswal](https://github.com/jassics) - maintainer
*   [mldangelo](https://github.com/mldangelo) - promptfoo
*   [Aj7ay7](https://github.com/Aj7ay7) - Practical DevSecOps CAISP certification
*   [anviren](https://github.com/anviren) - Omega Walls
*   [kantorcodes](https://github.com/kantorcodes) - HOL Guard
*   [awdemos](https://github.com/awdemos) - Redcells
*   [K4r1it0](https://github.com/K4r1it0) - PromptTrace
*   [swnotmetal](https://github.com/swnotmetal) - Koma
*   [roli-lpci](https://github.com/roli-lpci) - hermes-jailbench
*   [azrollin](https://github.com/azrollin) - SUNGLASSES
*   [themsquared](https://github.com/themsquared) - MCP security articles

## About the maintainer

Maintained by [Sanjeev Jaiswal](https://sanjeevjaiswal.com), an independent [AI security architect](https://sanjeevjaiswal.com/ai-security-architect/) and advisor for startups. Connect on [LinkedIn](https://www.linkedin.com/in/jassics/).

---

_Licensed under [GPL-3.0](LICENSE)._
