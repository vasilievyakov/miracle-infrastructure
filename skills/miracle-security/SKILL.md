---
name: miracle-security
description: |
  Security review with two modes: (1) code review — 5 parallel agents scan for OWASP Top 10,
  secrets leaks, auth issues, dependency risks, logic flaws; (2) enterprise assessment — 4 agents
  evaluate product through CISO lens (data handling, access control, compliance, resilience).
  Threat model calibration adjusts severity to deployment context.
  Use when: (1) Before deploy — security audit, (2) Enterprise sales — readiness assessment,
  (3) New project — baseline security posture, (4) After major changes — regression check.
  Triggers: "/security review", "/security assess", "/security", "security check".
---

# Miracle Security — Security Review & Enterprise Assessment

Two security review modes: code review (5 parallel auditor agents) and enterprise assessment (4 parallel evaluator agents). Architecture follows the `/directors` pattern.

## Triggers

- `/security review` — code review of the current project
- `/security assess` — enterprise assessment
- `/security` (no argument) — ask which mode is needed
- `security check`

## Mode Selection

If the user invoked `/security` without specifying a mode — ask:
- **review** — scan code for vulnerabilities (OWASP, secrets, auth, dependencies, logic)
- **assess** — evaluate enterprise readiness of the product (data handling, access control, compliance, resilience)

---

## Mode 1: Code Review

### Step 1: Identify the project stack

Use Glob to find stack markers:
- `package.json` / `package-lock.json` / `yarn.lock` → Node.js
- `requirements.txt` / `pyproject.toml` / `Pipfile` → Python
- `go.mod` → Go
- `Cargo.toml` → Rust
- `*.csproj` → .NET
- `next.config.*` → Next.js
- `docker-compose.*` / `Dockerfile` → Docker

Identify main configuration files, entry points, routes, and middleware.

### Step 2: Threat Model Assessment

Before launching agents — determine the project's threat model. This is **critical** for severity calibration.

Based on README, configuration, presence of servers/API, determine:

| Factor | Options | Impact on severity |
|--------|---------|---------------------|
| **Deployment** | local-only / self-hosted / cloud SaaS | local → severity -2, self-hosted → -1, SaaS → 0 |
| **Users** | single-user / multi-user / public | single → severity -2, multi → -1, public → 0 |
| **Network** | no network / localhost only / internet-facing | no network → severity -2, localhost → -1, internet → 0 |
| **Data sensitivity** | public / internal / PII / financial / health | public → -1, internal → 0, PII+ → +1 |
| **Auth surface** | none / local auth / SSO/OAuth / API keys | none → skip auth findings |

**Threat Profile — final classification:**

```
🏠 Personal Tool  — local, single-user, no network. Threat = physical access + malicious local process
🏢 Internal Tool  — self-hosted, multi-user, internal network. Threat = insider + lateral movement
🌐 Public Service — cloud, public, internet-facing. Threat = full external attack surface
```

**Calibration rules:**

- **🏠 Personal Tool:** Network-based threats (SSRF, CORS, CSRF) → INFO. Multi-user threats (IDOR, privilege escalation, session management) → INFO. File permissions → LOW (not MEDIUM). Main risks: secrets in code, command injection, data loss.
- **🏢 Internal Tool:** Reduce severity by 1 level for external-only vectors. Auth and access control remain important.
- **🌐 Public Service:** Full severity without calibration. All OWASP findings at full strength.

**Prompt injection in LLM applications** is an inherent limitation of the technology, not a project vulnerability. Do not include as a finding. May mention in "What Claude Can't Check".

### Step 3: Launch 5 agents in parallel

Start 5 subagents in a single message, so they run in parallel and independently.

Subagents are the Agent tool in Claude Code (called Task in older versions); other agents have their own equivalent. If subagents are not available, play the roles one after another in this conversation and write each answer before reading the previous ones again, so the voices stay independent.

| # | Agent ID | Focus |
|---|----------|-------|
| 1 | `injection-hunter` | Injection & XSS |
| 2 | `auth-auditor` | Auth & Access Control |
| 3 | `secrets-scanner` | Secrets & Config |
| 4 | `dependency-checker` | Dependencies & Supply Chain |
| 5 | `logic-analyzer` | Business Logic & Error Handling |

**Each agent receives the threat profile in its prompt:**

```
Subagent call:
- description: "Security: {agent_id}"
- type: general-purpose
- prompt: "{agent system_prompt}\n\n---\n\nPROJECT: {project path}\nSTACK: {detected stack}\nTHREAT PROFILE: {🏠/🏢/🌐} {description}\n\nSeverity calibration rules for this profile:\n{rules from the table above}\n\n---\n\nPerform the audit. Return findings in table format."
```

### Step 4: Synthesize results

After receiving all 5 results:
1. Merge all findings
2. **Recalibrate severity** by threat profile (agents may still overrate)
3. Deduplicate (different agents may find the same issue — convergence = strong signal)
4. Sort by severity: CRITICAL → HIGH → MEDIUM → LOW → INFO
5. Collapse positive findings (INFO "all good") into a single "Positive Observations" paragraph
6. Produce the final report

### Severity System

```
🔴 CRITICAL — Exploitable now, data breach risk, immediate fix required
🟠 HIGH     — Significant vulnerability, fix before deploy
🟡 MEDIUM   — Should be fixed, but not immediately exploitable
🔵 LOW      — Best practice improvement, defense in depth
⚪ INFO     — Observation, no immediate action needed
```

