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

---

## Data Cleaning and Exploratory Data Analysis

### Data cleaning

Each cleaning step below responds to something about how the data was produced. People post recipes to food.com and fill in the name, ingredients, steps, cooking time, and tags themselves. The site attaches a nutrition label, and other users leave reviews. The data was then scraped and saved to CSV files.

1. **Merged recipes with reviews and turned ratings of 0 into missing values.** I left-joined the recipes onto the reviews by recipe ID so I could compute each recipe's average rating. On food.com the lowest star rating is 1. A rating of 0 means the reviewer wrote a review without picking any stars, so it's a missing rating, not a terrible one. If I had left the 0s in, they would have dragged down the average rating of any recipe with a text-only review. I replaced them with `NaN` before averaging, and stored the result in a new column, `avg_rating`. After this step, **2,609 recipes (about 3%)** have no rating at all, either because nobody reviewed them or because every review was text-only. Those recipes are the focus of the missingness analysis.

2. **Turned `tags`, `ingredients`, and `steps` into real lists.** When the data was saved to CSV, Python lists were written out as text that only looks like a list, such as `"['eggs', 'sugar']"`. I couldn't search or count these until I turned them back into lists. Splitting on commas doesn't work, because step text often contains commas (`"lime juice , paprika , salt"`). Items that contain an apostrophe are also wrapped in double quotes instead of single quotes (`"baker's chocolate"`). I used a regular expression that picks out each quoted item, whichever kind of quote it uses. This step is what lets me check whether a recipe has the `'healthy'` tag, and it's what lets the model in later steps read each ingredient.

3. **Split `nutrition` into seven numeric columns.** The site's nutrition label was stored as one string of seven numbers. I split it into `calories`, `total_fat_pdv`, `sugar_pdv`, `sodium_pdv`, `protein_pdv`, `sat_fat_pdv`, and `carbs_pdv`, and converted them to numbers. Every nutrition comparison on this site, and the value the model predicts, comes from these columns.

4. **Replaced impossible values with `NaN`.** **26 recipes list 0 calories.** Because anyone can post anything, some of these aren't food at all (*"dishwasher detergent"*, *"garbage disposal cleaner"*). The rest are real dishes whose nutrition info is clearly missing, like a loaf of bread with 0 calories. **One recipe takes 0 minutes**, which also can't be right. I set all of these to `NaN` so they don't count as real zeros. The 26 recipes with no calorie value are left out of the calorie model.

5. **Converted `submitted` to a date** and pulled out the `year` it was posted.

6. **Created `is_healthy`.** This is `True` if a recipe has the `'healthy'` or `'healthy-2'` tag. Food.com uses both tags for the same idea. It defines the two groups this project compares: **16,024 healthy-tagged recipes (19%)** and 67,758 others.

7. **Created `course`.** A recipe can have dozens of tags, so I gave each recipe one course. I checked its tags in a fixed order, from the most specific to the least: beverages, desserts, breakfast, appetizers, salads, soups-stews, breads, condiments-etc, side-dishes, main-dish. A recipe with none of these tags gets `'other'`. Healthy recipes might simply be more often salads and less often main dishes. Having a course for each recipe lets me compare healthy and other recipes *within the same kind of dish*, so that difference doesn't distort the comparison.

8. **Created `protein_per_100cal`** (protein % daily value per 100 calories). It measures how much protein a recipe gives for its calories.

**What I deliberately kept.** Calories on food.com are supposed to be per serving, but some authors enter a whole dish as a single serving. As a result, some recipes have very large calorie counts, such as a full cake or a batch of hot cocoa mix, and the highest is **45,609 calories**. Some cooking times are also months long, for things like homemade vanilla extract. These are real values that the site shows to its users, not data-entry errors, so I kept them. Instead of removing them, I limit their effect: I summarize with **medians** instead of means, use **log scales** in plots, and predict **log calories** in the model.

Here are the first five rows of the cleaned DataFrame, showing the columns most relevant to the question:

