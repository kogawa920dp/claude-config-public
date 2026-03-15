# Analysis Criteria

## Table of Contents

1. [Bloat & Over-Engineering](#bloat--over-engineering)
2. [Duplication & Consolidation (DRY)](#duplication--consolidation)
3. [Responsibility & Cohesion (SRP)](#responsibility--cohesion)
4. [Dead Code & Unused Dependencies](#dead-code--unused-dependencies)
5. [Naming & Readability](#naming--readability)
6. [Test Quality](#test-quality)
7. [Inconsistency](#inconsistency)
8. [CLAUDE.md Compliance](#claudemd-compliance)

---

## Bloat & Over-Engineering

Detect unnecessary complexity (KISS) that adds maintenance burden without proportional value. This includes YAGNI violations — code built for hypothetical future needs that don't exist yet.

**Patterns to flag:**

- Abstractions used by only one caller (premature generalization)
- Wrapper classes/functions that add no logic, just delegation
- Feature flags or configuration for non-varying behavior
- Inheritance hierarchies where composition would be simpler
- Generic type parameters used with only one concrete type
- Builder/Factory patterns for objects with few fields
- "Utils" or "Helpers" modules that grew into dumping grounds
- Middleware/decorator chains where inline code would be clearer
- Plugin/extension points with no current plugins (speculative extensibility)
- Parameters, options, or modes that exist "just in case" but have only one caller or one value
- Interfaces/protocols/ABCs with a single implementation and no test doubles
- Overly generic solutions to specific problems (e.g., general-purpose event bus for 2 events)

**YAGNI distinction:** Extensibility-*ready* design (clean interfaces, low coupling) is good. Extensibility-*implemented* features (plugin loaders, unused hooks, speculative parameters) without current consumers are waste. The question is: "Does any existing code path actually use this flexibility?"

**Judgment guideline:** Three similar lines of code are better than a premature abstraction. Flag abstractions only when they clearly add cognitive overhead without reuse benefit.

## Duplication & Consolidation (DRY)

Identify repeated patterns that increase maintenance cost.

**Patterns to flag:**

- Near-identical functions differing only in a parameter
- Copy-pasted error handling or validation logic
- Repeated data transformation pipelines
- Similar API endpoint handlers with shared boilerplate
- Test setup code duplicated across test files

**Judgment guideline:** Only flag duplication when consolidation would reduce total complexity. Two similar 5-line blocks may be fine; two similar 30-line blocks probably aren't.

## Responsibility & Cohesion (SRP)

Detect modules/classes doing too much or too little.

**Patterns to flag:**

- Files exceeding ~300 lines (investigate if splittable)
- Classes with methods that don't share state
- Modules mixing IO, business logic, and presentation
- Functions with more than 4-5 parameters (suggests bundling or splitting)
- God objects that know about too many other modules

**Judgment guideline:** Splitting should reduce cognitive load. Don't split just to hit a line count target.

## Dead Code & Unused Dependencies

Identify code that serves no current purpose.

**Patterns to flag:**

- Unreachable code paths (after return, impossible conditions)
- Commented-out code blocks (should be removed or restored)
- Unused imports, variables, functions, classes
- Dependencies in requirements/pyproject.toml not imported anywhere
- API endpoints with no callers (check frontend too)
- Configuration options that are never read

**Judgment guideline:** Verify with grep/search before flagging. Something may look unused but be called dynamically or via reflection.

## Naming & Readability

Identify names that obscure intent.

**Patterns to flag:**

- Single-letter variables outside of trivial loops
- Abbreviations that aren't universally understood in the domain
- Boolean names that don't read as questions (`flag` vs `is_active`)
- Functions whose name doesn't match their side effects
- Inconsistent naming conventions within the same module

**Judgment guideline:** Only flag names that actively cause confusion. Don't enforce style preferences beyond what CLAUDE.md specifies.

## Test Quality

Detect tests that are fragile, unclear, or provide false confidence.

**Patterns to flag:**

- Tests asserting implementation details rather than behavior
- Excessive mocking that makes tests tautological
- Test files larger than the code they test
- Missing edge case coverage for critical paths
- Test helpers that are more complex than the tests themselves
- Duplicated test setup that should use fixtures/conftest

**Judgment guideline:** Tests should be easy to understand and modify. Complexity in tests is a stronger smell than in production code.

## Inconsistency

Detect mixed patterns within the same codebase.

**Patterns to flag:**

- Mixed error handling strategies (exceptions vs return codes)
- Inconsistent data validation approaches
- Some modules using pattern A, others using pattern B for same purpose
- Mixed async/sync patterns where one would suffice
- Inconsistent file/module organization

**Judgment guideline:** Consistency matters more than which specific pattern is chosen. Flag the minority pattern for migration to the majority.

## API Design (RESTful Principles)

Detect API endpoints that violate RESTful conventions, leading to inconsistent or confusing interfaces.

**Patterns to flag:**

- Non-resource-oriented URLs (e.g., `/getUsers`, `/createOrder` instead of `GET /users`, `POST /orders`)
- Incorrect HTTP method usage (e.g., `POST` for retrieval, `GET` for state changes)
- Inconsistent response structures across endpoints (e.g., some return `{ data: ... }`, others return raw arrays)
- Missing or inappropriate HTTP status codes (e.g., always returning 200, using 200 for creation instead of 201)
- Verb-based URLs instead of noun-based resource naming
- Inconsistent pluralization (e.g., `/user/1` vs `/orders/1`)
- Nested resource URLs that are too deep (more than 2 levels: `/a/1/b/2/c/3`)
- Missing pagination for list endpoints that could return large result sets
- Inconsistent error response format across endpoints

**Judgment guideline:** Focus on consistency and usability. If the project uses a non-REST convention intentionally and consistently (e.g., GraphQL, RPC-style), don't flag it. Only flag when REST is the intended pattern but is applied inconsistently.

## CLAUDE.md Compliance

Check adherence to project-specific rules defined in CLAUDE.md.

**Process:**

1. Read all CLAUDE.md files in the project (root, `.claude/`, nested)
2. Extract explicit rules and conventions
3. Scan codebase for violations
4. Prioritize violations of design decisions over style preferences

**Common CLAUDE.md rule categories:**

- Type system choices (e.g., dataclass vs Pydantic boundaries)
- Architecture boundaries (e.g., which modules can import which)
- Technology constraints (e.g., specific libraries for specific tasks)
- Naming conventions and language preferences
- Testing strategies and coverage requirements

---

## Severity Classification

Classify each finding:

| Severity | Description | Criteria |
|----------|-------------|----------|
| **high** | Active maintenance burden or bug risk | Causes confusion, blocks changes, or risks regressions |
| **medium** | Unnecessary complexity worth addressing | Adds cognitive load but isn't actively harmful |
| **low** | Minor improvement opportunity | Nice-to-have cleanup, no urgency |

## Issue Granularity Guidelines

- **One issue per cohesive change**: Group related findings that would naturally be fixed together in one PR. If two findings touch the same files or must be refactored simultaneously, they belong in the same issue
- **Avoid mega-issues**: If an issue touches more than 5 files or has more than 5 sub-tasks, split it
- **Avoid micro-issues**: Don't create an issue for renaming a single variable unless it's genuinely confusing
- **Cover all findings**: Every approved finding must be tracked in an issue — do not silently omit items. If multiple findings are grouped into one issue, list each original finding in the issue body
- **Include context**: Each issue should explain WHY it matters, not just WHAT to change
- **Estimate scope**: Indicate affected files and approximate effort (small/medium/large)
