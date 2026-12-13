---
name: ux-principles
description: >-
  Usability and interaction principles for low-friction interfaces, independent
  of visual style. Use when designing a screen or user flow, evaluating an
  existing UI (running or in code) for usability issues, or fixing confusing,
  error-prone, slow-feeling, or inaccessible interactions.
---

# UX principles

Every interaction crosses two distances (Don Norman): the **Gulf of Execution** (figuring out *how* to do what you want) and the **Gulf of Evaluation** (understanding *what happened* after acting). **Friction** is anything that widens either gulf.

This skill covers interaction behavior — flows, structure, task language, defaults, input, feedback, states, and access — across web, mobile, desktop, and terminal. Follow each platform's established conventions. Visual properties enter only where they change usability: a control that does not look interactive, a target too small to hit, or competing visual emphasis. Visual styling, branding, and aesthetic taste stay with whoever owns the visual design.

**Accessibility is opt-in.** Trust the platform and the UI library (native controls, component libraries) to handle it; most already do. Investigate, flag, or change accessibility only when the user explicitly asks for it, and then use **Situational design** in the reference. Otherwise leave it out of create, evaluate, and fix, and add no complexity in its name.

## Reference

All 24 concepts live in [`references/principles.md`](references/principles.md) (relative to the folder containing this `SKILL.md`), each with **Rule**, **Signs**, and **Fix**, plus sourced numeric references:

- **1. Understanding** (Execution): Jakob's Law, internal consistency, user's language, recognition over recall, affordance and signifiers, visual hierarchy
- **2. Deciding** (Execution): Tesler's Law, defaults, Hick's Law and progressive disclosure, intent-based navigation
- **3. Acting** (Execution): Fitts's Law, error prevention, Postel's Law, exit and control, intentional friction and deceptive patterns, situational design (accessibility, only on explicit request)
- **4. Feedback and recovery** (Evaluation): status visibility and response times, error recovery, continuity and implicit saving, empty states and first use, probabilistic / AI UX
- **5. Priority and validation**: utility before aesthetics, Peak-End Rule, real validation

Read `references/principles.md` in full before creating a flow or running a full evaluation. For a targeted fix or narrow review, read the affected section(s) plus **Tensions** below.

## Tensions

Principles pull in opposite directions; neither side wins unconditionally. Weigh the context and name the tension before deciding or flagging a violation:

| Tension | Resolution |
| --- | --- |
| Jakob's Law vs. differentiation | Follow conventions on basic navigation; innovate only where the product's core value lives. |
| Intent-based navigation vs. recognition | Commands and shortcuts accelerate experts while visible paths remain available for everyone else. |
| Progressive disclosure vs. discoverability | Hiding is not simplifying (Tesler); advanced capabilities need a clear, visible entry point. |
| Fluidity vs. intentional friction | Add confirmation or pause only for rare, severe, irreversible actions; prefer Undo everywhere else. |
| Internal consistency vs. platform conventions | Platform conventions usually win for navigation and base gestures; internal consistency wins for product vocabulary and components. |
| Implicit saving vs. control | Autosave requires visible save/sync status plus history or Undo so users keep control. |

## Create

Use when designing or building a screen, component, or user flow.

1. Name the user's goal, platform, and **main flow** in the user's words. Make the main flow work end to end before polishing anything else.
2. Read `references/principles.md` in full and walk every step across both gulfs (understand → decide → act → feedback and recovery): absorb complexity in code (defaults, inference, input normalization), keep decision context visible, make routine actions reversible or add proportional friction for irreversible ones, and design empty, loading, error, offline, back/cancel, peak commitment, and final confirmation states alongside the happy path.
3. State how you resolved any applicable **Tensions** and why.

*Done when:* every step of the main flow has an obvious next action, a safe way out that preserves work, and clear feedback; empty, loading, error, offline, peak commitment, and completion states are defined; and applicable tensions are explicitly resolved.

## Evaluate

Use when reviewing an existing UI, prototype, spec, or frontend codebase. Your evaluation is **heuristic** — you do not observe real users.

