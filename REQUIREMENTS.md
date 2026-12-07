# Recipe Planner Requirements

## 1. Product purpose

A local-first meal-planning app that reduces the weekly mental load of deciding what to cook and produces an editable shopping list. The primary weekly use case is two people choosing a configurable number of recipes, normally five, with four portions per recipe so each person has dinner and lunch the following day.

## 2. Scope and operating model

- The app runs locally on the user's laptop.
- Recipes are stored locally and remain usable without an internet connection.
- The app selects recipes from the user's stored recipe library; it does not need AI for normal filtering, variety, replacement, or shopping-list generation.
- A separate local recipe-import tool will scrape a user-provided list of recipe websites and use an AI model to extract structured recipe data into the local recipe data file.
- Every imported recipe must retain its source URL.
- AI is optional for the app itself and must not be required for core planning functionality.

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
- Cooking frequency: frequently cooked or infrequently cooked.
- Dietary and user-defined tags.
- Optional cooking/preparation time.

The app must show a useful empty-state explanation when filters are incompatible or produce too few results.

## 5. Weekly plan generation

Users must be able to configure:

- Number of recipes for the plan; default 5.
- Number of people.
- Default portions per recipe; default 4.
- Required ingredients.
- Ingredients to avoid.
- Variety preference.

The generator should favour variety across carbs and proteins and avoid repeating recently cooked recipes. It should satisfy hard constraints before optimizing soft preferences. The variety algorithm must be deterministic enough to be understandable and testable.

The generated recipes must appear together in a grid.

## 6. Grid recipe controls

Each recipe tile must show:

- Recipe name, key ingredients, carb, protein, source link, and portions.
- Controls to add or subtract portions for that recipe independently.
- Favourite control.
- Accept/tick control.
- Reject/cross control.

Portions default to 4 and changing them must scale that recipe's shopping-list quantities. The app must not perform unit conversion.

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
- Exclude recipe tallies and references from copied text; only the editable shopping item text is copied.
- Persist shopping-list edits for the saved weekly plan.

The exact semantics of merging two items still need to be decided; see Open Decisions below.

## 8. Pantry

The app must include a Pantry tab where users can:

- View pantry items.
- Add items manually.
- Remove items.
- Add selected shopping-list items to the pantry after confirmation.
- Optionally exclude pantry items from future shopping lists.

The pantry should store item names and optional notes. Quantity tracking is out of scope unless explicitly added later.

## 9. Week history

The app must include a History tab that:

- Shows saved weekly plans grouped by week/date.
- Shows the recipes selected for each week and their final portions.
- Shows the final edited shopping list for each week.
- Allows opening a previous plan.
- Records when a recipe was cooked, updating last-used date and cook count.
- Allows copying or reusing a previous plan.

The behaviour of reopening a historical plan versus creating a copy must be defined before implementation.

## 10. Recipe import pipeline

The recipe importer is a separate local workflow, not a required in-app screen.

- Input: a list of approved recipe website URLs or site patterns.
- Fetch and parse pages locally, subject to each site's terms, robots rules, and technical limits.
- Use an AI model to extract structured data into the recipe schema.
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
3. Frequency thresholds: define “frequently” and “infrequently”, for example frequently = cooked at least 4 times or within the top 25%.
4. Required-ingredient semantics: must every required ingredient appear in at least one recipe, or must all appear in every recipe? Recommended: each required ingredient appears in at least one selected recipe.
5. Variety rules: define hard limits, such as maximum two recipes per carb/protein, versus a soft scoring preference.
6. Rejection and replacement: whether a rejected recipe may be offered again during the same planning session. Recommended: no, unless the candidate pool is exhausted.
7. Merge semantics: whether Merge creates one item with concatenated text, asks the user to edit the result, or keeps recipe provenance separately. Recommended: concatenate quantities and prompt for the resulting item text.
8. Pantry behaviour: whether pantry items are merely remembered or automatically removed from every future shopping list.
9. Cooking event: whether saving a plan marks recipes as cooked, or whether the user needs a separate “Mark as cooked” action.
10. History editing: whether reopening a week edits the original or creates a copy. Recommended: create a copy by default.
11. Importer AI provider and credentials: local model versus hosted API, and where the key is stored. Recommended: provider adapter with a local/manual review step.
12. Website scraping policy: confirm the supplied sites permit automated access and decide how paywalls, JavaScript-rendered pages, and rate limits are handled.
13. Multiple ingredients with the same name but different forms: for example fresh garlic versus garlic powder. Recommended: preserve separate normalized forms unless the user explicitly merges them.

## 13. Acceptance criteria for the first usable release

- A user can import or create recipes and filter them by carb, protein, favourites, frequency, required ingredients, and avoided ingredients.
- A user can generate a configurable plan with varied recipes and see all slots at once.
- A user can adjust portions per tile, accept recipes, reject recipes, auto-replace, manually replace, and undo.
- A user can produce, edit, add to, merge, delete, pantry-save, and copy a shopping list.
- A user can view pantry contents and weekly history.
- Restarting the local app does not lose recipes, plans, pantry items, or shopping-list edits.