| name | minutes | n_ingredients | calories | sugar_pdv | total_fat_pdv | protein_pdv | is_healthy | course | avg_rating |
|:---|---:|---:|---:|---:|---:|---:|:---|:---|---:|
| 1 brownies in the world best ever | 40 | 9 | 138.4 | 50 | 10 | 3 | False | desserts | 4 |
| 1 in canada chocolate chip cookies | 45 | 11 | 595.1 | 211 | 46 | 13 | False | other | 5 |
| 412 broccoli casserole | 40 | 9 | 194.8 | 6 | 20 | 22 | False | side-dishes | 5 |
| millionaire pound cake | 120 | 7 | 878.3 | 326 | 63 | 20 | False | desserts | 5 |
| 2000 meatloaf | 90 | 13 | 267 | 12 | 30 | 29 | False | main-dish | 5 |

### Univariate analysis

<iframe src="assets/calories_hist.html" width="100%" height="500" frameborder="0"></iframe>

Calories per recipe are strongly **right-skewed**. Most recipes fall between about 170 and 500 calories (median 306), but a long tail of very rich or whole-dish recipes pulls the mean up to 430. Only 1.7% of recipes are over 2,000 calories, and they're left out of the plot so the shape is visible. Because of this skew, I compare groups using medians and model log calories instead of raw calories.

<iframe src="assets/course_counts.html" width="100%" height="500" frameborder="0"></iframe>

Main dishes are the most common course (about 22,000 recipes), followed by desserts (about 13,400). Every course has enough recipes to compare healthy and other recipes within it.

### Bivariate analysis

<iframe src="assets/nutrients_by_healthy.html" width="100%" height="500" frameborder="0"></iframe>

Healthy-tagged recipes have far less fat (median 8% vs. 24% of daily value) and saturated fat (6% vs. 27%), but **more sugar** (30% vs. 22%) and slightly more carbs. This suggests that on food.com, "healthy" mostly means *low-fat*, sometimes at the cost of added sugar. I test the sugar difference formally in the hypothesis test.

<iframe src="assets/calories_by_course_box.html" width="100%" height="550" frameborder="0"></iframe>

Within almost every course, healthy-tagged recipes have a lower calorie distribution than other recipes of the same kind. So the calorie gap isn't just because healthy recipes are more often salads. The one exception is **beverages**, where healthy drinks (mostly smoothies) have *more* calories than other drinks.

### Interesting aggregates

This pivot table shows the median calories per recipe in each course, split by whether the recipe is tagged healthy:

| course | Not healthy (median cal) | Healthy (median cal) | % difference |
|:---|---:|---:|---:|
| condiments-etc | 206.5 | 146.2 | −29.2% |
| appetizers | 232.0 | 164.9 | −28.9% |
| side-dishes | 267.1 | 194.9 | −27.0% |
| other | 346.6 | 254.7 | −26.5% |
| desserts | 299.1 | 228.7 | −23.6% |
| salads | 262.7 | 209.8 | −20.1% |
| breakfast | 303.9 | 243.3 | −19.9% |
| breads | 256.2 | 221.6 | −13.5% |
| main-dish | 438.8 | 379.8 | −13.5% |
| soups-stews | 297.5 | 280.4 | −5.7% |
| beverages | 142.9 | 181.8 | **+27.2%** |

This table puts exact numbers on the box plot above. In 10 of the 11 courses, healthy-tagged recipes have a lower median calorie count, usually 13–30% lower, so for calories the tag does mean something. Beverages are the clear exception: healthy drinks have 27% more calories than other drinks.

The same comparison for sugar shows the other side of the label:

| course | Not healthy (median sugar PDV) | Healthy (median sugar PDV) | Difference |
|:---|---:|---:|---:|
| beverages | 47 | 88 | +41 |
| condiments-etc | 16 | 52 | +36 |
| breakfast | 18 | 49 | +31 |
| desserts | 91 | 105 | +14 |
| main-dish | 17 | 24 | +7 |
| other | 17 | 24 | +7 |
| appetizers | 8 | 12 | +4 |
| salads | 21 | 25 | +4 |
| soups-stews | 19 | 23 | +4 |
| side-dishes | 14 | 16 | +2 |
| breads | 35 | 25 | −10 |

