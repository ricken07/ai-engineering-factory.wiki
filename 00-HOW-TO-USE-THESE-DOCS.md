# How to Use AIEF Documentation

This guide helps you navigate the 35 reference documents efficiently based on your role and current task.

## The Documentation Philosophy

AIEF's documentation is organized by **task and audience**, not by file number. The file numbers (00–35) reflect historical development order and are kept for stable references. Use them only if directly linked or cited.

**Your entry point is always one of these:**
1. The **README** for the 30-second pitch and quick start
2. The **INDEX.md** for organized navigation by use case
3. This document for guidance on how to navigate

## Three Ways to Find What You Need

### 1. By Role (Start Here)

**I am a…**

- **Developer using AIEF**
  - Start: [First Steps](https://github.com/ricken07/ai-engineering-factory/wiki/23-first-steps)
  - Then: [Task Lifecycle](https://github.com/ricken07/ai-engineering-factory/wiki/11-lifecycle)
  - If needed: [Execution Log](https://github.com/ricken07/ai-engineering-factory/wiki/26-task-execution-log) to debug

- **Project lead setting up AIEF**
  - Start: [Installation Guide](https://github.com/ricken07/ai-engineering-factory/wiki/22-project-installation-guide)
  - Then: [Project Adoption](https://github.com/ricken07/ai-engineering-factory/wiki/08-project-adoption)
  - Then: [Agent Permissions](https://github.com/ricken07/ai-engineering-factory/wiki/25-agent-permissions)

- **Operator managing AIEF at scale**
  - Start: [Runtime Model](https://github.com/ricken07/ai-engineering-factory/wiki/04-runtime-model)
  - Then: [Workspace & Git Safety](https://github.com/ricken07/ai-engineering-factory/wiki/18-workspace-git-safety)
  - Then: [Runtime Observability](https://github.com/ricken07/ai-engineering-factory/wiki/32-runtime-observability)
  - Then: [Evaluation Harness](https://github.com/ricken07/ai-engineering-factory/wiki/33-evaluation-harness)

- **Governance/Security lead**
  - Start: [Policy Resolution](https://github.com/ricken07/ai-engineering-factory/wiki/05-policy-resolution)
  - Then: [Security Baseline](https://github.com/ricken07/ai-engineering-factory/wiki/10-security)
  - Then: [Dynamic Policy Re-evaluation](https://github.com/ricken07/ai-engineering-factory/wiki/20-dynamic-policy-reevaluation)

- **Knowledge architect at an organization**
  - Start: [Organization Engineering Context](https://github.com/ricken07/ai-engineering-factory/wiki/16-organization-engineering-context)
  - Then: [Organization Knowledge Catalog](https://github.com/ricken07/ai-engineering-factory/wiki/24-organization-knowledge-catalog)
  - Then: [Effective Engineering Context Resolver](https://github.com/ricken07/ai-engineering-factory/wiki/21-effective-engineering-context)

- **Profile or adapter developer**
  - Start: [Extension Model](https://github.com/ricken07/ai-engineering-factory/wiki/07-extension-model)
  - Then: [Agent Adapters & MCP](https://github.com/ricken07/ai-engineering-factory/wiki/13-agent-adapters-and-mcp) for adapters, OR [Profile Runtime](https://github.com/ricken07/ai-engineering-factory/wiki/15-profile-runtime) for profiles
  - Then: [Evaluation Harness](https://github.com/ricken07/ai-engineering-factory/wiki/33-evaluation-harness)

### 2. By Task (What are you trying to do?)

**I need to…**

| Task | Start Here | Then Read |
|------|-----------|-----------|
| Understand what AIEF is | [Principles](https://github.com/ricken07/ai-engineering-factory/wiki/01-principles) | [Reference Architecture](https://github.com/ricken07/ai-engineering-factory/wiki/00-factory-reference-architecture) |
| Install AIEF in a project | [Installation Guide](https://github.com/ricken07/ai-engineering-factory/wiki/22-project-installation-guide) | [Project Adoption](https://github.com/ricken07/ai-engineering-factory/wiki/08-project-adoption) |
| Run my first command | [First Steps](https://github.com/ricken07/ai-engineering-factory/wiki/23-first-steps) | [Task Lifecycle](https://github.com/ricken07/ai-engineering-factory/wiki/11-lifecycle) |
| Debug a failed execution | [Execution Log](https://github.com/ricken07/ai-engineering-factory/wiki/26-task-execution-log) | [Runtime Observability](https://github.com/ricken07/ai-engineering-factory/wiki/32-runtime-observability) |
| Define organization practices | [Org Engineering Context](https://github.com/ricken07/ai-engineering-factory/wiki/16-organization-engineering-context) | [Org Knowledge Catalog](https://github.com/ricken07/ai-engineering-factory/wiki/24-organization-knowledge-catalog) |
| Set up governance rules | [Policy Resolution](https://github.com/ricken07/ai-engineering-factory/wiki/05-policy-resolution) | [Dynamic Policy Re-evaluation](https://github.com/ricken07/ai-engineering-factory/wiki/20-dynamic-policy-reevaluation) |
| Understand how context loads | [Context & Knowledge Lifecycle](https://github.com/ricken07/ai-engineering-factory/wiki/06-context-and-memory) | [Effective Context Resolver](https://github.com/ricken07/ai-engineering-factory/wiki/21-effective-engineering-context) |
| Set up GitLab integration | [GitLab Issues & Board](https://github.com/ricken07/ai-engineering-factory/wiki/28-gitlab-issues-and-board) | [Task Tracking & Provider Runtime](https://github.com/ricken07/ai-engineering-factory/wiki/17-task-tracking-provider-runtime) |
| Build a new Profile | [Extension Model](https://github.com/ricken07/ai-engineering-factory/wiki/07-extension-model) | [Profile Runtime](https://github.com/ricken07/ai-engineering-factory/wiki/15-profile-runtime) |
| Build a new Adapter | [Extension Model](https://github.com/ricken07/ai-engineering-factory/wiki/07-extension-model) | [Agent Adapters & MCP](https://github.com/ricken07/ai-engineering-factory/wiki/13-agent-adapters-and-mcp) |
| Ensure Git safety | [Workspace & Git Safety](https://github.com/ricken07/ai-engineering-factory/wiki/18-workspace-git-safety) | [Idempotence & Leases](https://github.com/ricken07/ai-engineering-factory/wiki/19-idempotence-execution-leases) |
| Understand execution leases | [Idempotence & Leases](https://github.com/ricken07/ai-engineering-factory/wiki/19-idempotence-execution-leases) | [Runtime Model](https://github.com/ricken07/ai-engineering-factory/wiki/04-runtime-model) |
| Import a documentation backlog | [Backlog Import Runtime](https://github.com/ricken07/ai-engineering-factory/wiki/30-backlog-import-runtime) | [Task Tracking & Provider](https://github.com/ricken07/ai-engineering-factory/wiki/17-task-tracking-provider-runtime) |
| Test AIEF or an adapter | [Evaluation Harness](https://github.com/ricken07/ai-engineering-factory/wiki/33-evaluation-harness) | [Runtime Conformance](https://github.com/ricken07/ai-engineering-factory/wiki/33-evaluation-harness) |
| Understand task dependencies | [Task Ordering & Readiness](https://github.com/ricken07/ai-engineering-factory/wiki/31-task-ordering-and-readiness) | [Task Lifecycle](https://github.com/ricken07/ai-engineering-factory/wiki/11-lifecycle) |
| Approve a gate | [Human Approval](https://github.com/ricken07/ai-engineering-factory/wiki/34-human-approval) | [Dynamic Policy Re-evaluation](https://github.com/ricken07/ai-engineering-factory/wiki/20-dynamic-policy-reevaluation) |
| Know what an action runs and where a human decides | [Workflow Execution Processes](https://github.com/ricken07/ai-engineering-factory/wiki/35-workflow-execution-processes) | [Task Lifecycle](https://github.com/ricken07/ai-engineering-factory/wiki/11-lifecycle) |
| Look up a term | [Glossary](https://github.com/ricken07/ai-engineering-factory/wiki/12-glossary) | (Usually enough) |

### 3. By Category (Browse the organized topics)

See [INDEX.md](https://github.com/ricken07/ai-engineering-factory/wiki/INDEX) for the full categorized list:

- **Getting Started** — Installation, first command, permissions
- **Concepts & Architecture** — Principles, conceptual model, architecture
- **Workflows & Execution** — Runtime model, task lifecycle, execution log
- **Governance & Policies** — Policy resolution, risk, approval gates
- **Context & Knowledge** — Knowledge lifecycle, organization practices
- **Integrations & Extensions** — Profiles, adapters, GitLab, backlog import
- **Workspace & Safety** — Git safety, idempotence, leases
- **Operations & Troubleshooting** — Observability, evidence chain, harness

---

## Document Sections (What to Expect)

Most AIEF documents follow this structure:

1. **Purpose** — Why this document exists, what problem it solves
2. **Concept diagram or visual** — How the pieces fit together
3. **Core sections** — The main content, divided by topic
4. **Examples** — Concrete code or configuration examples
5. **Cross-references** — Links to related documents

Each document is self-contained but linked to related ones. You don't need to read sequentially.

---

## Common Questions

**Q: I see document numbers like 05-policy-resolution.md. Should I read them in order?**

A: No. The numbers reflect historical development. Use [INDEX.md](https://github.com/ricken07/ai-engineering-factory/wiki/INDEX) or the task-based table above to find what you need.

**Q: Some documents are in French, some in English. Should I worry?**

A: No. Choose the language you prefer; both are equally authoritative and complete. The Factory doesn't distinguish.

**Q: I found the README mentions docs I haven't read yet. Do I need to read all the background?**

A: No. Use the role-based and task-based sections above to pick *only* what's relevant to you right now. You can explore deeper later.

**Q: Is there a step-by-step tutorial for the whole thing?**

A: Not a single tutorial, but the **[Getting Started](https://github.com/ricken07/ai-engineering-factory/wiki/INDEX#getting-started)** section + **[First Steps](https://github.com/ricken07/ai-engineering-factory/wiki/23-first-steps)** walk you through the basics. Then explore by task.

**Q: Where are the examples and templates?**

A: Look in `templates/` (project and organization scaffolds) and `examples/` (reference projects and scenarios). Documentation points to them when relevant.

**Q: I'm stuck. Where do I ask for help?**

A: See **CONTRIBUTING.md** for how to report issues or ask questions.

---

## Navigation Shortcut

```
README
  ↓
This guide (00-HOW-TO-USE-THESE-DOCS.md)
  ↓
Choose your path:
  ├─ By role? → Use the "Three Ways" section above
  ├─ By task? → Use the task table above
  └─ Browse? → Go to INDEX.md
```

---

## Feedback on Documentation

If you found documentation confusing, unclear, or missing:

1. Open an issue with the document name and what was confusing
2. Suggest where the information should live instead
3. Offer to help improve it

See **CONTRIBUTING.md** for guidelines.

---

**Welcome to AIEF. Start with the path that matches your role.** You'll find everything you need from there.
