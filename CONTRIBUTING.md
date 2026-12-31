# Contributing to Awesome GenAI Security

Thanks for helping build the best curated list for **GenAI**, **LLM**, **RAG**, **MCP**, and **Agentic AI security**! Contributions of all sizes are welcome.

## What belongs here

Resources that are **specific and useful** to GenAI and agentic AI security, such as:

- Papers, standards, and threat taxonomies (OWASP, MITRE, NIST, ENISA, CSA, arXiv, etc.)
- Agent frameworks, MCP tooling, and agentic-engineering references
- Security tools, scanners, guardrails, and red-teaming tooling
- Books, videos, talks, courses, and certifications
- CTFs, labs, and intentionally vulnerable LLM/agent apps
- Real-world attacks, breaches, and incidents
- Governance, regulation, and compliance material

Please keep it **high quality and relevant** — this is a curated list, not a link dump.

## How to add a resource

1. Fork the repo and create a branch.
2. Figure out where it belongs:
   - **Category-specific** (LLM jailbreaks/tools, RAG poisoning, MCP attacks, agent/agentic frameworks, multi-agent/identity, harness/loop-engineering) → add it to the matching category page (`llm-security.md`, `rag-security.md`, `mcp-security.md`, `agents-agentic-ai.md`, `multi-agent-identity.md`, `ai-harness-loop-engineering.md`).
   - **Cross-cutting** (books, videos, general courses, certs, regulation, newsletters, or a real-world incident) → add it to the relevant section of `README.md`.
3. Match the existing numbered-list format:

   ```markdown
   N. [Resource Title](https://link) - One concise sentence on what it is and why it's useful.
   ```

   A description is optional for self-explanatory entries (books, courses), but encouraged for tools, papers, and blogs.
4. Prefer the primary/original source. Avoid affiliate or tracking links.
5. Check that your link works and isn't already listed elsewhere (README or any category page).
6. If you add a new section or category page, add it to the **Table of Contents** (README) or the category-index table.
7. Open a pull request describing what you added and why it's valuable.

## Style guidelines

- One resource per list item, numbered, with an optional short description after a hyphen.
- Be neutral and factual; avoid marketing language.
- Keep to the existing section structure; propose a new section in your PR if needed.
- Add yourself to the **Contributors** section — you earned it.

## Quality bar

- **Primary sources first.** Link the standard, paper, advisory, or CVE/OSV record, not a summary of it.
- **Label vendor content** with "(vendor)", and drafts or betas with "(draft)" or "(beta)".
- **Incidents:** include the month and year, one line on the lesson, and a primary source where one exists. If reports disagree on figures (downloads, exposed hosts), give a range instead of the largest number.
- **Verify papers.** For arXiv links, check that the ID resolves to the title you wrote.
- **No AI-generated summaries passed off as sources**, and no link shorteners.
- Links are checked on every pull request and weekly by the [link-check workflow](.github/workflows/link-check.yml). Fix or replace any link it reports as broken.

## Reporting issues

Broken link, outdated resource, or a suggestion? Open an [issue](https://github.com/jassics/awesome-genai-security/issues).

By contributing, you agree that your contributions are licensed under the repository's [GPL-3.0 License](LICENSE).
