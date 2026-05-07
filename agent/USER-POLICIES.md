---
title: OE AI User Policies
type: reference
version: "5.0-draft"
status: Draft
last_updated: "2026-04-17"
---

<!-- SOURCE OF TRUTH — OE Systems/constitution/staging/v5/03-USER-POLICIES.md -->

# OE AI User Policies

> **Version:** 5.0-draft  
> **Status:** Draft — pending team review and legal review  
> **Audience:** All OE team members who use AI tools

These are the organizational-level policies governing how AI tools are used at October Endeavors. Where the [Constitution](01-CONSTITUTION.md) defines rules for the AI, this document defines rules for the humans and the organization.

**Nothing here is automated.** These policies require human decisions, human oversight, and periodic human review.

---

## Table of Contents

- [§P1 — Human Accountability](#p1--human-accountability)
- [§P2 — Verification & Quality Review](#p2--verification--quality-review)
- [§P3 — Data Privacy & Confidentiality](#p3--data-privacy--confidentiality)
- [§P4 — Legal Compliance & Copyright](#p4--legal-compliance--copyright)
- [§P5 — Personal Repositories & Token Budget](#p5--personal-repositories--token-budget)
- [§P6 — Team Impact & Labor Policy](#p6--team-impact--labor-policy)
- [§P7 — Skill Preservation & Dependency Management](#p7--skill-preservation--dependency-management)
- [§P8 — Tool Adoption & Vendor Policy](#p8--tool-adoption--vendor-policy)
- [§P9 — Brand Voice & Reputational Risk](#p9--brand-voice--reputational-risk)
- [§P10 — Training & Onboarding](#p10--training--onboarding)
- [§P11 — Repository & Team References](#p11--repository--team-references)

---

## §P1 — Human Accountability

### §P1.1. The Human Is Responsible

The person who uses AI is responsible for reviewing, verifying, and owning the output. The human who approves AI output is the author for accountability purposes. "The AI wrote it" is not a defense.

If unsure whether a use case is permitted under this policy, escalate to the team lead before proceeding.

### §P1.2. Human Review Before Use

AI output must receive human review before it is used in any deliverable:
- **Internal drafts / notes:** Self-review is sufficient.
- **Knowledge base entries:** Domain knowledge review by the person submitting.
- **Client deliverables:** Review by the responsible team member. Spot-check of cited claims.
- **Published or legal/financial content:** Independent verification of all factual claims. Legal/compliance content should be reviewed by a qualified reviewer.

### §P1.3. Prompts as Context for Decisions

When AI-generated analysis informs a company decision, the prompts used and any significant AI contributions should be included as context for all decision-makers. AI-assisted analysis is not equivalent to independent analysis — decision-makers should know when AI was involved.

---

## §P2 — Verification & Quality Review

### §P2.1. Hallucination Is Always Possible

AI tools can confidently produce incorrect, fabricated, or outdated information. This is especially true for:
- Specific facts (names, dates, numbers, URLs, product details)
- Legal and financial claims
- Descriptions of external companies or entities (see Constitution §2.8)

Human review of factual claims is not optional — it is the minimum bar for using AI output.

### §P2.2. Independent Validation for High-Stakes Analysis

AI-generated analysis used in significant business decisions (pricing, hiring, client recommendations, strategic plans) should be validated against an independent non-AI source or analysis before use. The goal is to prevent AI bias from becoming organizational bias.

### §P2.3. AI Disclosure to Clients

Clients must be informed when AI is substantially involved in work products delivered to them. When in doubt, err toward disclosure.

#### §P2.3.1. What We Notify Clients Of

At minimum, clients should be notified of:

1. **The fact of AI use.** That AI tools are part of our production workflow.
2. **Which categories of work involve AI.** E.g., research synthesis, first-draft copy, code scaffolding, asset ideation.
3. **The human review we apply.** That a named team member reviews, verifies, and is accountable for AI-assisted output.
4. **Data handling.** That client data is processed only through enterprise-grade AI accounts configured to not train on inputs (per §P3.4).
5. **Opt-out availability.** That the client can request a no-AI or AI-restricted engagement, with any associated scope or cost implications.

We do NOT need to flag every individual AI-assisted action inside an engagement (that would be noise). We need to ensure the client has a clear, accurate picture of the *category* of AI use at engagement start, and reaffirm it when the scope changes.

#### §P2.3.2. How We Notify — By Channel

| Channel | Required Disclosure |
|---------|--------------------|
| **MSA / Engagement Letter** | AI clause included at contract stage (see §P4.4). This is the primary consent mechanism. |
| **Kickoff meeting** | Verbal overview of AI use in the engagement. Client may ask questions before work begins. |
| **Proposals & SOWs** | One-line AI use summary in any proposal exceeding a defined value threshold (team to decide threshold). |
| **Deliverables** | No per-deliverable AI label required when the MSA has an AI clause. If there is no MSA-level consent, deliverables with AI involvement must be labeled at handoff. |
| **New scope / pivot** | If the engagement expands into a category of work with materially different AI use, notify in writing before starting. |

#### §P2.3.3. Documentation

Each client relationship should have a record of:
- What was disclosed about AI use
- When it was disclosed (date / document)
- Any client-specific restrictions ("no AI for client-facing copy," "AI permitted for research only," etc.)

Store this record in the client's folder in the knowledge repo. Per-company folder conventions are defined in each company's area of the knowledge repo — see that repo's `CLAUDE.md` for the exact path convention.

*See also §P4.2 for public content disclosure and §P4.4 for the MSA AI clause.*

---

## §P3 — Data Privacy & Confidentiality

### §P3.1. Data Classification Tiers

| Tier | Examples | AI Tool Rule |
|------|---------|--------------|
| **Public** | Published marketing content, open-source code, public documentation | Safe for any approved AI tool |
| **Internal** | Internal strategy docs, project plans, non-sensitive business data | Approved enterprise AI tools only (tools configured to NOT train on inputs) |
| **Confidential** | Client PII, trade secrets, credentials, NDA-covered material, financial data, API keys | Never enters a public AI tool. Restricted to tools with explicit data handling agreements. |

### §P3.2. Verify Before Using Internal/Confidential Data

Before using any AI tool with Internal or Confidential data, verify that:
1. The tool is configured to NOT use inputs for model training.
2. The tool has a current data processing agreement with OE (or the applicable privacy framework is in place).

### §P3.3. Client Data — Internal Training

If OE uses client project data to train, fine-tune, or improve internal AI tools, this must be:
1. Disclosed to the client (check the engagement agreement)
2. Restricted to data that was explicitly scoped as available for this use
3. Documented: which client, which data, for which internal tool, and when

*This is a gap that requires a formal policy decision by the team.*

### §P3.4. Account Discipline — Work Accounts Only

AI tools must be used with organization-provisioned accounts. Personal accounts are prohibited for any work-related AI use.

| Tool | Required Account |
|------|------------------|
| Claude (Claude Code, Claude.ai, API) | OE work account only |
| Google Gemini (any surface — Gemini app, Gemini in Workspace, Vertex AI) | Organization Google Workspace account only |
| Any other approved AI tool | The organization's provisioned account |

**Why this is non-negotiable:**
1. **Data protection.** Enterprise / workspace accounts are configured to opt out of model training on inputs. Personal accounts are not — using a personal account with company data leaks it into a training pool.
2. **Audit trail.** Organization accounts produce logs tied to team members. Personal accounts leave no audit trail the company can review.
3. **Compliance.** Client NDAs and MSAs assume work is performed under company-controlled systems. Using personal accounts can void confidentiality protections.
4. **Cost accountability.** Organization accounts are on company billing. Personal accounts mix personal and work use and cannot be cleanly separated.
5. **Access revocation.** When a team member leaves, organization accounts are revoked. Personal accounts retain all prior conversation history outside company control.

**If your work account is unavailable** (outage, login issue, quota), pause the AI-assisted work until access is restored. Do not switch to a personal account as a workaround.

---

## §P4 — Legal Compliance & Copyright

### §P4.1. IP Ownership

Key principles under current law (subject to change):
- AI cannot be a copyright author. Purely AI-generated content may not be copyrightable.
- Human creative decisions (selection, arrangement, substantial modification) make AI-assisted works protectable.
- For work that may need copyright protection, document the human creative contribution.
- Work-for-hire applies: AI-assisted work by employees and contractors is owned by the company.

*Reference: Thaler v. Perlmutter, affirmed 2026. Laws vary by jurisdiction and are evolving rapidly — review annually.*

### §P4.2. AI Content Disclosure — Published Content

Tiered disclosure for content published outside OE:
- **Internal work:** Team members know AI is being used (covered by this policy's existence).
- **Client deliverables:** Per §P2.3.
- **Published content:** Comply with applicable platform rules and regulations. As of August 2026, the EU AI Act requires labeling of AI-generated content. Platform-specific requirements (YouTube, Meta, TikTok, etc.) must be followed.

### §P4.3. Audit Trail

All AI-assisted git commits must include the `Co-Authored-By` tag identifying the AI model:
```
Co-Authored-By: [Model Name] <noreply@anthropic.com>
```
This creates a traceable record of AI involvement in the codebase and documentation.

### §P4.4. AI Clause in MSAs and Engagement Letters

All new Master Service Agreements (MSAs) and Engagement Letters must include an AI Use Clause. Existing client agreements should be amended at the next renewal or next new Statement of Work, whichever comes first.

#### §P4.4.1. Purpose of the Clause

The clause accomplishes three things:
1. **Informs the client** that AI tools are part of our production workflow.
2. **Obtains the client's consent** for AI use within the scope and limits defined by this constitution and the OE policy set.
3. **Binds the engagement** to our published standards — the client agrees to AI use as governed by this policy, not an open-ended grant.

#### §P4.4.2. What the Clause Should Cover

At minimum, the AI clause should address:

1. **Scope of AI use.** A general description of how AI is used in the production workflow (research, drafting, code, assets, analysis) without committing to specific tools by name (tools change; the clause shouldn't need amendment every time).
2. **Human accountability.** A statement that the named OE team is responsible for all deliverables, regardless of AI involvement in production.
3. **Data handling.** A statement that client data is processed only through enterprise AI accounts configured to not train on inputs. Reference §P3 data classifications.
4. **Reference to the constitution.** The AI Use Clause incorporates the OE AI Constitution and User Policies (this document set) by reference. A current copy is available on request.
5. **Confidentiality preservation.** AI use does not diminish our standard confidentiality obligations.
6. **Client opt-out mechanism.** The client may specify in writing that a given engagement or deliverable category is AI-restricted, for additional scope/cost as agreed.
7. **IP ownership.** Human creative contribution to AI-assisted work means the deliverable remains protectable under the existing work-for-hire and IP transfer terms of the MSA.
8. **Update mechanism.** OE may update the referenced constitution; material changes that affect the client relationship will be communicated. Non-material changes (internal procedure updates) do not require client notification.

#### §P4.4.3. Who Drafts the Clause

The AI Use Clause should be drafted by OE's attorney, reviewed by leadership, and maintained as a standard template. This is legal language that affects the enforceability of our standard contracts — it should not be written by AI and deployed without legal review.

*Status: The clause itself needs to be drafted. This section specifies the requirement; legal counsel should draft the actual language.*

#### §P4.4.4. Existing Clients Without an AI Clause

Until an existing client's MSA is amended:

1. **Do not process Confidential-tier client data through AI tools** without explicit written consent. Get it in email if not yet in the MSA.
2. **Flag the gap to the team lead** so the next amendment opportunity can be identified.
3. **Disclose AI use verbally** at the start of any new engagement phase where AI will be substantially involved, and document that disclosure per §P2.3.

---

## §P5 — Personal Repositories & Token Budget

### §P5.1. Personal Repositories

Each team member maintains a personal repository on their personal GitHub account. Personal repos serve as a private workspace for individual preferences, tools, and rules.

**What belongs in personal repos:**
- Personal CLAUDE.md / AGENTS.md rules — individual preferences and workflow settings
- Personal tools and scripts — automation and utilities for the individual's workflow
- Cross-machine sync — REPOS.md, claude-settings.json, machine configuration
- Personal research and notes — work-related notes not ready for shared repos
- Worklog — cross-machine handoff state
- TODO index — personal task tracking

**What does NOT belong in personal repos:**
- Company proprietary data, client data, or trade secrets (these belong in company repos)
- Credentials, API keys, or secrets (use a secrets manager)
- Work product that others need (if others need it, it doesn't belong in a personal repo)

Personal repos must contain a copy of `CONSTITUTION.md` (per Constitution §4.2).

### §P5.2. Company AI Accounts Are for Company Work

Company-provisioned AI accounts (Claude, Gemini, etc.) are for OE work only. Personal projects — side businesses, freelance for other clients, hobby coding, coursework unrelated to OE skills — use your personal AI accounts, not company ones.

If you're not sure whether a task qualifies, ask your team lead before starting.

### §P5.3. Prototype Work — Pre-Adoption Skills

Skills or tools in development for potential OE adoption should live in the developer's personal repo until they are ready for team testing. Once ready for broader testing, they move to the `OE Systems` repo with a `draft/` label. They are adopted into the shared agents/skills directories only after the team has reviewed and approved.

*This prevents personal experiments from polluting shared tooling.*

### §P5.4. Privacy

Personal repos should be **private** by default. The organization does not require access to personal repos, but may require that certain files (like `CONSTITUTION.md`) are present.

---

## §P6 — Team Impact & Labor Policy

### §P6.1. Include the Team in Adoption Decisions

AI adoption decisions that affect how a team member does their job should involve that person in the conversation. Implementing AI tools that replace or significantly change someone's work without their input damages trust and morale.

*"Company wide conversations need to happen to make sure everyone feels included in adoption and comfortable with the proposed policies and rules. Otherwise we're just stomping on each others' thoughts and the company will be damaged in a potentially catastrophic manner."* — Team comment, April 2026

### §P6.2. Productivity Gains Benefit the Team

When AI tools increase individual or team productivity, the gains should benefit the team — in reduced workload, better compensation, or investment in quality. AI efficiency should not simply reduce headcount without discussion.

### §P6.3. No Protected Categories

There is no hierarchy where some work is "too creative" or "too important" to involve AI discussions. All work — creative, technical, administrative, strategic — can be discussed in the context of AI adoption. Team members should engage with these discussions, not opt out of them.

### §P6.4. Engage Colleagues Directly

AI tools can help parse or organize information, but they are not a substitute for direct human communication within the team. If a colleague's communication is unclear, engage with them first. Using AI to process internal team communication should support — not replace — the direct conversation.


---

## §P7 — Skill Preservation

**One rule, stated plainly:**

> **Use AI to extend what you can verify. Do not use AI to ship what you cannot evaluate.**

If you cannot judge whether the AI's output is correct in a given domain, you are not yet qualified to ship that output. You are qualified to **learn with it** — reading the AI's work, questioning it, testing it, building your own understanding — but not to deliver it to a client or merge it to main.

### §P7.1. What This Means in Practice

- **In your core job function:** You must be able to read and evaluate AI output without the AI. If AI disappeared tomorrow, you should still be able to do the work — slower, but capably.
- **In adjacent domains:** AI is a legitimate accelerator. Use it to work above your baseline, as long as you are actively learning and someone with depth in that domain reviews the output before it ships.
- **In domains outside your role:** Treat AI output as research — summarize, verify, cite. Do not let it become deliverable without review by someone who owns that domain.

The test is not "did AI help you" — AI helps everyone. The test is: **if AI produced an error in this output, would you catch it?** If the honest answer is no, the output is not ready to ship.

### §P7.2. Managerial Assessment

Managers periodically assess whether AI usage is building or eroding team capability. The assessment is domain-specific — "is this person developing in X domain?" not "are they using AI too much?" — and leads to a specific conversation, not a general judgment.

*This section was simplified in the v5 edit — prior "skill preservation vs. AI-assisted growth" tension was resolved by picking a direction: verification is the gate, not avoidance.*

---

## §P8 — Tool Adoption & Vendor Policy

### §P8.1. Three-Tier Approval Framework

| Tier | Examples | Rule |
|------|---------|------|
| **Always allowed** | Claude Code, approved tools listed below | Use freely within policy limits |
| **Always prohibited** | See §P8.2 below | Never |
| **Requires review** | New AI tools not yet evaluated; tools involving client data or sensitive information | Get team lead approval before use |

*Approved tools list to be maintained separately and reviewed quarterly.*

### §P8.2. What AI Can and Cannot Be Used For

#### §P8.2.1. Permitted Uses

AI tools may be used for:

1. **Research & synthesis** — web research, document summarization, landscape scans, competitive research, source consolidation (with citation per Constitution §3).
2. **First-draft content** — initial drafts of copy, documentation, internal notes, research memos, email drafts — subject to human review (§P1.2).
3. **Code assistance** — writing, reviewing, refactoring, and testing code; generating documentation and test cases; code review second opinion.
4. **Data processing** — structured extraction, formatting, transcription cleanup (per AI level on the target document), light analysis.
5. **Ideation & brainstorming** — exploring options for concepts, names, structures, strategies — always at Level 4–5 and always flagged per Constitution §2.2.
6. **Meeting support** — transcript cleanup (Level 0–1), meeting notes structuring (Level 2–3), action item extraction, agenda drafting.
7. **Workflow automation** — scripting, repetitive task automation, build/deploy scripts, scheduled agents.
8. **Internal communication support** — drafting or polishing internal team communications; AI should not replace direct human communication per §P6.4.
9. **Personal skill development** — using AI to learn new domains, as long as the user is actively engaged in learning rather than outsourcing the thinking (per §P7.2).

#### §P8.2.2. Prohibited Uses

AI tools must not be used for:

1. **Automated decision-making without human review.** No client, hiring, financial, legal, or staffing decision is made by an AI — only informed by AI analysis that a named human evaluates and owns.
2. **Misrepresenting AI output as human-created** when it would mislead the recipient. If a client, vendor, or team member would reasonably expect a human response, AI assistance must be disclosed or the output substantively reworked with human judgment.
3. **Processing Confidential-tier data in non-approved tools.** No client PII, trade secrets, credentials, unreleased game content, financial records, or NDA-covered material in any tool not explicitly approved for that tier (see §P3).
4. **Processing client data without client consent.** Until the MSA AI clause is in place (§P4.4) or explicit written consent has been obtained, client data does not go through AI tools beyond what the client has authorized.
5. **Legal, medical, financial, or other professional advice to clients.** AI can assist the responsible professional — it cannot substitute for the professional.
6. **Generating content that violates copyright, trademark, or publicity rights.** AI outputs that appear to reproduce copyrighted material, mimic a specific individual's likeness/voice, or trade on a trademark are prohibited.
7. **Generating false or misleading information** about real people, companies, products, or events. Entity verification (Constitution §2.8) is mandatory for any content referencing external entities.
8. **Bypassing team review on client deliverables.** Client deliverables always receive human review before handoff, regardless of AI involvement level.
9. **Replacing required human engagement with colleagues** (per §P6.4). Do not route internal team communication through AI as a substitute for talking to each other.
10. **Personal or side-business work on company accounts** (per §P3.4, §P5.2).

#### §P8.2.3. Gray Areas — Requires Review

These use cases are not automatically permitted or prohibited. Consult the team lead before proceeding:

1. Generating artwork or creative assets for client deliverables (triggers §P9 brand risk evaluation).
2. Using AI to analyze or summarize a specific colleague's or client's writing in a way that might affect an interpersonal decision.
3. Running autonomous/background agents against live client systems or data stores.
4. Any new AI tool not yet on the approved list.
5. Any use case involving AI-to-AI interaction without human-in-the-loop (e.g., AI agents negotiating with other AI agents).

### §P8.3. Before Adopting a New Tool

Evaluate:
1. Data handling policy — does it train on inputs? Who has access?
2. Model training opt-out availability
3. Bias mitigation practices
4. Compliance with OE data classification tiers (§P3)
5. True cost at scale (adoption pricing vs. long-term pricing)

### §P8.4. Exit Planning for Any Adopted Tool

Before committing to any tool in a core workflow:
1. Document: current cost, which processes depend on it, estimated switching cost.
2. Identify: a fallback — a prior workflow, a competitor tool, or a manual process.
3. Assess lock-in risks: proprietary data formats, API dependencies, integrations.

**This applies to any tool — AI or otherwise.** The concerns here (vendor lock-in, price risk, workflow dependency) are standard software adoption risks. AI tools are subject to the same evaluation as any software.

*Note: AI tools are currently priced for adoption. Future costs are unknown but will increase. Price risk is a real factor in evaluating tool dependency.*

---

## §P9 — Brand Voice & Reputational Risk

### §P9.1. Brand Risk by Company

| Company | AI Risk Level | Policy |
|---------|--------------|--------|
| Pixelscopic (games) | High | Conservative posture. Audiences are discerning; AI-generated content in game art/writing is a reputational liability. Default to human-created. |
| Wake Creative | Medium | Per-client. Some clients are fine with AI assistance; others are not. Confirm per engagement. |
| OE Internal | Low | Full AI use for internal work. |

### §P9.2. Audience Awareness

Significant portions of some target audiences — particularly younger audiences — can identify and actively disregard AI-generated content. Older audiences may react negatively once informed. Brand reputation built on perceived authenticity can be damaged by visible AI use.

This is not a blanket prohibition — it is context-dependent. Know your audience before choosing AI-generated content for external-facing work.

### §P9.3. Voice Profiles

Per-brand voice profiles (tone, vocabulary, channel-specific variations) are defined in each brand's CLAUDE.md amendments. The [brand-voice-writer](../agents/brand-voice-writer.md) agent uses these profiles to produce voice-matched content.

---

## §P10 — Training & Onboarding

### §P10.1. Required Onboarding

New team members must be introduced to this policy set and the AI Interaction Levels system as part of onboarding. The introduction should be integrated into real work context, not a standalone course.

### §P10.2. AI Literacy Tiers

| Tier | Who | What They Need to Know |
|------|-----|----------------------|
| **AI Aware** | All team members | What AI tools we use, the Constitution's AI level system, their personal responsibility for reviewing AI output |
| **AI Builder** | Team members who build with AI tools (agents, skills, workflows) | Full Agent Ops procedures, harness configuration, skill development |

---

## §P11 — Repository & Team References

Canonical lists of OE repositories and teams are maintained outside this document:

- **Repository lists** live in `OE Systems/teams/*.md` (one file per team — oe-core, pixelscopic, wake-creative, keep-studios, culinary-hospitality, ryan-creative). Each team file lists the repos that team's members need.
- **Personal repository lists** live in each team member's personal repo (e.g., `[PersonalRepo]/REPOS.md`).
- **Per-repo defaults** (AI Interaction Level, Notion sync, special rules) live in each repo's `CLAUDE.md` — not here. This document does not duplicate that information, because it changes more frequently than policy and is authoritative per-repo, not centrally.

When a new repo is created, add it to the relevant team file and set its defaults in its own `CLAUDE.md`. Do not add it to this document.

---

*Source of truth: `OE Systems/constitution/staging/v5/03-USER-POLICIES.md`. Version: 5.0-draft.*