Healthy-tagged recipes have **more sugar in 10 of 11 courses**. The gap is largest for beverages, condiments and sauces, and breakfast foods. Breads are the only course where healthy recipes have less. The two tables together show the central pattern of this project: "healthy" recipes save calories and fat, but they tend to add sugar.

---

## Assessment of Missingness

### NMAR analysis

I believe the **`avg_rating`** column is **NMAR (not missing at random)**.

A recipe's average rating is missing when nobody has given it a star rating. On food.com, rating a recipe is optional. People choose to leave stars after they cook something, and that choice depends on how they felt about the recipe. Someone who makes a recipe and loves it is much more likely to come back and leave 5 stars. Someone who finds it just okay, or is disappointed, often doesn't bother. So the recipes nobody has rated are probably less appealing on average, and their missing ratings would likely be *lower* than the ratings we can see. When the chance that a value is missing depends on the missing value itself, the data is **NMAR**.

**Data that could make it MAR:** I'd want to know **how many times each recipe's page was viewed or saved**. Many recipes probably go unrated simply because few people ever see them. If page views could explain whether a recipe has a rating, then the missingness would depend on an observed column instead of on the rating itself, and `avg_rating` would be **MAR** given page views.

### Missingness dependency

Next, I tested whether the missingness of `avg_rating` depends on other columns in the data. **2,609 recipes (about 3%)** have no average rating. For each test, I compared a column's distribution between recipes **with** a rating and recipes **without** one.

- **Test statistic:** the **Kolmogorov–Smirnov (K–S) statistic**, which measures the largest gap between the two groups' distributions. I used it instead of a difference in means because `minutes` and the nutrition columns are very skewed, and a few extreme recipes would dominate the means.
- **Method:** a permutation test. I shuffled which recipes are "missing" 1,000 times, to see what the K–S statistic looks like when missingness has nothing to do with the column.
- **Significance level:** 0.05.

#### Cooking time (`minutes`): the missingness depends on it

- **Null hypothesis:** The distribution of `minutes` is the same for recipes with and without a rating.
- **Alternative hypothesis:** The distribution of `minutes` is different for recipes with and without a rating.

<iframe src="assets/missing_minutes_dist.html" width="100%" height="500" frameborder="0"></iframe>

Recipes without a rating are shifted toward longer cooking times. Their median is **45 minutes**, compared with **35 minutes** for rated recipes.

<iframe src="assets/missing_minutes_perm.html" width="100%" height="500" frameborder="0"></iframe>

The observed K–S statistic is **0.113**, far larger than any of the 1,000 shuffled statistics, so the **p-value is about 0.00**. I **reject the null hypothesis**: the missingness of `avg_rating` **depends on `minutes`**. This makes sense given how ratings are produced. Fewer people try a recipe that takes a long time, so fewer people end up rating it.

#### Protein (`protein_pdv`): the missingness does not depend on it

- **Null hypothesis:** The distribution of `protein_pdv` is the same for recipes with and without a rating.
- **Alternative hypothesis:** The distribution of `protein_pdv` is different for recipes with and without a rating.

<iframe src="assets/missing_protein_perm.html" width="100%" height="500" frameborder="0"></iframe>

The observed K–S statistic is **0.018**, well within the range produced by random shuffling, and the **p-value is 0.33**, above 0.05. I **fail to reject the null hypothesis**: the missingness of `avg_rating` **does not appear to depend on `protein_pdv`**. The two groups have nearly the same protein (median 17% vs. 18% of daily value). How much protein a recipe has doesn't seem to affect whether anyone rates it.

#### What this means for my question

The missing ratings have little effect on the main question, because it's about nutrition, not ratings. The nutrition columns are complete except for the 26 recipes with no calorie value. The calorie model also never uses ratings, since ratings come in after a recipe is posted. The missingness does matter for one comparison, though. When I say healthy and other recipes have the same median rating (5.0), that only covers recipes someone chose to rate. Unrated recipes tend to take longer to make, and their ratings are probably lower. So that comparison describes recipes people liked enough to rate, not every recipe on the site.
