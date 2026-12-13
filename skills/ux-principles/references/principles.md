# UX principles — concept reference

Sections 1–3 shorten the **Gulf of Execution** (figuring out *how* to act); section 4 shortens the **Gulf of Evaluation** (understanding *what happened*); section 5 sets priority and validation limits. All numbers below are sourced references, not absolute rules — check criterion scope and exceptions before citing a conformance failure.

## 1. Understanding the screen

### Predictive processing and Jakob's Law

- **Rule:** Users project expectations built from every app they already use, including platform conventions (web, desktop, iOS, Android, terminal). Match established patterns so routine interaction runs on autopilot, and innovate only where the product's distinct value lives (Nielsen, 2000).
- **Signs:** Custom navigation models, non-standard shortcuts or gestures, or reinvented controls for common tasks (search, tabs, back, settings) with no real gain.
- **Fix:** Adopt standard platform and domain conventions for navigation, control behavior, and layout roles; reserve novelty for differentiating features.

### Internal consistency

- **Rule:** Within the same app, identical terms, components, and interactions must always mean and do the same thing. Breaking internal consistency destroys user trust in their own predictions and forces them to double-check every action.
- **Signs:** Synonyms for one action ("Delete", "Remove", "Erase"); the same label or icon behaving differently across views (e.g., "Archive" hiding an item on one screen and moving it to a folder on another); primary and cancel buttons swapping positions across similar dialogs.
- **Fix:** Unify action labels, icon meanings, component behaviors, and dialog button ordering across every view.

### User's language

- **Rule:** Speak in the user's mental model of the task, not the vocabulary of the code, database schema, or internal organization. Organize labels, order, and groupings around the user's workflow rather than backend tables or org charts.
- **Signs:** Engineering or schema jargon in UI copy ("entity", "record", "sync job failed", "Error 500"); forms ordered like database columns; navigation grouped by internal team or service instead of user task.
- **Fix:** Replace internal terms with plain task language and structure fields, menus, and screens around how the user thinks about the job.

### Recognition over recall

