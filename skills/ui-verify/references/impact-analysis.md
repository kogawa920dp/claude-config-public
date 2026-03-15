# Impact Analysis Reference

Detailed rules for categorizing code changes and mapping them to UI impact areas.

## Table of Contents

- [File-Type Impact Map](#file-type-impact-map)
- [Dependency Tracing Procedure](#dependency-tracing-procedure)
- [Common Indirect Impact Patterns](#common-indirect-impact-patterns)
- [Step Minimization Examples](#step-minimization-examples)

## File-Type Impact Map

### Backend (Python/Node/etc.)

| File pattern | UI impact level | What to check |
|---|---|---|
| Route handler (GET page) | HIGH — page rendering | Page loads correctly, data displays properly |
| Route handler (POST/PUT/DELETE) | HIGH — form/action result | Submit works, response renders, error states |
| Route handler (htmx partial) | HIGH — dynamic update | Partial swaps correctly into target element |
| Service layer (business logic) | MEDIUM — depends on callers | Follow call chain to affected routes |
| Data model / schema change | MEDIUM — forms and displays | Field display, form validation, required fields |
| Middleware / auth | HIGH — cross-cutting | All protected pages still accessible, redirects work |
| State / session management | HIGH — cross-page | State persists across navigation, concurrent tabs |
| Config / env | LOW unless feature flags | Features toggle correctly |
| Test files only | NONE | No UI verification needed |

### Frontend (HTML/Templates)

| File pattern | UI impact level | What to check |
|---|---|---|
| Page template (full page) | HIGH | Page renders, layout intact, data binds |
| Partial / component template | HIGH — multiple consumers | All pages including this partial |
| Layout / base template | CRITICAL — all pages | Every page using that layout |
| Form template | HIGH | Submit, validation messages, field states |
| Modal / dialog template | HIGH | Open, interact, close, backdrop behavior |

### Frontend (CSS)

| File pattern | UI impact level | What to check |
|---|---|---|
| Component-scoped CSS | MEDIUM | That component on its page |
| Page-scoped CSS | MEDIUM | That page at different viewport sizes |
| Global / shared CSS | HIGH — all pages | Spot-check representative pages |
| Animation / transition CSS | MEDIUM | Trigger animation, verify timing |
| Media query changes | HIGH | Test at affected breakpoints |

### Frontend (JavaScript)

| File pattern | UI impact level | What to check |
|---|---|---|
| Page-specific JS | HIGH | All interactions on that page |
| Shared utility / module | HIGH — all consumers | Every page importing that module |
| Event handler changes | HIGH | Trigger the event, verify response |
| State management (Alpine store, etc.) | HIGH — cross-component | All components reading that state |
| Third-party lib upgrade | MEDIUM | Features using that library |

## Dependency Tracing Procedure

When a changed file might have indirect impact, trace its consumers:

### 1. Python imports

```bash
# Find all files importing from the changed module
grep -r "from changed_module import" src/
grep -r "import changed_module" src/
```

### 2. Template includes

```bash
# Jinja2 / Django templates
grep -r "include.*template_name" src/templates/
grep -r "extends.*base_template" src/templates/
```

### 3. CSS class usage

```bash
# Find HTML/JS files using a changed CSS class
grep -r "class-name" src/templates/ src/static/js/
```

### 4. JS module imports

```bash
# Find all importers of a changed JS module
grep -r "import.*from.*module" src/static/js/
grep -r "require.*module" src/static/js/
```

### 5. State key usage

```bash
# Find all readers/writers of a state key (e.g., Alpine.store)
grep -r "store_name\.\|Alpine\.store" src/static/js/ src/templates/
```

## Backend-Only Changes That Require Frontend Verification

Even when no frontend files (HTML/CSS/JS) are changed, these backend changes **require UI verification** because the frontend silently depends on their output:

| Backend change | Why frontend breaks | Priority |
| --- | --- | --- |
| API response dict key renamed/removed | Template `{{ var }}` or JS `data.key` renders blank/undefined | **High** |
| Return type changed (e.g., string → list) | Template filter or JS logic produces unexpected output | **High** |
| Redirect target changed | User lands on wrong page or sees 404 | **High** |
| Error response format changed | Frontend error handler doesn't catch/display error | **High** |
| New required field added to form processing | Existing forms missing the field get rejected | **High** |
| Query/sort order changed | List/table displays items in unexpected order | **Mid** |
| Pagination logic changed | Page counts, "next" links, or infinite scroll breaks | **Mid** |
| Default value changed | UI shows different initial state than expected | **Mid** |
| Logging/timing change only | No UI impact | **None** |
| Internal variable rename (same output) | No UI impact | **None** |

**Decision flowchart for backend changes:**

1. Does the change alter the **data shape** returned to a template or API consumer? → **High**
2. Does the change alter **which template** is rendered or **redirect behavior**? → **High**
3. Does the change alter **business logic** that affects what data is displayed (filtering, sorting, defaults)? → **Mid**
4. Does the change only affect internal processing with **identical external behavior**? → **None**

## Common Indirect Impact Patterns

These patterns frequently cause unexpected UI issues. Always check for them:

### 1. Shared CSS class rename/removal
Changed file: `styles.css` (removed `.card-active`)
Indirect: Any template using `.card-active` loses styling — grep all templates.

### 2. Service return type change
Changed file: `user_service.py` (changed return dict keys)
Indirect: All route handlers using that service may render wrong data — follow all callers.

### 3. Shared JS utility behavior change
Changed file: `utils.js` (changed `formatDate()` behavior)
Indirect: Every page calling `formatDate()` displays dates differently — grep all consumers.

### 4. State shape change
Changed file: `state.py` (renamed state field)
Indirect: All templates/JS reading that field show undefined — grep state key usage.

### 5. Base template modification
Changed file: `base.html` (changed nav structure)
Indirect: Every page inheriting `base.html` has changed navigation — check representative pages.

### 6. Form validation rule change
Changed file: `validation.py` (tightened email regex)
Indirect: All forms submitting email may now reject previously-valid input — test each form.

## Step Minimization Examples

### Example 1: Route handler + template + CSS change (same page)

Bad (3 separate steps):
1. Navigate to /editor, check page loads
2. Navigate to /editor, check button styling
3. Navigate to /editor, check form submission

Good (1 combined step):
1. Navigate to /editor → verify page layout and button styling → submit form → verify result

### Example 2: Shared component change affecting 3 pages

Bad (3 separate visits):
1. Go to /page-a, check sidebar
2. Go to /page-b, check sidebar
3. Go to /page-c, check sidebar

Good (1 flow that naturally visits all 3):
1. Start at /page-a (verify sidebar) → click nav link to /page-b (verify sidebar) → use breadcrumb to /page-c (verify sidebar)

### Example 3: State management change with CRUD operations

Bad (4 separate scenarios):
1. Create an item, check state
2. Read item list, check state
3. Update an item, check state
4. Delete an item, check state

Good (1 CRUD flow):
1. Create item → verify it appears in list → edit it → verify update shows → delete it → verify removal. This single flow covers all state transitions.

### Example 4: No UI impact

Changes: Renamed internal variable in test helper, added type hints to service.

Output:
> UI/UX確認は不要です。理由: テストヘルパーの内部変数名変更と型ヒント追加のみ。ルート・テンプレート・JS・CSSへの変更なし。
