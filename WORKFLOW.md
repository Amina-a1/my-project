# AI Workflow Drill: Round 1 vs. Round 2 Comparison

## Overview
This drill evaluates the impact of prompt engineering and verification loops when directing AI coding assistants. I built a `ProfileSettingsForm` feature across two distinct branches: `round-one` (single lazy prompt) and `round-two` (precise specification with constraints and test verification).

## Prompting Strategy & Divergence

### Round 1: High-Level Vague Prompt
- **Prompt:** *"Create a user profile settings form component."*
- **Outcome:** Generates a basic form layout with loose state management. 
- **Limitations:** Missing edge-case validation, poor accessibility attributes, no explicit test coverage, and default styling choices that lacked responsive edge handling.

### Round 2: Precise Prompt with Constraints & Verification Loop
- **Prompt:** Specified exact input fields (`fullName`, `email`, `bio`, `notificationsEnabled`), controlled state hooks, inline regex email validation, bio character counters (max 200), explicit WCAG accessibility bindings (`htmlFor`, `aria-invalid`, `role="alert"`), and a unit test execution step.
- **Outcome:** Produced robust code accompanied by unit tests.

## Code Diff Analysis

1. **Accessibility (a11y):**
   - *Round 1:* Used generic `<label>` tags wrapping inputs or lacking `htmlFor` associations.
   - *Round 2:* Bound explicit `htmlFor` to input `id`s and added `aria-invalid={!!errors.email}` alongside `role="alert"` on error banners.

2. **Validation & Edge Cases:**
   - *Round 1:* Relied on native HTML browser validation (`type="email"`), missing custom client-side error states.
   - *Round 2:* Implemented live state validation for minimum length, regex matching, and dynamic character counting on `bio`.

3. **Review Effort & AI Mistakes Caught:**
   - *Review Time:* While writing the prompt for Round 2 took slightly longer upfront, reviewing Round 1 required manual additions for accessibility and validation. Round 2 took less total time end-to-end.
   - *AI Mistake Caught:* During Round 2's initial component generation, the AI initially omitted `aria-live="polite"` on the dynamic bio character counter, causing screen readers to ignore live character updates. I flagged this during review and added it to the component.

## Summary
Vague prompts result in "happy path" code that increases manual review and refactoring overhead. Precise prompting combined with a verification step guarantees accessible, production-ready components faster.