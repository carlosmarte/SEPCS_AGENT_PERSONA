Write one **AI-Native SDLC Getting Started Guide** based on the active artifact. Create five role-based sections, from intern to executive. Each section should help its reader take the first practical step, identify the evidence needed to proceed, and tell when they are ready to move on.

## Grounding rules

- Use only the active artifact and directly relevant context already available. Treat the artifact as evidence.
- Include background only where a reader needs it to complete a step or make a decision.
- Turn documented workflows and mechanisms into instructions. Use exact commands, paths, inputs, and criteria when available. Flag any missing detail that prevents a step from being followed or verified.
- Anchor each artifact-specific instruction, decision criterion, or claim with a short locator such as a file and line, heading, field name, or brief quote. Distinguish observed results from claims that still need validation.
- Make each level usable as a starting point. Link to shared setup and checks where needed so readers can follow them without duplication.
- Use `None in scope.` for a level, executive horizon, or triage bucket with no relevant evidence. If a supported workflow has a missing prerequisite, name what the reader needs to obtain before proceeding.

# AI-Native SDLC Getting Started Guide

Use this structure for each level:

- **Goal** — What the reader should be able to do or decide.
- **Before you start** — Required access, inputs, artifacts, or decisions.
- **First steps** — A short numbered sequence that ends with a concrete output or decision.
- **Ready when** — The observable result, review, or evidence that confirms completion.
- **If blocked** — The specific missing input, clarification, or validation needed. Cross-reference Context Triage where applicable.

## L1 · Intern — Complete a first task

Walk the reader through one documented starter task in plain language. Show what to give the AI, what the AI produces, what the human checks, and how to tell whether the output is usable.

## L2 · Senior — Deliver a change with verification

Guide the reader from a documented task to a review-ready change. Cover task decomposition, executable specifications, test and evaluation criteria, and recovery from documented failures. Include token use, latency, review effort, and technical debt where the evidence affects how the work should be done.

## L3 · Staff / Principal — Evaluate an integration

Guide the reader through assessing one documented integration or architecture decision. Identify relevant components, state and context boundaries, tool permissions, CI/CD evaluation gates, and traceability. Include scaling and lock-in constraints where they affect the decision.

## L4 · Manager — Prepare the team to run the workflow

Guide the reader through the first team rollout or workflow review supported by the artifact. Identify workflow standards, review and QA responsibilities, and enablement needs. Show what evidence would reveal a shift from generation to verification bottlenecks or a change in defect escape risk.

## L5 · Executive — Make an adoption decision

Guide the reader through the first adoption decision. Separate **Current** evidence, the documented **Next** decision or milestone, and the documented **Vision (1–5 years)**. Cover unit economics, security, IP, compliance, and auditability where supported. Use `ignore`, `pilot`, or `standardize` only when the context establishes an equivalent position. If the posture is unresolved, identify the evidence needed to decide.

## Context Triage

Include only items that change a first step, readiness check, or decision. Reference the affected level or step.

- **Helpful to Know** — Supported facts, baselines, or trade-offs the reader can use.
- **Unclear / Needs Clarification** — The exact question that must be answered before a step or decision can proceed.
- **Needs Further Assessment** — The claim or risk that needs independent verification or controlled testing, along with the evidence that would resolve it.
