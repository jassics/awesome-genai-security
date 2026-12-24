← [Back to main list](README.md)

# RAG Security

Retrieval pipeline risk: vector-DB access control, embedding/index poisoning, and permission bleed through retrieved context.

## Table of Contents
- [Papers & Articles](#papers--articles)
- [Tools](#tools)
- [Attacks & Incidents](#attacks--incidents)
- [Practice](#practice)

## Papers & Articles
1. [Riding the RAG Trail: Access, Permissions and Context](https://www.lasso.security/blog/riding-the-rag-trail-access-permissions-and-context)
2. [Securing Risks with RAG Architectures](https://ironcorelabs.com/security-risks-rag/)
3. [Mitigating Security Risks in Retrieval Augmented Generation (RAG)](https://cloudsecurityalliance.org/blog/2023/11/22/mitigating-security-risks-in-retrieval-augmented-generation-rag-llm-applications)
4. [RAG: The Essential Guide](https://www.nightfall.ai/ai-security-101/retrieval-augmented-generation-rag)
5. [RAG Explained: Retrieval Augmented Generation in AI (video)](https://youtu.be/97OwDxvWie8)
6. [PoisonedRAG: Knowledge Corruption Attacks to RAG (Zou et al., 2024)](https://arxiv.org/abs/2402.07867) - Shows how a few poisoned documents in the knowledge base can steer the LLM toward attacker-chosen answers.
7. [MMA-SafetyBench: Multimodal Agent Safety Evaluation (Wang et al., 2026)](https://arxiv.org/abs/2610.19384) - 1,083 adversarial trajectories showing visual semantic hijacking of GUI-grounded agents; up to 88% success rate. Relevant for RAG systems serving multimodal content (images, diagrams, tables in retrieved documents).

## Tools
1. [Vectra AI](https://github.com/deepset-ai/haystack) via [Haystack](https://haystack.deepset.ai/) - Open-source RAG framework with document-level access-control support to prevent permission bleed through retrieval.
2. [LlamaFirewall](https://github.com/meta-llama/PurpleLlama/tree/main/LlamaFirewall) - Meta's guardrail framework including a `PromptGuard` scanner usable to sanitize retrieved/injected context before it reaches the LLM.
3. [Vigil](https://github.com/deadbits/vigil-llm) - Also detects injection payloads embedded in retrieved documents, not just direct prompts.
4. [Sophon MCP (`sophon-mcp`)](https://github.com/Sophon-LLC/sophon-mcp) - Read-only, zero-dependency MIT MCP server and 25-fixture diagnostic suite for auditing PDFs offline before RAG ingestion to detect text left underneath visual black-box redactions, hidden annotations, and residual `/Info` or XMP metadata that would otherwise leak into vector stores.

Most other RAG defenses today are standard data-access-control practice (vector-DB IAM, row-level security) plus the [LLM Security guardrails/tools](llm-security.md#tools) applied to retrieved context. Contributions welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

## Attacks & Incidents
1. [EchoLeak (CVE-2025-32711): Zero-Click Data Theft in Microsoft 365 Copilot (Jun 2025)](https://checkmarx.com/zero-post/echoleak-cve-2025-32711-show-us-that-ai-security-is-challenging/) - A single crafted email silently exfiltrated organizational data via Copilot's retrieval/grounding pipeline with no user interaction.

See also [GenAI Security Attacks, Breaches & Incidents](README.md#genai-security-attacks-breaches--incidents) for the full cross-category incident timeline.

## Practice
1. [PromptTrace](https://prompttrace.airedlab.com) - Free hands-on labs including a RAG-poisoning gauntlet against real LLMs.