### Security Posture (overall rating)

| Posture | Condition |
|---------|---------|
| 🔴 Critical | At least 1 CRITICAL finding |
| 🟠 Needs Work | No CRITICAL, but has HIGH findings |
| 🟡 Fair | No CRITICAL/HIGH, has MEDIUM |
| 🟢 Good | Only LOW and INFO |
| 🟢 Strong | 0-2 LOW findings |

### Output Format — Code Review

```markdown
## 🔒 Security Review — {project name}

### Threat Profile
**{🏠/🏢/🌐} {Personal Tool / Internal Tool / Public Service}** — {1-sentence description}
Deployment: {local/self-hosted/cloud} | Users: {single/multi/public} | Network: {none/localhost/internet}

### Summary
- **Findings:** {N} total ({critical} critical, {high} high, {medium} medium, {low} low)
- **Security Posture:** {Critical / Needs Work / Fair / Good / Strong}
- **Top Risk:** {1-sentence description}
- **Severity calibrated for:** {threat profile name}

### Critical & High Findings
| # | Severity | Category | File:Line | Description | Fix |
|---|----------|----------|-----------|-------------|-----|
| 1 | 🔴 CRITICAL | Secrets | src/config.js:42 | Hardcoded API key | Move to env variable |

### Medium & Low Findings
| # | Severity | Category | File:Line | Description |
|---|----------|----------|-----------|-------------|

### Top 3 Actions
1. [CRITICAL] ...
2. [HIGH] ...
3. [MEDIUM] ...

### Positive Observations
{Collapsed paragraph: what the project does well — parameterized SQL, no secrets, minimal deps, etc.}

### What Claude Can't Check
- Runtime exploitability (need DAST: OWASP ZAP)
- Dependency CVEs (need SCA: `npm audit`, Snyk)
- Git history secrets (need: TruffleHog, Gitleaks)
- Network/infra security (need pentest)
- Prompt injection in LLM features (inherent limitation)
```

---

## Mode 2: Enterprise Assessment

### Step 1: Identify product context

From README, package.json, configuration determine:
- Product type (SaaS, API, mobile app, etc.)
- Target market (SMB, mid-market, enterprise)
- Current stage (MVP, growth, scale)

### Step 2: Launch 4 agents in parallel

Start 4 subagents in a single message, as in code review.

| # | Agent ID | Focus |
|---|----------|-------|
| 1 | `data-guardian` | Data Handling |
| 2 | `access-architect` | Access Control |
| 3 | `compliance-navigator` | Compliance & Trust |
| 4 | `resilience-engineer` | Operations & Resilience |

```
Subagent call:
- description: "Security: {agent_id}"
- type: general-purpose
- prompt: "{agent system_prompt}\n\n---\n\nPRODUCT: {product type}\nPATH: {project path}\nCONTEXT: {market, stage}\n\n---\n\nPerform the assessment. Return scorecard + gaps + actions."
```

### Step 3: Synthesize results

1. Collect maturity scores from each agent
2. Calculate overall maturity (average)
3. Gap analysis — merge findings
4. Roadmap — top 5 actions by priority

### Maturity System

```
⬛ Not Started  (0/5) — Not implemented, no plans
🟥 Beginning    (1/5) — Initial steps, ad hoc
🟧 Developing   (2/5) — In progress, partial implementation
🟩 Established  (3/5) — Working, documented, verified
🟦 Advanced     (4/5) — Automated, continuous, best practices
```

### Output Format — Enterprise Assessment

```markdown
## 🏢 Enterprise Security Assessment — {project name}

### Maturity Scorecard
| Domain | Level | Score |
|--------|-------|-------|
| Data Handling | 🟧 Developing | 2/5 |
| Access Control | 🟥 Beginning | 1/5 |
| Compliance | ⬛ Not Started | 0/5 |
| Operations & Resilience | 🟧 Developing | 2/5 |
| **Overall** | **🟧 Developing** | **1.25/5** |

### Gap Analysis
#### Data Handling
- ✅ HTTPS enforced
- ⚠️ No data classification scheme
- ❌ No encryption at rest documentation

#### Access Control
- ...

#### Compliance
- ...

#### Operations & Resilience
- ...

### Enterprise Readiness Roadmap
**Phase 1 (Month 1-3):** Foundation
1. ...

**Phase 2 (Month 3-6):** SOC 2 Type I
2. ...

**Phase 3 (Month 6-12):** Scale
3. ...

### Deal Size Alignment
Based on current maturity, this product is ready for:
- ✅ < $10K/yr deals
- ⚠️ $10-50K/yr deals (gaps: SSO, DPA)
- ❌ $50K+ deals (need SOC 2, pen test)
```

---

## Agent System Prompts

The system prompts for all nine agents are in `references/agent-prompts.md`, next to this file. Read that file before launching agents and pass each agent its prompt in full: the prompts carry the checklists and the output format the synthesis step relies on.

---

## Rules

- Launch all agents in one message so they run in parallel
- Each agent checks only its own area — no duplication across agents
- Agents do not know about each other — each works independently
- If the project is too small for enterprise assessment — say so and suggest code review
- Findings must contain **specific** file:line references, not abstract recommendations
- Do not fabricate findings — if nothing is found, say so
- Detailed checklists for agents are in `references/checklists.md` (load when needed)
- Security posture and maturity level — calculate strictly by the rules, do not inflate or deflate
