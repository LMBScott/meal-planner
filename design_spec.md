# Meal Planner Application - Design Specification

Meal Planner is a Svelte-based web application designed to streamline the creation of weekly meal plans. Meal Planner
should provide desktop and mobile UI layouts.

Python FastAPI should be used for the backend.

Postgres should be used for all databases, with SQLAlchemy used to interface with and manage the databases.

## Features

The meal planner should have the following features:

### Recipe List

The recipe list is a database of saved recipes which can be scrolled through manually, searched through via fuzzy text
matching, sorted in several standard orders e.g. alphabetical,

Recipes can be added manually via an "Add Recipe" panel, or can be imported into the database using a standard JSON
format specified in the "Recipe TOML Format" section.

Filter recipes by one or more ingredients.

### Meal Calendar

The meal calendar is a fully interactive calendar which displays the currently planned meals and allows new meals to be
added to given days. The calendar should provide buttons to switch the currently displayed time period between 1 day, 1
week, or 1 month.

Each day in the calendar should possess slots for breakfast, lunch, dinner, dessert, and snacks.

Each slot can contain any number of recipes.

### Shopping List

The shopping list feature allows the user to automatically generate a shopping list from the meal plan for a selected
time period, then view and export that shopping list in markdown format. The time period is selected using the Meal
Calendar. When the user presses the "Shopping List" button marked with an "add note" icon, the shopping list is
generated for the currently displayed period: either a day, a week, or a month. The shopping list view should allow the
user to click up/down buttons or drag to rearrage items, change the quantity of any item, or delete it entirely. It
should also be possible to separate items into sub-lists, which can be named for convenience. For example, specialty
items which need to be purchased from a specific store could be grouped into their own sub-list.

## Interface

The desktop view of the Meal Planner interface should consist of a 1/3 width sidebar on the left displaying either the
recipe or ingredients list, and the Recipe Calendar on the right occupying 2/3 of the window width.

The mobile view of the Recipe Planner should consist of a single main panel displaying the currently selected view, with
the available views being the Recipes, Ingredients, and Calendar.

### Desktop Sidebar

The sidebar in desktop mode should contain two tabs at the top, the first for the Recipe List with the text '🍝 Recipes'
and the second for ingredients, with the text '🥕 Ingredients'.

### General UI Style

#### Editor Error Messages

If the user attempts to save a recipe or ingredient in the respective editor view with one or more invalid values, the
field should be highlighted in red and an appropriate error message should be displayed below the field.

### Import Recipe

To import a recipe from a markdown file, the user clicks the "Import Recipe" button at the bottom of the recipe list.

When a markdown file is first selected, the application should validate the format of the file and provide an error
message if the recipe is not in the expected format.

If the markdown file is correctly formatted, the recipe data should be displayed in the Recipe Editor.

### Recipe Editor

The Recipe Editor view can be accessed either by importing a new recipe, or by selecting the "Edit" button with a pencil
icon on an existing recipe. When editing a recipe, the "Edit" button becomes a "Save" button with an appropriate icon.

The Recipe Editor view should allow a user to view each field of the recipe and modify its values.

#### Recipe Icon

The recipe icon is an emoji appearing next to the recipe. Defaults to '🍝'. The icon can be clicked to open an emoji
picker menu. It is not possible to select a blank icon.

#### Recipe Name

The recipe name should be an editable text field. Blank recipe names are not allowed.

#### Ingredients Section

The "Ingredients" section of the recipe should consist of a series of ingredient list items grouped as a main list, with
optional sub-lists displayed under sub-headings.

The order of each ingredient can be rearranged by dragging, or by using the up/down buttons on each ingredient.

The user should be able to press a button with an appropriate icon to the right of the ingredients section header to
"Add Sub-List", causing a text entry field to appear at the bottom of the ingredients list allowing the user to enter a
name for the sub list. Ingredient items can be dragged to the sub-list.

The main ingredients list and all sub-lists should display an "Add Ingredient" button at the bottom which allows a new
blank ingredient item to be added to the list.

##### Ingredients Items

Each ingredient list item includes the following UI elements from left to right:

- Stacked up/down buttons which can be clicked to move the item one position up or down in the list
  - If the ingredient is at the top or bottom of its respective list, the up or down button should be disabled
    appropriately
- A quantity selector, either:
  - 2-decimal place number entry field if the selected unit type is "decimal"
  - Dropdown box containing fractional quantities between 1/8 and 5, in increments of 1/8, if the selected unit type is
  "fractional" or if no unit is selected.
- A dropdown to select an optional unit (value may be a literal quantity, defaults to blank)
- Emoji representing the ingredient, which can be selected and edited using an emoji picker menu.
- A text entry field for an ingredient name.
  - When selecting the ingredient name entry field, a list should appear containing all ingredients currently in
    the ingredients database in alphabetical order. As text is entered into the field, the list should be fuzzy-filtered
    based on the entered text.
- A "Delete" button with a trash can icon allowing the ingredient to be deleted from the list

### Ingredients Editor

The Ingredients Editor can be viewed

## Ingredients Database

The ingredients database stores the list of all ingredients defined across all stored recipes. Each ingredient should
have the following properties:

- Name (case-insensitive)
- Icon: emoji stored as a utf8 character code
- Purchased from: Name of specific store, store category e.g. "Asian Market", defaults to "Anywhere"
- Base quantity: The minimum standard quantity of the ingredient e.g. 100g, 100ml, 1tsp
- Macronutrient breakdown: List of standard macronutrients per base quantity of ingredient.

## Units

The following units, with their associated abbreviations and types, should be available for recipe ingredients:

- Teaspoons: Tsp, volume, fractional
- Tablespoons: Tbsp, volume, fractional
- Cups: Cup, volume, fractional
- Milliliters: ml, volume, decimal
- Liters: L, volume, decimal
- Ounces: Oz, volume, decimal
- Grams: g, mass, decimal
- Kilograms: kg, mass, decimal
- Pounds: lb, mass, decimal

## Recipe Markdown format

Each recipe markdown file should have the following structure:

```markdown
# {recipe name}

## Icon
{(Optional) Emoji representing the recipe, can be left blank, defaults to '🍝' if blank when importing}

## Star Rating
{(optional) user-defined rating between 0 (unrated) and 5, defaults to 0 (unrated) when importing}

## Source
{url to or name of source}

## Serves
{number of servings}

## Prep Time
{number of hours/minutes required for preparation in the format 00h00m, set to zero if unknown}

## Cook Time
{number of hours/minutes required for cooking in the format 00h00m, set to zero if unknown}

## Tags
{recipe tags e.g. quick, vegetarian, Japanese, Indian}

## Ingredients
{list of recipe ingredients, with optional sub-lists for separate dish components}

## Recipe
{numbered steps of recipe, with optional sub-lists for separate dish components}

## Notes
{Any user-defined notes on the recipe, defaults to blank}
```
