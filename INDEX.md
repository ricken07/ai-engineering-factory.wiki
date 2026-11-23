# AI Engineering Factory — Documentation Index

This is the authoritative documentation structure for AIEF. Use this index to navigate by task, not by file number. The README points to key entry points; detailed references and advanced topics live here.

## Quick Navigation by Use Case

- **I'm new to AIEF** → Start with [Getting Started](#getting-started)
- **I'm setting up a project** → See [Setup & Installation](#setup--installation)
- **I'm configuring governance** → Go to [Governance & Policies](#governance--policies)
- **I need to understand how it works** → Read [Concepts & Architecture](#concepts--architecture)
- **I'm running a workflow** → See [Workflows & Execution](#workflows--execution)
- **I'm setting up an organization** → Check [Organization Knowledge](#organization-knowledge)
- **I'm integrating with external systems** → See [Integrations & Extensions](#integrations--extensions)
- **I'm troubleshooting or observing** → Go to [Operations & Troubleshooting](#operations--troubleshooting)
- **I need a term explained** → Use [Reference](#reference)

---

## Getting Started

**For developers and project leads just starting with AIEF.**

| Document | Purpose | Audience |
|----------|---------|----------|
| [22 — Installation Guide](https://github.com/ricken07/ai-engineering-factory/wiki/22-project-installation-guide) | Step-by-step Factory installation in a project | Operators, project leads |
| [23 — First Steps](https://github.com/ricken07/ai-engineering-factory/wiki/23-first-steps) | Your first native command and workflow execution | Developers |
| [25 — Agent Permissions](https://github.com/ricken07/ai-engineering-factory/wiki/25-agent-permissions) | Permission model, native permission templates, classification | Operators, security |
| [27 — Codex Usage](https://github.com/ricken07/ai-engineering-factory/wiki/27-codex-usage) | Complete journey from setup to execution with Codex | Codex users, operators |

**What you'll learn:**
- How to install AIEF in a project (one-time per machine)
- How to initialize a project with Factory templates
- How to invoke your first `/analyze` or `$implement` command
- How permissions work between Factory, agent and OS

---

## Concepts & Architecture

**Foundational understanding of how AIEF is designed.**

| Document | Purpose | Audience |
|----------|---------|----------|
| [00 — Reference Architecture](https://github.com/ricken07/ai-engineering-factory/wiki/00-factory-reference-architecture) | Product purpose, responsibility model, how AIEF industrializes coding agents | Decision-makers, architects |
| [01 — Principles](https://github.com/ricken07/ai-engineering-factory/wiki/01-principles) | 14 core design principles (P01–P14): agent-agnostic, tech-agnostic, human accountability, traceability | All |
| [02 — Conceptual Model](https://github.com/ricken07/ai-engineering-factory/wiki/02-conceptual-model) | Visual hierarchy: Factory → Project → Workspace → Task → Execution. Concept definitions. | Architects, implementers |
| [03 — Architecture](https://github.com/ricken07/ai-engineering-factory/wiki/03-architecture) | Layering (Core → Profiles → Organization → Integrations → Adapters). Dependency rules. Filesystem layout. | Architects, developers |
| [04 — Runtime Model](https://github.com/ricken07/ai-engineering-factory/wiki/04-runtime-model) | How the agent boots, discovers project config, loads context, resolves policies, executes workflow | Operators, developers |
| [12 — Glossary](https://github.com/ricken07/ai-engineering-factory/wiki/12-glossary) | Quick reference: definitions of all core terms | All |

**What you'll learn:**
- AIEF's place in the engineering pipeline
- Why AIEF doesn't replace Claude Code, it enables it
- The roles of Core, Profiles, Organization Catalog, Integrations, Adapters
- How a project boots and discovers its configuration

---

## Setup & Installation

**Configure a project, install adapters, set environment variables.**

| Document | Purpose | Audience |
|----------|---------|----------|
| [22 — Installation Guide](https://github.com/ricken07/ai-engineering-factory/wiki/22-project-installation-guide) | Clone Factory, install CLI, set `AI_FACTORY_HOME`, install adapter, init project | Operators, project leads |
| [08 — Project Adoption](https://github.com/ricken07/ai-engineering-factory/wiki/08-project-adoption) | Organizing a project to work with AIEF: context locations, profiles, integrations, repository structure | Project leads |
| [25 — Agent Permissions](https://github.com/ricken07/ai-engineering-factory/wiki/25-agent-permissions) | Permission templates for Claude Code, Codex; three-layer intersection: Factory policy + native + OS sandbox | Operators, security |

**Cross-reference:**
- See [Governance & Policies](#governance--policies) for `.ai/project.yaml` policy configuration
- See [Integrations & Extensions](#integrations--extensions) for integration and provider setup

---

## Workflows & Execution

**Understanding and running the Factory execution model.**

| Document | Purpose | Audience |
|----------|---------|----------|
| [04 — Runtime Model](https://github.com/ricken07/ai-engineering-factory/wiki/04-runtime-model) | Bootstrap sequence, runtime state, universal intake, executable commands | Operators, developers |
| [11 — Task Lifecycle](https://github.com/ricken07/ai-engineering-factory/wiki/11-lifecycle) | Complete task journey: understand → context → impact → risk → plan → implement → validate → review → trace → submit | Developers, process owners |
| [14 — Universal Runtime](https://github.com/ricken07/ai-engineering-factory/wiki/14-universal-runtime) | Runtime as coordination layer (not coding agent). Request pipeline, workflow compilation, artifact validation, gates | Architects, adapter developers |
| [23 — First Steps](https://github.com/ricken07/ai-engineering-factory/wiki/23-first-steps) | Native commands vs. natural language. Command resolution. Execution receipt. Task log queries. | Developers |
| [26 — Task Execution Log](https://github.com/ricken07/ai-engineering-factory/wiki/26-task-execution-log) | Local append-only journal (events.jsonl) for every task. Event structure, querying, observability. | Operators, debuggers |
| [31 — Task Ordering & Readiness](https://github.com/ricken07/ai-engineering-factory/wiki/31-task-ordering-and-readiness) | Declaring dependencies between tasks. Runtime derives order and availability from state. | Operators, workflow designers |

**What you'll learn:**
- What happens when you run `/implement TASK-123`
- How context loads progressively
- What the execution receipt means
- How to query the task log for debugging
- How to express task dependencies and readiness

---

## Governance & Policies

**Risk, autonomy, approval gates, policy resolution.**

| Document | Purpose | Audience |
|----------|---------|----------|
| [05 — Policy Resolution](https://github.com/ricken07/ai-engineering-factory/wiki/05-policy-resolution) | Multi-layer policies (Factory → Profile → Project → Repository → Task). Resolution algorithm. Risk and autonomy escalation. | Governance, architects |
| [09 — Governance & Versioning](https://github.com/ricken07/ai-engineering-factory/wiki/09-governance) | Semantic versioning, the published Git tag as the organization's single reference, release process, review requirements for schema/policy/workflow changes, compatibility checks, ownership model | Governance, release managers |
| [10 — Security Baseline](https://github.com/ricken07/ai-engineering-factory/wiki/10-security) | Security principles, least privilege, no secrets in prompts, destructive operations, critical changes, permission templates | Security, operators |
| [20 — Dynamic Policy Re-evaluation](https://github.com/ricken07/ai-engineering-factory/wiki/20-dynamic-policy-reevaluation) | Policies re-evaluated after impact analysis and planning. Monotonic risk/scope. Escalation audit trail. | Governance, operators |
| [34 — Human Approval](https://github.com/ricken07/ai-engineering-factory/wiki/34-human-approval) | Approving gates with `/approve` in the agent session (harness hook) or in a terminal; decisions on review findings (`/waive`); every approval must be `OBSERVED`; coding agent harness permission rules. | Developers, governance, operators |
| [35 — Workflow Execution Processes](https://github.com/ricken07/ai-engineering-factory/wiki/35-workflow-execution-processes) | Nominal execution of each base action (`/implement`, `/fix`, `/refactor`, `/test`, `/document`, `/review`, `/analyze`, `/promote`): phases, gates by risk, interaction diagrams across AIEF, the coding agent and its harness. | Developers, operators, adapter developers |

**What you'll learn:**
- How to declare policies at Factory, project, repository or task level
- How policies combine and escalate (highest risk wins, lowest autonomy wins)
- What "gates" are and when they block actions
- How to trace governance decisions with PolicyDecision artifacts

---

## Context & Knowledge

**Managing project knowledge, organization practices, and effective context.**

| Document | Purpose | Audience |
|----------|---------|----------|
| [06 — Context & Knowledge Lifecycle](https://github.com/ricken07/ai-engineering-factory/wiki/06-context-and-memory) | Four tiers: Session (agent runtime) → Task runtime → Project memory (versioned) → Context (authoritative). Ownership and lifetime. | Architects, knowledge managers |
| [16 — Organization Engineering Context](https://github.com/ricken07/ai-engineering-factory/wiki/16-organization-engineering-context) | What organization practices are, practice contract (YAML + Markdown), binding to profiles, inheritance, override | Knowledge architects |
| [21 — Effective Engineering Context Resolver](https://github.com/ricken07/ai-engineering-factory/wiki/21-effective-engineering-context) | How context resolves per repository/Skill: mandatory practices + project catalogs + profiles + repo + task constraints | Architects, skill developers |
| [24 — Organization Knowledge Catalog](https://github.com/ricken07/ai-engineering-factory/wiki/24-organization-knowledge-catalog) | Versioned, governed knowledge: repository guidelines, catalog structure, Practice manifests, OrganizationCatalog, profile management | Organization, knowledge managers |

**What you'll learn:**
- Difference between session, task, project and durable knowledge
- How to capitalize organization practices once and distribute to projects
- How progressive context loading works
- How profiles compose and override practices

---

## Integrations & Extensions

**Extending AIEF with profiles, integrations, and adapters.**

| Document | Purpose | Audience |
|----------|---------|----------|
| [07 — Extension Model](https://github.com/ricken07/ai-engineering-factory/wiki/07-extension-model) | Three mechanisms: Profiles (reusable tech/practice), Integrations (abstract capabilities), Adapters (agent-runtime mapping) | Architects, extenders |
| [13 — Agent Adapters & MCP](https://github.com/ricken07/ai-engineering-factory/wiki/13-agent-adapters-and-mcp) | What adapters do, MCP binding, governance sources, installation flow, adapter responsibility vs. Factory responsibility | Adapter developers |
| [15 — Profile-driven Validation Runtime](https://github.com/ricken07/ai-engineering-factory/wiki/15-profile-runtime) | How Skill validate-change discovers commands, executes safely (shell: false), resolves profiles | Profile developers, operators |
| [17 — Task Tracking & Provider Resolution](https://github.com/ricken07/ai-engineering-factory/wiki/17-task-tracking-provider-runtime) | Task traceability: local vs. external provider. Tracking policy, provider resolution, idempotent operations. | Operators, integrations |
| [28 — GitLab Issues & Issue Board](https://github.com/ricken07/ai-engineering-factory/wiki/28-gitlab-issues-and-board) | Using GitLab as task-provider. MCP mapping, core operations (get, search, create, comment, link), workflow labels | Operators, GitLab users |
| [30 — Backlog Import Runtime](https://github.com/ricken07/ai-engineering-factory/wiki/30-backlog-import-runtime) | Convert documentation into tracker tickets. Preview before creation, approval gates, reuses Task Tracking contracts | Operators, backlog managers |

**What you'll learn:**
- How to write a Profile for a new technology stack
- How to map an external capability (e.g., GitLab issues) via Integration
- How to extend AIEF's validator for your tech stack
- How to import a documentation backlog into your task tracker

---

## Workspace & Safety

**Git safety, idempotence, execution ownership.**

| Document | Purpose | Audience |
|----------|---------|----------|
| [18 — Workspace & Git Safety](https://github.com/ricken07/ai-engineering-factory/wiki/18-workspace-git-safety) | Safety boundary, canonical Project State Store, WorkspaceBinding, worktree/check-out strategies, drift handling and governed integration (before-merge). | Operators, developers |
| [19 — Idempotence & Execution Leases](https://github.com/ricken07/ai-engineering-factory/wiki/19-idempotence-execution-leases) | Execution-scoped ownership across worktrees/agents, replay-safe operation IDs and handoff. | Operators, adapter developers |

**What you'll learn:**
- How AIEF prevents unwanted Git state changes
- How execution leases work to prevent concurrent writes
- How to safely resume an execution in a different agent session

---

## Operations & Troubleshooting

**Observability, validation, testing, debugging.**

| Document | Purpose | Audience |
|----------|---------|----------|
| [26 — Task Execution Log](https://github.com/ricken07/ai-engineering-factory/wiki/26-task-execution-log) | Query and inspect the local task journal (events.jsonl) | Operators, debuggers |
| [29 — Evidence Chain & Validation Replay](https://github.com/ricken07/ai-engineering-factory/wiki/29-evidence-chain-and-replay) | Acceptance criteria, revision-bound validation, trusted review identity, bounded rework, human decisions on review findings and fingerprinted EvidenceBundle. | Developers, reviewers |
| [32 — Runtime Observability](https://github.com/ricken07/ai-engineering-factory/wiki/32-runtime-observability) | Structured events and monotonic timing with explicit availability and redaction. | Operators, debuggers |
| [33 — Evaluation Harness](https://github.com/ricken07/ai-engineering-factory/wiki/33-evaluation-harness) | Conformance levels, experimental conditions L0–L3, the launcher of experimental units and reproducibility metadata. | Developers, QA |

**What you'll learn:**
- How to debug a failed task
- How to query execution logs for audit
- How to validate your adapter conforms to Factory contracts
- How to capture and replay evidence for reviews

---

## Reference

**Quick lookups and term definitions.**

| Document | Purpose | Audience |
|----------|---------|----------|
| [12 — Glossary](https://github.com/ricken07/ai-engineering-factory/wiki/12-glossary) | Definitions of Core, Profile, Integration, Adapter, Task, Workflow, Skill, Policy, Standard, Gate, Execution, Artifact, Handoff, Workspace, Project memory | All |

---

## Document Organization by File Number

| Range | Category | Purpose |
|-------|----------|---------|
| 00–03 | Foundational | Reference architecture, principles, conceptual model, architecture |
| 04–06 | Runtime & execution | Runtime model, policy resolution, context & memory |
| 07–12 | Core concepts | Extension model, project adoption, governance, security, lifecycle, glossary |
| 13–21 | Runtime layers | Adapters, universal runtime, profiles, context resolution |
| 22–27 | Getting started | Installation, first steps, permissions, Codex usage, tracking, execution log |
| 28–33 | Operations | GitLab, backlog import, evidence chain, observability, evaluation harness, readiness |

---

## Cross-Reference Guide

**Need to understand a specific topic? Start here.**

| Topic | Primary | Secondary |
|-------|---------|-----------|
| **Permissions** | [25 — Agent Permissions](https://github.com/ricken07/ai-engineering-factory/wiki/25-agent-permissions) | [10 — Security Baseline](https://github.com/ricken07/ai-engineering-factory/wiki/10-security), [04 — Runtime Model](https://github.com/ricken07/ai-engineering-factory/wiki/04-runtime-model) |
| **Policy and Risk** | [05 — Policy Resolution](https://github.com/ricken07/ai-engineering-factory/wiki/05-policy-resolution) | [20 — Dynamic Policy Re-evaluation](https://github.com/ricken07/ai-engineering-factory/wiki/20-dynamic-policy-reevaluation), [34 — Human Approval](https://github.com/ricken07/ai-engineering-factory/wiki/34-human-approval), [09 — Governance](https://github.com/ricken07/ai-engineering-factory/wiki/09-governance) |
| **Organization Practices** | [16 — Org Engineering Context](https://github.com/ricken07/ai-engineering-factory/wiki/16-organization-engineering-context) | [24 — Organization Knowledge Catalog](https://github.com/ricken07/ai-engineering-factory/wiki/24-organization-knowledge-catalog), [21 — Effective Context](https://github.com/ricken07/ai-engineering-factory/wiki/21-effective-engineering-context) |
| **Context Loading** | [06 — Context & Knowledge Lifecycle](https://github.com/ricken07/ai-engineering-factory/wiki/06-context-and-memory) | [21 — Effective Context](https://github.com/ricken07/ai-engineering-factory/wiki/21-effective-engineering-context) |
| **Task Execution** | [11 — Task Lifecycle](https://github.com/ricken07/ai-engineering-factory/wiki/11-lifecycle) | [04 — Runtime Model](https://github.com/ricken07/ai-engineering-factory/wiki/04-runtime-model), [26 — Execution Log](https://github.com/ricken07/ai-engineering-factory/wiki/26-task-execution-log) |
| **External Integrations** | [17 — Task Tracking & Provider](https://github.com/ricken07/ai-engineering-factory/wiki/17-task-tracking-provider-runtime) | [28 — GitLab](https://github.com/ricken07/ai-engineering-factory/wiki/28-gitlab-issues-and-board), [30 — Backlog Import](https://github.com/ricken07/ai-engineering-factory/wiki/30-backlog-import-runtime) |
| **Profile Development** | [15 — Profile Runtime](https://github.com/ricken07/ai-engineering-factory/wiki/15-profile-runtime) | [07 — Extension Model](https://github.com/ricken07/ai-engineering-factory/wiki/07-extension-model) |
| **Adapter Development** | [13 — Agent Adapters & MCP](https://github.com/ricken07/ai-engineering-factory/wiki/13-agent-adapters-and-mcp) | [04 — Runtime Model](https://github.com/ricken07/ai-engineering-factory/wiki/04-runtime-model), [14 — Universal Runtime](https://github.com/ricken07/ai-engineering-factory/wiki/14-universal-runtime) |
| **Git Safety** | [18 — Workspace & Git Safety](https://github.com/ricken07/ai-engineering-factory/wiki/18-workspace-git-safety) | [19 — Idempotence & Leases](https://github.com/ricken07/ai-engineering-factory/wiki/19-idempotence-execution-leases) |
| **Debugging** | [26 — Execution Log](https://github.com/ricken07/ai-engineering-factory/wiki/26-task-execution-log) | [32 — Runtime Observability](https://github.com/ricken07/ai-engineering-factory/wiki/32-runtime-observability) |

---

## Language Note

This project uses French and English interchangeably. Documents are marked:
- 🇬🇧 English
- 🇫🇷 French

Both are equally authoritative. Choose the language you prefer.

---

## How the Documentation Fits with README

The **README** provides:
- Product overview and positioning
- Why AIEF exists
- Quick start (steps 1–6)
- What AIEF standardizes
- Supported agents and profiles
- Pointer to key documentation

This **INDEX** provides:
- Organized navigation by task and use case
- All 36 reference documents
- Cross-references between related docs
- Where to start based on your role

Use the **README** as your entry point. Use this **INDEX** to navigate the detailed documentation by topic.

---

**Last updated:** 2025-09-03 | **AIEF version:** 1.15.0+
