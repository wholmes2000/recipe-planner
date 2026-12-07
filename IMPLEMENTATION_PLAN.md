# Recipe Planner Implementation Plan

## Recommended architecture

Build a local-first web application with a separate importer CLI.

- Frontend: React + TypeScript + Vite.
- Runtime persistence: IndexedDB through a small repository layer, or SQLite if the app is packaged with Tauri.
- Styling: component-level CSS with a responsive grid layout.
- Validation: Zod schemas shared by the app and importer.
- Tests: Vitest for domain logic and Playwright for the main user flows.
- Future importer: separate Node/TypeScript CLI using an HTML parser and JSON-LD extraction first; AI/local-model extraction is out of scope for the first app release.
- Backup: JSON export/import of the complete local data model.

Keep the domain logic independent from React so it can be tested without a browser:

```text
src/
  domain/
    recipe.ts
    filters.ts
    plan-generator.ts
    portions.ts
    shopping-list.ts
    pantry.ts
    history.ts
  storage/
    repository.ts
    migrations.ts
  features/
    planning/
    recipes/
    shopping-list/
    pantry/
    history/
  components/
  app/
importer/
  fetch-pages.ts
  extract-jsonld.ts
  extract-with-ai.ts
  validate-and-review.ts
  write-library.ts
```

## Delivery phases

### Phase 1: Foundation and data model

1. Initialize the TypeScript application and test setup.
2. Define schemas for recipes, ingredients, pantry items, plans, shopping-list items, and history.
3. Implement repository interfaces and local persistence.
4. Add JSON export/import and schema versioning.
5. Seed the app with a small sample recipe library.

### Phase 2: Recipe library

1. Build recipe list, search, create, edit, delete, and detail views.
2. Add carb/protein classifications, tags, favourite status, last-used date, and cook count.
3. Add favourite filters.
4. Add ingredient normalization while preserving original display text.

### Phase 3: Planning engine

1. Implement hard filters for required and avoided ingredients.
2. Implement candidate selection and deterministic variety scoring.
3. Add configurable recipe count with two people and four default portions per recipe.
4. Enforce no more than two recipes per week with the same carb or protein.
5. Exclude duplicate recipes and recently rejected candidates according to the agreed rules.
6. Add tests for constraint satisfaction and candidate exhaustion.

### Phase 4: Plan grid and replacement workflow

1. Build the all-at-once recipe grid.
2. Add per-tile portion controls, favourite control, accept, and reject.
3. Add the dashed rejected state with Manual, Auto, and Undo.
4. Implement automatic replacement.
5. Implement manual replacement search.
6. Enable shopping-list generation only after all slots are accepted.

### Phase 5: Shopping list

1. Aggregate quantities without unit conversion.
2. Preserve recipe provenance for display only.
3. Add inline editing with blur-save.
4. Add manual item creation.
5. Add selection, confirmation dialogs, Delete, Merge, and Add to pantry.
6. Implement nuanced merge text such as `a handful + 300g`.
7. Add a copy dialog with Copy and Copy-and-mark-cooked actions; exclude provenance from copied text.

### Phase 6: Pantry and history

1. Build the Pantry tab and pantry item CRUD.
2. Implement pantry action from the shopping list.
3. Save finalized plans by week/date.
4. Build the History tab.
5. Make historical plans read-only.
6. Update recipe last-used and cook-count fields when a plan is marked cooked.

### Phase 7: Recipe importer

1. Accept a URL list and site configuration.
2. Fetch pages with rate limits and clear error reporting.
3. Extract schema.org JSON-LD before any optional local/manual extraction.
4. Validate and normalize the result.
5. Produce a review file or review screen for uncertain fields.
6. Merge approved recipes into the local library without overwriting user edits.

### Phase 8: Quality and packaging

1. Add end-to-end tests for the weekly planning flow.
2. Test persistence after restart and JSON backup/restore.
3. Test keyboard navigation and accessible dialogs.
4. Add error handling for unavailable pages, malformed recipes, empty candidate pools, and clipboard failure.
5. Package as a local desktop app only if the browser version's persistence and file access are insufficient.

## Suggested implementation order for the first usable slice

Recipe schemas → local persistence → recipe library → filters → plan generator → grid accept/reject flow → portion scaling → shopping list → pantry → read-only history → importer.

The importer should come after the core app because it depends on the finalized recipe schema and because manually seeded recipes make the user experience testable earlier.

## Key technical rules

- Treat hard constraints and user exclusions as non-negotiable.
- Keep original ingredient display text alongside normalized search fields.
- Do not convert units automatically.
- Keep recipe provenance separate from copied shopping-list text.
- Store plan-time portions separately from a recipe's default servings.
- Record user edits rather than replacing imported source data.
- Keep any future importer output reviewable and never trust extracted data without schema validation.
