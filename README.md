# Does "Healthy" Really Mean Healthy?

**Estimating Recipe Calories from Ingredients**

by Arjun Johal

---

## Introduction

When home cooks look for something to make, many of them filter by labels like **"healthy"** or **"low-calorie"**. On recipe sites like [food.com](https://www.food.com/), these labels are tags that the person posting the recipe picks. Nobody checks them against the recipe's actual nutrition. Most recipes posted online also don't come with a nutrition label, so a cook usually has no easy way to know how many calories a dish has before making it.

This project uses two datasets of recipes and reviews scraped from food.com to answer one question:

> **Are recipes tagged "healthy" actually healthier than other recipes?**

I answer it in two ways. First, I compare the nutrition of healthy-tagged recipes with all other recipes: calories, fat, sugar, and protein. Second, I build a model that estimates a recipe's calories using only what its author writes when posting it (the ingredients, the steps, the tags, and the cooking time). That lets me check whether the "healthy" tag tells us anything about calories that the ingredient list doesn't already.

### Why this matters

- **The tag is common.** 16,024 recipes, about **19%** of the dataset, are tagged healthy. Many people rely on it to choose what to cook.
- **The tag is never checked.** If "healthy" just means "the author thinks so," readers could be choosing recipes based on a label that doesn't match what's in the dish.
- **Most recipes online have no nutrition information.** A model that estimates calories from a plain ingredient list could give cooks a more reliable guide than the author's own tags.

### The data

The data comes in two files:

| Dataset | Rows | What each row is |
|---|---|---|
| `RAW_recipes.csv` | **83,782** | One recipe |
| `interactions.csv` | **731,927** | One review of a recipe |

The two are joined on recipe ID so each recipe can be given an average rating.

### Relevant columns

**From `RAW_recipes.csv`:**

| Column | Description |
|---|---|
| `name` | The recipe's name |
| `id` | The recipe's unique ID |
| `minutes` | How many minutes the recipe takes to prepare |
| `tags` | Food.com tags for the recipe, such as `'healthy'`, `'low-calorie'`, `'desserts'`, and `'main-dish'`. This is where the "healthy" label comes from: a recipe counts as healthy if it has the `'healthy'` or `'healthy-2'` tag. |
| `nutrition` | Nutrition information, stored as a list of seven numbers: `[calories, total fat (PDV), sugar (PDV), sodium (PDV), protein (PDV), saturated fat (PDV), carbohydrates (PDV)]`. PDV means "percent of daily value." Calories are per serving. |
| `n_steps` | The number of steps in the recipe |
| `steps` | The text of each step, in order |
| `ingredients` | The list of ingredients |
| `n_ingredients` | The number of ingredients |

**From `interactions.csv`:**

| Column | Description |
|---|---|
| `recipe_id` | The ID of the recipe being reviewed. It matches `id` in the recipes data. |
| `rating` | The star rating the reviewer gave, from 1 to 5. A 0 means the reviewer left no star rating. |

The most important column for the question is `nutrition`, which I split into seven separate columns (`calories`, `total_fat_pdv`, `sugar_pdv`, and so on) during data cleaning. `tags` defines which recipes are "healthy," and `ingredients`, `steps`, `name`, `minutes`, and the step and ingredient counts are the information available to the calorie model.
