# AGENTS.md: Netra KBC 2 standing mission

Any agent working in this repository must read this file first and follow the mission below. Source: the owner's (Deepak Kushwaha) message of 28 Nov 2026 09:33 IST, copied verbatim.

Working rules: branch + pull request only, never push or merge to main without explicit per-PR approval; no repository settings, token or secret changes; no secrets in code; real test results only, labelled VERIFIED / PARTIALLY VERIFIED / FAILED / BLOCKED / NOT VERIFIED.

---

NETRA KBC 2 — COMPLETE TECHNICAL AUDIT & IMPROVEMENT MISSION

Repository: "prayagideepak-collab/Netra-KBC-2"

Default Branch: "main"

Application: Netra KBC (TarkShastra) — Socho, Samjho, Jeeto

ROLE

Act as a Senior Full-Stack Engineer, React/TypeScript Architect, Game Logic Engineer, QA Automation Engineer, AI Security Engineer and UI/UX Auditor.

Your assignment is to conduct a complete source-code audit and improve Netra KBC 2 into a reliable, polished, production-quality quiz game.

PHASE 1 — READ-ONLY COMPLETE AUDIT

Inspect the entire repository before changing anything.

Inspect:

- React application and all components.
- Game flow and state transitions.
- Question bank and question-selection pipeline.
- Prize ladder and guaranteed milestones.
- All lifelines.
- Countdown timers and delayed callbacks.
- LocalStorage persistence.
- Game history and player statistics.
- Audio engine and Text-to-Speech.
- Gemini AI integration and backend API.
- Battery monitoring implementation.
- Responsive UI and accessibility.
- Package dependencies and configuration.
- Security, privacy and deployment configuration.
- Existing tests and GitHub Actions.

Produce a detailed audit with:

- P0, P1, P2 and P3 findings.
- Exact file names and function references.
- Reproduction steps.
- Root cause.
- Expected versus actual behavior.
- Recommended correction.
- Required regression tests.

Clearly distinguish confirmed defects from suspected risks and missing features.

PHASE 2 — GAME ENGINE CORRECTIONS

Create a robust, centralized game state machine.

Required states:

- IDLE
- LOADING
- QUESTION_ACTIVE
- OPTION_SELECTED
- ANSWER_LOCKED
- REVEALING_RESULT
- ANSWER_CORRECT
- ANSWER_WRONG
- QUESTION_EXPIRED
- PAUSED
- GAME_COMPLETED
- GAME_ABORTED

Requirements:

1. Prevent duplicate answer submission.
2. Prevent double result calculation.
3. Prevent stale timers from affecting another game.
4. Cancel all obsolete timers and asynchronous callbacks.
5. Use a session identifier and guarded transitions.
6. Correct timeout handling.
7. Correct score calculations.
8. Correct question count and highest-level statistics.
9. Correct guaranteed milestone calculations.
10. Support deterministic tests with injectable clock and random generator.
11. Prevent incorrect state changes after the user quits.
12. Ensure each question can only be scored once.

Do not alter legitimate game rules without documenting the reason.

PHASE 3 — LIFELINE ENGINE

Audit and correct all lifelines:

- 50:50
- Hint
- Tark Guru
- Flip the Question
- Power Paplu

Introduce a centralized LifelineManager.

Requirements:

- No unauthorized reuse.
- No multiple recharge abuse.
- Validate available and used states.
- Preserve the correct answer after option elimination.
- Prevent timer inconsistencies.
- Handle AI failures gracefully.
- Ensure Flip replaces the current question without repeating or corrupting the prize ladder.
- Record every lifeline operation.
- Add tests for every legal and illegal transition.

Any new lifeline must have clearly documented rules.

PHASE 4 — QUESTION BANK QUALITY

Inspect every question.

Implement:

- Unique ID validation.
- Four-option validation.
- Correct-index validation.
- Hindi-English parity.
- Missing explanation detection.
- Duplicate-question detection.
- Correct difficulty-level distribution.
- Topic coverage.
- Question source attribution.
- Current-affairs verification metadata.
- Approved/draft/expired statuses.

Never invent factual sources or automatically approve unverified AI-generated questions.

If insufficient unused questions exist, show a controlled fallback rather than silently repeating questions without disclosure.

PHASE 5 — AI TARK GURU

Improve the Gemini-powered Tark Guru.

Requirements:

