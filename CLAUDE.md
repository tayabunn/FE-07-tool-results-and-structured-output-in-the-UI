# Project Governance & Development Guidelines

This project follows strict AI-assisted development standards, verification loops, prompt engineering principles, and accessibility rules inspired by Anthropic Prompt Engineering Guidelines, Claude Code Best Practices, and the FE-06/FE-07 workflow drills.

## Prompt Engineering & Evaluation Principles (Anthropic Overview)

1. **Success Criteria & Empirical Evals**:
   - Establish clear, deterministic pass/fail evaluation criteria for all tasks (e.g. 100% passing Vitest unit tests, clean Next.js build output).
2. **Explicit Constraints & Structured Inputs**:
   - Define exact validation boundaries using Zod schemas (`z.object(...)`).
   - Include test cases for edge cases (e.g. email subaddressing aliases `user+tag@domain.com`, character length bounds).
3. **Verification Loops**:
   - Never assert success without running verification checks. Let automated checks validate implementation rather than manually guessing.

## Verification Commands

Always run these verification commands before marking a feature or fix as complete:

- **Run Unit Tests**: `npm run test` (or `npx vitest run`)
- **Typecheck & Production Build**: `npm run build`
- **Linting**: `npm run lint`
- **Dev Server**: `npm run dev`

> **Verification Rule**: Never declare success based solely on code edits. Every change must be verified with output evidence from `npm run test` or `npm run build`.

## Workflow Methodology

1. **Explore First**: Search the codebase, read relevant files, and understand existing patterns before editing.
2. **Plan**: For non-trivial features or changes touching multiple files, draft an implementation plan first.
3. **Implement**: Write clean, modular code following project style and standard abstractions.
4. **Verify**: Execute automated tests and build checks. Address root causes, not symptoms.

## Code & Quality Rules

### 1. Form & Tool Validation Rule (Zod)
- **Rule**: All forms and AI tools MUST use a validation schema library (specifically **Zod**) to parse and validate input data (`z.object({...}).safeParse(data)`).
- **Prohibited**: Ad-hoc, custom string checks (such as `email.includes('@')` or nested `if-else` presence checks) for form validation.

### 2. Automated Test Rule (Vitest)
- **Rule**: Every validation schema and core component module must have associated unit tests under `<filename>.test.ts` or `<filename>.test.tsx`.
- **Coverage**: Tests must assert both successful validations for valid payloads and validation errors for invalid payloads, including edge cases.

### 3. Accessibility & Generative UI (a11y) Rule
- **Rule**: Interactive generative UI components and tool cards must be fully accessible and announce lifecycle state changes to assistive technologies using appropriate `aria-live` and `role="status"` attributes.

# Code Style
- Use ES modules (`import`/`export`) syntax, not CommonJS (`require`).
- Use Next.js App Router conventions and Tailwind CSS v4 styling.
- Keep components modular, accessible, and performant.
