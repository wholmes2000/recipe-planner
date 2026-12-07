# Recipe Planner Requirements

## 1. Product purpose

A local-first meal-planning app that reduces the weekly mental load of deciding what to cook and produces an editable shopping list. The primary weekly use case is two people choosing a configurable number of recipes, normally five, with four portions per recipe so each person has dinner and lunch the following day.

## 2. Scope and operating model

- The app runs locally on the user's laptop.
- Recipes are stored locally and remain usable without an internet connection.
- The app selects recipes from the user's stored recipe library; it does not need AI for normal filtering, variety, replacement, or shopping-list generation.
- A separate future recipe-import workflow may scrape a user-provided list of recipe websites and populate the local recipe data file; it is outside the first app release.
- Every imported recipe must retain its source URL.
- The app itself has no AI-provider dependency and must work offline.

## 3. Recipe library

Each recipe must support:

- Name, description, source URL, and optional image.
- Ingredients with quantity, unit, display text, and normalized searchable name.
- One or more carb classifications.
- One or more protein classifications.
- Tags such as vegetarian, vegan, freezer-friendly, quick, or one-pot.
- Default servings: 4.
- Preparation time, cooking time, and optional difficulty.
- Date last used/cooked, if ever.
- Number of times cooked.
- Favourite status.
- Notes and optional user edits.

Users must be able to add, edit, delete, import, export, favourite, and unfavourite recipes.

## 4. Recipe discovery and filters

Users must be able to search and filter by:

- Free-text recipe or ingredient search.
- Carb, including combinations such as “beans with quinoa” and exclusions such as “chickpeas without gnocchi”.
- Protein.
- Required ingredient(s), where at least one selected recipe must contain each required ingredient.
- Ingredients to avoid, where no selected recipe may contain an avoided ingredient.
- Favourite recipes.
- Dietary and user-defined tags.
- Optional cooking/preparation time.

The app must show a useful empty-state explanation when filters are incompatible or produce too few results.

## 5. Weekly plan generation

Users must be able to configure:

- Number of recipes for the plan; default 5.
- People are always 2 by default and are not a planning input in the first release.
- Default portions per recipe: 4.
- Required ingredients.
- Ingredients to avoid.
- Variety preference.

The generator must allow no more than two recipes per week with the same carb and no more than two recipes per week with the same protein. It should satisfy hard constraints before optimizing soft preferences. The variety algorithm must be deterministic enough to be understandable and testable.

The generated recipes must appear together in a grid.

## 6. Grid recipe controls

Each recipe tile must show:

- Recipe name, key ingredients, carb, protein, source link, and portions.
- Controls to add or subtract portions for that recipe independently.
- Favourite control.
- Accept/tick control.
- Reject/cross control.

Portions default to 4 for two people. Changing portions on a tile must scale that recipe's shopping-list quantities. The app must not perform unit conversion.

When a recipe is accepted, its tile remains in place with a green outline.

When a recipe is rejected:

- The tile remains in its grid position with a dashed outline.
- The tile shows exactly three replacement controls: `Manual`, `Auto`, and `Undo`.
- `Auto` selects a replacement from recipes satisfying the current plan requirements.
- `Manual` opens a search/filter picker so the user can choose a replacement.
- `Undo` restores the rejected recipe and its previous portion count.

The plan must not allow the same recipe to occupy two slots unless explicitly enabled later.

The shopping-list button becomes enabled only when every slot has been accepted.

## 7. Shopping list

The shopping list must:

