# CLAUDE.md - Capstone Project Guidelines

## Project Stack
* Frontend: Vanilla HTML5, CSS3 (using modern layouts like Flexbox and Grid)
* Build Tools: Node.js (LTS)

## Code Styling & Conventions
* Write clean, semantic, and accessible HTML.
* Organize CSS using logical groupings (Variables -> Reset -> Layout -> Components).
* Keep JS modular and use ES6+ syntax.

## Development Commands
* Install dependencies (if added later): `npm install`
## Form & Component Rules

1. **Strict Form Control & Validation:** 
   Forms must use controlled React state or standard validation schemas (e.g., regex checks for email, explicit min/max length constraints) with inline error messages. Uncontrolled inputs without validation are not permitted.

2. **Explicit Accessibility Standards (WCAG):** 
   Every input element must have a strictly linked `<label htmlFor="field-id">`. Dynamic error messages must include `role="alert"` or `aria-live="polite"`, and inputs with active errors must set `aria-invalid="true"`.

3. **Verification Before Merge:** 
   Every new component feature must include a corresponding unit test file or verification step verifying both the successful "happy path" state and edge-case error states before committing to a branch.