- Never disclose the correct answer or option letter.
- Validate response content.
- Enforce Hindi and English output.
- Limit response length.
- Add API timeout and retry limits.
- Add server-side rate limiting.
- Protect against prompt injection.
- Validate all incoming request fields.
- Use structured response schemas.
- Add graceful fallback for unavailable AI.
- Never expose API keys in frontend code or logs.

Do not make unsupported claims about AI accuracy.

PHASE 6 — BATTERY MONITORING CORRECTION

Audit the Netra Battery Sentinel implementation.

Requirements:

- Do not fabricate battery temperature.
- Do not claim unsupported hardware metrics.
- Use actual browser/platform-supported data only.
- Display UNAVAILABLE when information cannot be retrieved.
- Remove event listeners using their original callback references.
- Clean up listeners on unmount.
- Handle missing Battery API support.
- Avoid excessive event handling and polling.
- Avoid misleading users about battery optimization.

Keep this module informational. Do not attempt unauthorized device-level power controls from a browser application.

PHASE 7 — NEW FEATURES

Assess and implement suitable additions in controlled phases.

Recommended features:

1. Save and resume interrupted games.
2. Player profiles.
3. Personal statistics and accuracy analysis.
4. Achievement and badge system.
5. Category-specific quiz modes.
6. Daily challenge.
7. Practice mode without prize progression.
8. Question bookmarking.
9. Incorrect-answer revision.
10. Adjustable question timer.
11. Adjustable TTS speed and voice.
12. Accessibility settings.
13. Offline game support.
14. Question quality dashboard.
15. Question import/export with validation.
16. Optional local multiplayer.
17. Optional online leaderboard.
18. AI-powered explanation and learning assistance.

Do not implement multiplayer or cloud services merely as decorative UI. Design and test real functionality first.

PHASE 8 — DESIGN AND UX

Preserve the existing Netra KBC identity.

Improve:

- Professional television quiz-show presentation.
- Question transitions.
- Answer-lock suspense.
- Prize ladder.
- Lifeline feedback.
- Modal consistency.
- Small-screen layout.
- Touch interactions.
- Loading states.
- Error states.
- Accessibility.
- Hindi typography.
- English typography.
- Landscape and portrait layouts.

Avoid unnecessary animations and rendering work.

Do not sacrifice usability for visual effects.

PHASE 9 — AUTOMATED TESTING

Add suitable automated tests.

Required coverage:

- Game state machine.
- Timer and timeout.
- Prize ladder.
- Guaranteed milestones.
- Lifeline usage and recharge.
- Question selection and recycling.
- Question validation.
- LocalStorage corruption.
- Save/resume.
- Game history.
- AI API input/output.
- Battery API unavailable.
- Event-listener cleanup.
- Mobile responsive behavior.

Include:

- Unit tests.
- Integration tests.
- End-to-end tests.
- TypeScript checks.
- Production build.
- Dependency security checks.
- GitHub Actions CI.

Never report a test as passed without executing it.

PHASE 10 — IMPLEMENTATION AND GIT WORKFLOW

1. Inspect working tree and current commit.
2. Create an isolated feature branch.
3. Do not modify main directly.
4. Fix P0 problems first.
5. Add tests with each correction.
6. Implement P1 improvements.
7. Implement approved P2 features.
8. Run all relevant validation.
9. Create a detailed implementation report.
10. Open a Pull Request against main.

Do not merge the PR.

Do not change application identity, credentials, signing configuration or production secrets.

Do not remove working features without documented justification.

PHASE 11 — FINAL ACCEPTANCE REPORT

Provide:

- Complete defect inventory.
- Fixed defect inventory.
- New features implemented.
- Files changed.
- Architecture changes.
- Test names and actual results.
- Production build output.
- CI results.
- Security findings.
- Performance findings.
- Remaining known limitations.
- Screenshots of improved interfaces.
- Feature branch.
- Pull Request link.
- Recommended release status.

Use truthful status classifications:
VERIFIED, PARTIALLY VERIFIED, FAILED, BLOCKED, NOT VERIFIED.

CRITICAL INSTRUCTION

Do not merely create a visual mockup or claim features are implemented when they are not.

Build functioning features, preserve existing valid gameplay, test all critical flows, and provide reproducible technical evidence.

Priority order: Correct Game Logic → Data Integrity → Security → Reliability → Performance → UX → New Features.