1. Fix the scope: identify the user's goal, **main flow**, platform, and available evidence (running UI, screenshots, code, or a mix). Severity depends on the main flow.
2. Read `references/principles.md` in full. Walk the main flow end to end, then check easy-to-miss states: empty, loading, slow, error, offline, back/cancel mid-flow, touch, and narrow screens. In code, read event handlers, validation, error paths, disabled states, and user-facing strings. Measure what is measurable (read target sizes from styles) instead of estimating.
3. Flag **only clear violations** with a concrete friction impact; skip taste-based critique. Judge flows by walking actual states, never by static visual polish (Aesthetic-Usability Effect). Check **Tensions** so intentional, well-grounded tradeoffs are not reported as defects.
4. Rate each finding under **Severity and evidence**, and output in the **Report** format. If the evidence supports no findings, state what you inspected instead of inventing issues.
5. When genuinely uncertain, propose a concrete test instead of asserting a violation:
   - Unknown *implemented behavior* → propose a **reproduction** (starting state, action, observable behavior to verify).
   - Unknown *usability effect on real users* → propose an **unassisted user test** (representative users, starting state, task without hints, what to watch or metric to track; ~5 users thinking aloud per round).

*Done when:* every applicable concept across all five sections ends as a cited finding, a concrete test, clean, or **Not checked** (with the reason); tensions are weighed; and no finding rests on taste.

## Fix

Use when resolving UX problems in an existing interface.

1. Diagnose with **Evaluate** first (concept, evidence, severity, tensions), or start from existing grounded findings. Fix `S1` and `S2` before `S3`.
2. Make the smallest change that removes friction at its source — absorb complexity in code (smart defaults, input normalization, preserved form/view state, Undo, inline recovery, immediate local feedback) rather than adding explanatory copy or extra confirmation dialogs. Keep existing visual styling intact except where usability requires a change (signifier, target size, emphasis).
3. Treat changes to product behavior (a default, a removed step, what gets saved or shared) as proposals for the user alongside the finding rather than unilateral edits.
4. Re-walk the changed flow and adjacent states (empty, loading, error, back/cancel), and re-check **Tensions** (e.g., removing a confirmation needs Undo; hiding an option needs a visible entry point).

*Done when:* every targeted `S1`/`S2` violation is fixed at its source (or proposed with evidence when it is a product decision), and the re-walk confirms the violation is gone with no regressions.

## Severity and evidence

Severity follows **Utility before aesthetics**:

- **S1:** Blocks the main flow, loses user work, or uses deceptive patterns (friction working against the user). When the user asked for accessibility work, a barrier that excludes users is also `S1`.
- **S2:** Confuses the user, slows them down, or induces avoidable error.
- **S3:** Polish — a concrete, minor usability violation addressed after `S1` and `S2`.

Treat every numeric threshold (`~400 ms`, `24 × 24 CSS px`, `4.5:1`, `~4 chunks`, `~5 users`) as a sourced reference, not a rigid cutoff. Cite the source when using one, check the criterion's scope and exceptions (such as WCAG spacing or large-text rules), and weigh context — a primary action failing a reference outweighs a borderline secondary element.

## Report

Order findings `S1` → `S2` → `S3`, followed by concrete tests and anything **Not checked**. Each finding cites severity, concept, evidence (exact screen state, copy, or `file:line`), friction impact, and typical fix:

```markdown
**[S1] Exit and control.** Checkout, step 3, "Back" button (`src/checkout/Wizard.tsx:88`)
Back calls `resetForm()`, clearing the shipping address entered in step 2 and losing user work.
Fix: preserve form state across steps so Back only changes the active step.

**Test (usability).** Recognition over recall — unclear whether users can locate the order number when reporting an issue. Ask 5 first-time users, thinking aloud with no hints, to report a damaged item from yesterday's order; watch whether they leave the form to look up the number.

**Check (behavior).** Error recovery — `submitOrder` catch block delegates to a shared handler; reproduce with a simulated 500 response on checkout submit and verify entered fields stay intact.

**Not checked.** Status visibility and response time — static code review only, no running build.
```