- Aggregate matching ingredients across accepted recipes by normalized ingredient name.
- Preserve the original display units and quantities; no automatic amount conversion is required.
- Show recipe references beside each item, for example `3 red peppers (Meatball pasta: 1, Fajitas: 2)`.
- Allow each item to be edited inline. Clicking outside the input saves the edited text.
- Allow new shopping-list items to be added manually.
- Allow a user to select one or more items.
- Provide `Merge`, `Delete`, and `Add to pantry` actions that become enabled when applicable items are selected.
- Show a confirmation dialog before Merge, Delete, or Add to pantry.
- Support merging items without attempting mathematical unit conversion. If quantities are incompatible, preserve the nuance, for example `a handful + 300g`.
- Allow individual items to be removed if already owned.
- Allow copying the list to the clipboard, one item per line.
- Open a copy dialog with two actions: `Copy` and `Copy and mark recipes as cooked`.
- `Copy and mark recipes as cooked` must update each plan recipe's last-used date and cook count before copying.
- Exclude recipe tallies and references from copied text; only the editable shopping item text is copied.
- Persist shopping-list edits for the saved weekly plan.

The exact semantics of merging two items still need to be decided; see Open Decisions below.

## 8. Pantry

The app must include a Pantry tab where users can:

- View pantry items.
- Add items manually.
- Remove items.
- Add selected shopping-list items to the pantry after confirmation.
- Pantry items are excluded from the shopping list.

The pantry should store item names and optional notes. Quantity tracking is out of scope unless explicitly added later.

## 9. Week history

The app must include a History tab that:

- Shows saved weekly plans grouped by week/date.
- Shows the recipes selected for each week and their final portions.
- Shows the final edited shopping list for each week.
- Allows opening a previous plan in read-only mode.
- Records when a recipe was cooked, updating last-used date and cook count.
- Historical plans cannot be edited or copied in the first release.

## 10. Recipe import pipeline

The recipe importer is a separate future workflow, not a required in-app screen or first-release dependency.

- Input: a list of approved recipe website URLs or site patterns.
- Fetch and parse pages locally, subject to each site's terms, robots rules, and technical limits.
- It may use a local/manual extraction process to extract structured data into the recipe schema.
- Validate required fields and flag uncertain classifications for review.
- Deduplicate by canonical URL and, where possible, recipe name.
- Write or merge the result into the local recipe data file.
- Preserve source URL, import timestamp, importer version, and extraction confidence.
- Never silently overwrite a user-edited recipe.

## 11. Non-functional requirements

- Local-first operation with no account required.
- Clear separation between recipe source data, user edits, meal-plan history, pantry data, and shopping-list edits.
- JSON import/export for backup and portability, even if SQLite is used as the runtime store.
- Accessible keyboard and screen-reader controls for icons and dialogs.
- Confirmation for destructive or state-changing batch actions.
- Automated tests for filtering, variety selection, portion scaling, aggregation, merging, and history.

## 12. Open decisions before implementation

1. App format: local browser app, desktop app, or both. Recommended: local browser app first, with IndexedDB or SQLite-backed persistence.
2. Recipe quantity model: ingredient quantities need a clear schema for ranges, “to taste”, fractional values, and text-only quantities.
3. Required-ingredient semantics: must every required ingredient appear in at least one recipe, or must all appear in every recipe? Recommended: each required ingredient appears in at least one selected recipe.
4. Rejection and replacement: whether a rejected recipe may be offered again during the same planning session. Recommended: no, unless the candidate pool is exhausted.
5. Website scraping policy for the future importer: confirm the supplied sites permit automated access and decide how paywalls, JavaScript-rendered pages, and rate limits are handled.
6. Multiple ingredients with the same name but different forms: for example fresh garlic versus garlic powder. Recommended: preserve separate normalized forms unless the user explicitly merges them.

## 13. Acceptance criteria for the first usable release

- A user can import or create recipes and filter them by carb, protein, favourites, required ingredients, and avoided ingredients.
- A user can generate a configurable plan with varied recipes and see all slots at once.
- A user can adjust portions per tile, accept recipes, reject recipes, auto-replace, manually replace, and undo.
- A user can produce, edit, add to, merge, delete, pantry-save, and copy a shopping list.
- A user can view pantry contents and weekly history.
- Restarting the local app does not lose recipes, plans, pantry items, or shopping-list edits.