- **Rule:** People recognize visible options far better than they pull commands, codes, or prior values from memory; working memory holds roughly 4 chunks at once (Cowan, 2001, refining Miller's 7±2 — a memory-research reference, not a fixed UI item limit). Keep every piece of context needed for a decision visible at the moment of action.
- **Signs:** Asking users to remember an ID, filter, or figure from an earlier screen; blank inputs with no visible options or examples; memorized syntax with no on-screen hints.
- **Fix:** Carry prior values forward and display current selections, summaries, pickers, recent items, and inline options right where the decision happens so users never carry state between screens.

### Affordance and signifiers

- **Rule:** Interactive elements must carry clear visual cues (signifiers) announcing what they allow (affordance), and static elements must not impersonate interactive ones (Don Norman).
- **Signs:** Clickable text or icons indistinguishable from static content; editable fields that look read-only; actions revealed only on hover with no other cue; underlined non-links or shadowed cards that look clickable and produce dead clicks.
- **Fix:** Give interactive controls clear, consistent signifiers (boundaries, hover/focus/active states, action labels) and remove interactive styling from non-interactive elements.

### Visual hierarchy (Gestalt proximity and Von Restorff effect)

- **Rule:** The eye scans spatial patterns before reading words: proximity groups related items more cleanly than borders or dividers, while contrast isolates the single primary action of the step. Emphasis works only when it is rare. (This concerns structure and emphasis, not visual styling.)
- **Signs:** Heavy boxes and dividers around every group; equal spacing between related and unrelated items, or a label sitting closer to the wrong field; multiple competing primary buttons, badges, or alerts fighting for attention on one screen.
- **Fix:** Group related controls with spacing and proximity, remove redundant dividers, and reserve high visual emphasis for one primary action per step.

## 2. Deciding

### Tesler's Law (conservation of complexity)

- **Rule:** Every problem has irreducible complexity that sits either in the system or on the user. Real simplification absorbs complexity in code (automation, inference, smart defaults) rather than hiding buttons to make the screen look clean.
- **Signs:** Asking users to look up, calculate, or re-enter values the system already knows or can infer; "clean" UIs that bury essential controls in submenus without reducing the user's effort.
- **Fix:** Move work into code — prefill, auto-detect, compute, and automate repetitive steps — instead of stripping controls users still need.

### Defaults

- **Rule:** Most people keep the default (default effect, Johnson & Goldstein, 2003), making every default a design decision. Choose the option that serves the majority in that context using known data (locale, history, prior choice); product-serving defaults (pre-checked newsletters or add-ons) are disguised friction that break trust.
- **Signs:** Blank or arbitrary defaults that most users override; defaults ignoring known user context; pre-checked marketing, upsell, or data-sharing boxes.
- **Fix:** Preselect the safest, most helpful editable option inferred from context, and leave product-serving opt-ins unchecked.

### Hick's Law and progressive disclosure

- **Rule:** More and more complex choices slow decisions among familiar options (Hick, 1952; Hyman, 1953), so surface only what the current task needs and reveal advanced options on demand without stripping capability. In long lists of unfamiliar items, visual scanning dominates over choice count, making grouping, ordering, and search more important than shrinking the list alone.
- **Signs:** Forms or toolbars mixing rare advanced settings with everyday controls; walls of equal-weight options at a decision point; long, flat, ungrouped, unsearchable lists of unfamiliar items.
- **Fix:** Keep the common path upfront with a clearly labeled, visible entry point for advanced settings, and add grouping, sensible sorting, and search to long lists.

### Intent-based navigation (command-first)

- **Rule:** In complex apps, let users who already know their goal jump directly to actions via command palettes (`Cmd+K`), action-capable global search, and consistent shortcuts instead of hunting through menus. Keep commands as accelerators, never the only path.
- **Signs:** Frequent actions buried in multi-level menus with no shortcut or search access; search that finds content but cannot run actions; command search breaking on typos or synonyms; features reachable only via memorized shortcuts.
- **Fix:** Provide command/action search that suggests as you type, tolerates typos and synonyms, and display each action's shortcut beside its visible menu item so users learn shortcuts through use.

## 3. Acting

### Fitts's Law

- **Rule:** Time to hit a target depends on its size and distance (Fitts, 1954). Make frequent actions large and close to where the cursor or hand already sits, and keep destructive actions away from frequent ones. On desktop, *true* screen edges and corners act as "infinite" targets because the cursor stops there; this does not apply to the edge of a window or a web page inside a browser.
- **Signs:** Tiny or cramped click/tap targets; common actions placed far from the content they act on; destructive buttons ("Delete", "Reset") placed right beside primary buttons ("Save", "Next").
- **Fix:** Enlarge interactive hit areas to meet platform references — 24 × 24 CSS px minimum for web pointer targets (WCAG 2.2 SC 2.5.8, Level AA, noting criterion exceptions such as spacing), 44 × 44 pt for touch on iOS/iPadOS (Apple HIG), and 48 × 48 dp for touch on Android (Material Design) — co-locate frequent actions near their target, and separate destructive actions physically or behind a secondary menu.

### Error prevention (Poka-yoke)

- **Rule:** Prevent invalid states before an error happens by disabling inapplicable actions, constraining accepted formats, and validating inline without scolding mid-typing. Prefer reversible actions ("Undo") over routine confirmation dialogs, which users habituate to and click through on autopilot (Jef Raskin, *The Humane Interface*, 2000).
- **Signs:** Free-text fields failing only after submit; error messages firing before the user finishes typing; impossible actions left enabled; "Are you sure?" modals on frequent, reversible actions.
- **Fix:** Constrain inputs to valid values, validate on field completion or after a pause (clearing errors immediately once valid), disable inapplicable actions, and execute reversible actions directly with a clear Undo option.

### Postel's Law (input robustness)

- **Rule:** Be liberal in what input you accept and normalize it in code. Every harmless format rejected unnecessarily pushes system complexity onto the user (Tesler) and creates an avoidable error. When an input has genuinely ambiguous meanings, ask the user to clarify rather than guessing silently.
- **Signs:** Rejecting phone numbers with spaces or hyphens, national/tax IDs with or without punctuation, emails with trailing spaces, or common regional date formats.
- **Fix:** Trim whitespace, ignore benign punctuation, parse common regional variants, and normalize inputs automatically before validation or storage; prompt to disambiguate only when multiple valid readings exist.

### Exit and control

- **Rule:** Users must be able to cancel, step back, or leave any flow at any time without losing entered work or getting trapped.
- **Signs:** Modals with no obvious close control or `Esc` exit; wizards where "Back" clears entered fields; long-running jobs with no Cancel action; browser or OS Back breaking app state.
- **Fix:** Provide clear Close/Cancel/Back actions everywhere, preserve filled values when stepping back, allow cancelling long tasks while still stoppable, and keep browser/system history working reliably.

### Intentional friction and deceptive patterns

- **Rule:** Remove *unnecessary* friction, not all friction: rare, severe, irreversible actions (permanent deletion with no trash, moving money, changing permissions, publishing widely) deserve a pause proportional to risk. Friction must never work against the user; deceptive patterns (Brignull) are severe (`S1`) violations.
- **Signs:** One-click permanent destruction with no review step; heavy confirmation on routine reversible actions; adversarial friction such as harder cancellation than signup, confirmshaming ("No, I don't want to save money"), or hidden consent opt-outs.
- **Fix:** Scale friction to impact (review summary, typing the resource name) for high-stakes irreversible actions, use Undo elsewhere, and make declining, opting out, or cancelling as direct and neutral as accepting.

### Situational design (accessibility as speed)

Apply this concept only when the user explicitly asks for accessibility work. By default, trust the platform and the UI library (native controls, component libraries) to handle accessibility, and add no complexity in its name.

- **Rule:** Treat constrained contexts — one hand, bright sun, no audio, keyboard-only — as core usability. Solving for permanent limitations (one arm) simultaneously solves temporary (broken arm) and situational ones (holding a baby) (Microsoft Inclusive Design) and makes the product faster for power users.
- **Signs:** Mouse-only controls or keyboard traps; missing focus rings; focused elements completely hidden behind sticky headers or overlays; low-contrast text; critical cues conveyed solely by color or sound.
- **Fix:** Meet WCAG 2.2 verifiable floors as baseline references (checking criterion scope and exceptions) — 4.5:1 contrast for normal text (SC 1.4.3), full keyboard operability (SC 2.1.1), visible focus (SC 2.4.7), and focused elements not entirely obscured by other content such as a sticky header (SC 2.4.11, Level AA) — and pair color or audio signals with a second channel.

## 4. Feedback and recovery

### Status visibility and response times

- **Rule:** Keep system status unmistakable, scaled to latency: ≤0.1 s feels instant (just show the result), ≤1 s preserves thought flow while users notice the wait and lose direct-manipulation feel, and ≤10 s is the attention limit beyond which users need progress with estimates and backgrounding (Nielsen, from Miller, 1968; Card et al., 1991). Productivity rises sharply under ~400 ms — a target, not a point where thinking breaks (Doherty Threshold; Doherty & Thadhani, IBM, 1982).
- **Signs:** Controls with no immediate reaction on click; blank screens or generic full-page spinners; long operations blocking the user with no progress or estimate; status feedback appearing far from where the user acted.
- **Fix:** Give immediate feedback where the user is already looking: use optimistic UI (with visible failure and clean rollback), structural skeletons instead of generic spinners, local progress near the triggering control, and progress with estimates plus background continuation beyond ~10 s.

### Error recovery

- **Rule:** Prevention does not eliminate every error. When one occurs, explain what happened and how to fix it in the user's language, directly beside the failing field or action, while preserving all entered work.
- **Signs:** Dead-end "Something went wrong" alerts with no next step; server errors wiping form fields; raw technical error codes as the only explanation; error messages scrolled out of sight.
- **Fix:** State the cause and concrete recovery step in plain language next to the failing control, keep all user input intact, and offer a direct correction or retry action.

### Continuity and implicit saving

- **Rule:** Survive tab switches, device switches, and unstable connections by autosaving drafts, preserving filters and scroll position, and handling offline drops in the background without losing work. Implicit saving must display live status so users trust it instead of hunting for a Save button.
- **Signs:** Lost drafts after refresh, navigation, tab switch, or timeout; list filters and scroll position resetting on return; silent autosave with no status cue; silent failure while offline.
- **Fix:** Persist drafts and view state automatically, queue or retry offline edits safely, and display visible save/sync state ("Saved 2 s ago", "Offline — will sync when back") paired with history or Undo.

### Empty states and first use

- **Rule:** Every list, panel, and search view has a no-data state that often serves as a new user's first experience. Distinguish empty from loading or error, explain what will appear there, and offer the next action.
- **Signs:** Blank panels or empty table headers that look identical to loading or error states; zero-result searches offering no way forward; first-use screens with no clear starting action.
- **Fix:** Separate loading, error, and empty states visually and semantically; explain what belongs in the view and provide the primary creation/import action ("No projects yet. Create project"); on empty search results, suggest removing filters or broadening the query.

### Probabilistic systems (AI and automation UX)

- **Rule:** Systems that suggest, classify, or generate will err, so design to calibrate trust rather than hide uncertainty. Make capabilities and limits explicit, mark suggestions and estimates, show provenance, keep correcting or undoing much faster than doing from scratch, explain *why* on demand, and avoid ill-timed interruptions (Microsoft Human-AI Guidelines, Amershi et al., CHI 2019; Google People + AI Guidebook).
- **Signs:** Generated or inferred output presented as verified fact; automated actions with no source, explanation, or easy dismiss/Undo; correcting an output taking as long as redoing it; intrusive suggestions interrupting mid-task.
- **Fix:** Label suggestions and estimates clearly, attach sources or reasoning on demand, provide fast inline edit, accept, dismiss, and Undo controls, state system limits upfront, and time interruptions to natural breaks.

## 5. Priority and validation

### Utility before aesthetics (and Aesthetic-Usability Effect)

- **Rule:** Ensure the primary flow solves the user's problem cleanly before investing in visual polish; aesthetics add clarity and trust but never excuse broken mechanics. Attractive interfaces appear easier to use and make people forgive flaws (Aesthetic-Usability Effect, Kurosu & Kashimura, 1995), which hides real defects in reviews and tests.
- **Signs:** Polished secondary screens while the main flow has blockers, dead ends, or missing recovery; approving a screen on appearance without walking its real interaction states.
- **Fix:** Rank and fix core flows and edge states first; judge interfaces by walking their actual states, never by static visual polish alone.

### Peak-End Rule

- **Rule:** People judge an experience primarily by its most intense moment and its ending, not its average (Kahneman). Invest extra care in the critical commitment step (pay, submit, publish) and the completion state.
- **Signs:** Smooth early steps ending in an ambiguous checkout/submit screen, silent completion with no confirmation, or a dead-end final view with no clear next step.
- **Fix:** Make the critical moment transparent and reassuring (clear summary and consequence) and close every flow with unmistakable confirmation of what happened and what comes next.

### Real validation (testing and data)

- **Rule:** Builders suffer from creator blindness — what seems obvious when building often stalls real users. Heuristic inspection surfaces clear defects, while unassisted user observation and real usage metrics settle genuinely uncertain design questions.
- **Signs:** Treating heuristic opinion as proof that a novel flow works; debating subjective alternatives without user evidence; saving all testing for one large late study.
- **Fix:** Propose or run small iterative sessions — about 5 users per round is Nielsen's qualitative planning reference for uncovering most usability issues in a flow, with the real gain coming from fixing and re-testing. Specify representative users, starting state, an unprompted task with think-aloud observation (showing *why* they stall, not only where), and what to watch or which product metric confirms the pattern at scale.
