# Project Development Guidelines

This document describes the development workflow, code quality practices, and conventions adopted throughout the project.

## 1. Development Workflow

Development primarily involves building and composing reusable Astro components, implementing page layouts, and managing project content through MDX files.

Changes are validated through formatting and linting checks, Astro's static analysis, production builds, and manual browser testing. Lighthouse audits are also used to evaluate performance and accessibility.

### Formatting and Linting

Code formatting is handled by **Prettier**, while static linting is performed by **ESLint**. Astro's built-in checking capabilities are used to validate the project and identify potential issues.

#### Prettier

The project uses Prettier to maintain consistent formatting across the codebase.

Relevant configuration:

- Print width of 120 characters.
- Two-space indentation.
- Astro files are formatted using the official Prettier Astro plugin.

#### ESLint

ESLint is used for static analysis and identifying potential code quality issues.

The configuration:

- Targets JavaScript and TypeScript-related file extensions (`.js`, `.mjs`, `.cjs`, `.ts`, `.mts`, `.cts`).
- Uses the recommended ESLint rules for JavaScript.
- Applies the relevant recommended configurations provided by the configured ESLint ecosystem.

### Git Workflow and Commit Conventions

**Husky** manages Git hooks, while **lint-staged** executes checks against staged files before commits are created.

The pre-commit hook runs ESLint and Prettier on staged files, helping prevent formatting inconsistencies and linting issues from entering the repository.

Commits follow the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) specification, using structured commit messages to identify the nature of each change.

### Code Style and Conventions

Code should follow consistent naming, formatting, and organizational conventions, generally aligned with the conventions of the technologies used in the project.

- **Line length:** Aim for a maximum of 120 characters per line, following Prettier's configured print width.
- **JavaScript and TypeScript:** Use camelCase for variables and functions.
- **Components:** Use PascalCase for component filenames and component identifiers.
- **CSS:** Use kebab-case for CSS classes and custom style identifiers.
- **File naming:** Use kebab-case for page, TypeScript, and tool configuration filenames where applicable.

Components and modules should have clearly defined responsibilities. Prefer separation of concerns and reusable implementations where they improve maintainability, without introducing unnecessary abstractions.

## 2. Testing and Validation

The project currently relies primarily on manual testing rather than dedicated unit or integration test suites.

This approach reflects the project's predominantly presentation-oriented architecture, where most functionality involves rendering pages, composing components, and managing visual elements.

Validation practices include:

- **Astro checks:** Static analysis and validation of the project, executed through the development workflow and CI.
- **Production builds:** Verify that the project can be successfully compiled.
- **Manual browser testing:** Verify page rendering, navigation, responsive layouts, themes, and interactive elements.
- **Browser developer tools:** Assist with inspecting layout behavior, debugging, and identifying implementation issues.
- **Lighthouse audits:** Evaluate performance, accessibility, and other relevant quality indicators.

Automated unit and integration tests may be introduced if the project develops more complex functionality that justifies dedicated test coverage.

## 3. Accessibility Expectations

The project aims to provide an accessible browsing experience through appropriate semantic HTML, descriptive alternative text, and accessible interactive elements.

Development considerations include:

- Provide meaningful alternative text for informative images.
- Use empty alternative text for purely decorative images where appropriate.
- Use semantic HTML elements according to their intended purpose.
- Ensure interactive elements have accessible names and appropriate labels.
- Apply ARIA attributes when native HTML semantics alone are insufficient.
- Evaluate color contrast and other accessibility concerns through manual inspection and Lighthouse audits.

Accessibility should be considered throughout implementation rather than treated exclusively as a final validation step.
