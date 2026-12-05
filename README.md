# Does "Healthy" Really Mean Healthy?

**Estimating Recipe Calories from Ingredients**

by Arjun Johal

---

## Introduction

When home cooks look for something to make, many of them filter by labels like **"healthy"** or **"low-calorie"**. On recipe sites like [food.com](https://www.food.com/), these labels are tags that the person posting the recipe picks. Nobody checks them against the recipe's actual nutrition. Most recipes posted online also don't come with a nutrition label, so a cook usually has no easy way to know how many calories a dish **actually** has before making it.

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
| `nutrition` | Nutrition information, stored as a list of seven numbers: `[calories, total fat (PDV), sugar (PDV), sodium (PDV), protein (PDV), saturated fat (PDV), carbohydrates (PDV)]`. PDV means "percent of daily value." |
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

Each cleaning step responds to something about how the data was produced. People post recipes to food.com and fill in the name, ingredients, steps, cooking time, and tags themselves. The site attaches a nutrition label, and other users leave reviews. The data was then scraped and saved to CSV files.

1. **Merged recipes with reviews and turned ratings of 0 into missing values.** I left-joined the recipes onto the reviews by recipe ID so I could compute each recipe's average rating. On food.com the lowest star rating is 1. A rating of 0 means the reviewer wrote a review without picking any stars, so it's a missing rating, not a terrible one. If I had left the 0s in, they would have dragged down the average rating of any recipe with a text-only review. I replaced them with `NaN` before averaging, and stored the result in a new column, `avg_rating`. After this step, **2,609 recipes (about 3%)** have no rating at all, either because nobody reviewed them or because every review was text-only. Those recipes are the focus of the missingness analysis.

2. **Turned `tags`, `ingredients`, and `steps` into real lists.** When the data was saved to CSV, Python lists were written out as text that only looks like a list, such as `"['eggs', 'sugar']"`. I couldn't search or count these until I turned them back into lists. Splitting on commas doesn't work, because step text often contains commas (`"lime juice , paprika , salt"`). Items that contain an apostrophe are also wrapped in double quotes instead of single quotes (`"baker's chocolate"`). I used a regular expression that picks out each quoted item, whichever kind of quote it uses. This step is what lets me check whether a recipe has the `'healthy'` tag, and it's what lets the model in later steps read each ingredient.

3. **Split `nutrition` into seven numeric columns.** The site's nutrition label was stored as one string of seven numbers. I split it into `calories`, `total_fat_pdv`, `sugar_pdv`, `sodium_pdv`, `protein_pdv`, `sat_fat_pdv`, and `carbs_pdv`, and converted them to numbers. Every nutrition comparison on this site, and the value the model predicts, comes from these columns.

4. **Replaced impossible values with `NaN`.** **26 recipes list 0 calories.** Because anyone can post anything, some of these aren't food at all (*"dishwasher detergent"*, *"garbage disposal cleaner"*). The rest are real dishes whose nutrition info is clearly missing, like a loaf of bread with 0 calories. **One recipe takes 0 minutes**, which also can't be right. I set all of these to `NaN` so they don't count as real zeros. The 26 recipes with no calorie value are left out of the calorie model.

5. **Converted `submitted` to a date** and pulled out the `year` it was posted.

6. **Created `is_healthy`.** This is `True` if a recipe has the `'healthy'` or `'healthy-2'` tag. Food.com uses both tags for the same idea. It defines the two groups this project compares: **16,024 healthy-tagged recipes (19%)** and 67,758 others.

7. **Created `course`.** A recipe can have dozens of tags, so I gave each recipe one course. I checked its tags in a fixed order, from the most specific to the least: beverages, desserts, breakfast, appetizers, salads, soups-stews, breads, condiments-etc, side-dishes, main-dish. A recipe with none of these tags gets `'other'`. Healthy recipes might simply be more often salads and less often main dishes. Having a course for each recipe lets me compare healthy and other recipes *within the same kind of dish*, so that difference doesn't distort the comparison.

8. **Created `protein_per_100cal`** (protein % daily value per 100 calories). It measures how much protein a recipe gives for its calories.

**What I deliberately kept:** Calories on food.com are supposed to be per serving, but some authors enter a whole dish as a single serving. As a result, some recipes have very large calorie counts, such as a full cake or a batch of hot cocoa mix, and the highest is **45,609 calories**. Some cooking times are also months long, for things like homemade vanilla extract. These are real values that the site shows to its users, not data-entry errors, so I kept them. Instead of removing them, I limit their effect: I summarize with **medians** instead of means, use **log scales** in plots, and predict **log calories** in the model. A log scale compresses the long right tail, so a 45,000-calorie recipe no longer squeezes the typical 200–500-calorie recipes into one corner of a plot. Modeling log calories also means the model is judged on *percentage* errors rather than raw calorie errors, so a handful of huge whole-dish recipes can't dominate its fit.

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

| course | Not healthy (median sugar, % DV) | Healthy (median sugar, % DV) | Difference (percentage points) |
|:---|---:|---:|---:|
| beverages | 47% | 88% | +41 pts |
| condiments-etc | 16% | 52% | +36 pts |
| breakfast | 18% | 49% | +31 pts |
| desserts | 91% | 105% | +14 pts |
| main-dish | 17% | 24% | +7 pts |
| other | 17% | 24% | +7 pts |
| appetizers | 8% | 12% | +4 pts |
| salads | 21% | 25% | +4 pts |
| soups-stews | 19% | 23% | +4 pts |
| side-dishes | 14% | 16% | +2 pts |
| breads | 35% | 25% | −10 pts |

*Sugar is measured as a percent of the recommended daily value (% DV), not in grams. A difference of +41 points means, for example, 88% vs. 47% of a day's recommended sugar.*

Healthy-tagged recipes have **more sugar in 10 of 11 courses**. The gap is largest for beverages, condiments and sauces, and breakfast foods. Breads are the only course where healthy recipes have less. The two tables together show the central pattern of this project: "healthy" recipes save calories and fat, but they tend to add sugar.

---

## Assessment of Missingness

### NMAR analysis

I believe the **`avg_rating`** column is **NMAR (not missing at random)**.

A recipe's average rating is missing when nobody has given it a star rating. On food.com, rating a recipe is optional. People choose to leave stars after they cook something, and that choice depends on how they felt about the recipe. Someone who makes a recipe and loves it is much more likely to come back and leave 5 stars. Someone who finds it just okay, or is disappointed, often doesn't bother. So the recipes nobody has rated are probably less appealing on average, and their missing ratings would likely be *lower* than the ratings we can see. When the chance that a value is missing depends on the missing value itself, the data is **NMAR**.

**Data that could make it MAR:** I'd want to know **how many times each recipe's page was viewed or saved**. Many recipes probably go unrated simply because few people ever see them. If page views could explain whether a recipe has a rating, then the missingness would depend on an observed column instead of on the rating itself, and `avg_rating` would be **MAR** given page views.

### Missingness dependency

Next, I tested whether the missingness of `avg_rating` depends on other columns in the data. **2,609 recipes (about 3%)** have no average rating. For each test, I compared a column's distribution between recipes **with** a rating and recipes **without** one.

- **Test statistic:** the **Kolmogorov-Smirnov (K–S) statistic**, which measures the largest gap between the two groups' distributions. I used it instead of a difference in means because `minutes` and the nutrition columns are very skewed, and a few extreme recipes would dominate the means.
- **Method:** a permutation test. I shuffled which recipes are "missing" 1,000 times, to see what the K-S statistic looks like when missingness has nothing to do with the column.
- **Significance level:** 0.05.

#### Cooking time (`minutes`): the missingness appears to depend on it

- **Null hypothesis:** The distribution of `minutes` is the same for recipes with and without a rating.
- **Alternative hypothesis:** The distribution of `minutes` is different for recipes with and without a rating.

<iframe src="assets/missing_minutes_dist.html" width="100%" height="500" frameborder="0"></iframe>

Recipes without a rating are shifted toward longer cooking times. Their median is **45 minutes**, compared with **35 minutes** for rated recipes.

<iframe src="assets/missing_minutes_perm.html" width="100%" height="500" frameborder="0"></iframe>

The observed K–S statistic is **0.113**, far larger than any of the 1,000 shuffled statistics, so the **p-value is about 0.00**. I **reject the null hypothesis**. The evidence suggests that the missingness of `avg_rating` **depends on `minutes`**. This makes sense given how ratings are produced. Fewer people try a recipe that takes a long time, so fewer people end up rating it.

#### Protein (`protein_pdv`): no evidence that the missingness depends on it

- **Null hypothesis:** The distribution of `protein_pdv` is the same for recipes with and without a rating.
- **Alternative hypothesis:** The distribution of `protein_pdv` is different for recipes with and without a rating.

<iframe src="assets/missing_protein_perm.html" width="100%" height="500" frameborder="0"></iframe>

The observed K–S statistic is **0.018**, well within the range produced by random shuffling, and the **p-value is 0.33**, above 0.05. I **fail to reject the null hypothesis**: the missingness of `avg_rating` **does not appear to depend on `protein_pdv`**. The two groups have nearly the same protein (median 17% vs. 18% of daily value). The test can't rule out a small effect, but it gives no sign that a recipe's protein affects whether anyone rates it.

#### What this means for my question

The missing ratings have little effect on the main question, because it's about nutrition, not ratings. The nutrition columns are complete except for the 26 recipes with no calorie value. The calorie model also never uses ratings, since ratings come in after a recipe is posted. The missingness does matter for one comparison, though. When I say healthy and other recipes have the same median rating (5.0), that only covers recipes someone chose to rate. Unrated recipes tend to take longer to make, and their ratings are probably lower. So that comparison describes recipes people liked enough to rate, not every recipe on the site.

---

## Hypothesis Testing

The EDA showed that healthy-tagged recipes have fewer calories and much less fat, but they seemed to have **more sugar**. If that's real, the "healthy" tag doesn't describe a recipe's nutrition as a whole. I tested whether the sugar difference is larger than random chance would produce.

- **Null hypothesis:** Recipes tagged healthy and other recipes have the same distribution of sugar (% daily value). The difference seen in the data is due to random chance.
- **Alternative hypothesis:** Recipes tagged healthy have **more** sugar than other recipes.
- **Test statistic:** the **difference in median `sugar_pdv`**, healthy minus not healthy.
- **Significance level:** 0.05.
- **Method:** a **permutation test** with 1,000 shuffles of the `is_healthy` labels.

### Why these choices

- **Sugar** is one of the nutrients people most often try to cut when they eat healthily. If the "healthy" tag reliably meant healthier, recipes with it shouldn't have more sugar.
- **A permutation test** fits because the question is whether two groups in the data look like they come from the same distribution. I'm not comparing a sample against a known population. If the tag had nothing to do with sugar, shuffling it between recipes shouldn't change the difference much. The shuffles show how big a difference chance alone tends to produce.
- **A difference in medians** rather than means, because sugar is very right-skewed. Some candy and dessert recipes are over 1,000% of the daily value, and a handful of them could swing a difference in means on their own. The median describes a typical recipe in each group.
- **A one-sided alternative**, because the question is specifically whether healthy recipes have *more* sugar. Under this alternative, only large positive values of the statistic count as evidence against the null.
- **0.05** is the standard significance level. It keeps the chance of rejecting a true null hypothesis at 5%.

### Results

| Group | Median sugar (% DV) | Mean sugar (% DV) |
|:---|---:|---:|
| Not tagged healthy | 22 | 65.4 |
| Tagged healthy | 30 | 82.6 |

<iframe src="assets/sugar_hypothesis_test.html" width="100%" height="500" frameborder="0"></iframe>

The observed difference in medians is **8 percentage points** (30 vs. 22). Across the 1,000 shuffles, the simulated differences stayed between about −1 and 1, and none came close to 8. So the **p-value is less than 0.001**: none of the 1,000 shuffled differences was as large as the one observed.

### Conclusion

At the 0.05 level, I **reject the null hypothesis**. The data **suggests** that recipes tagged healthy on food.com tend to have more sugar than other recipes, and a difference this large is very unlikely to be due to chance alone. This is a statistical test on observational data, not a randomized experiment. So it doesn't prove that healthy recipes always contain more sugar, and it can't say *why*. One plausible explanation comes from the EDA: recipes that cut fat may add sugar (fruit, honey, sweetened yogurt) to keep the flavor. Either way, the result is consistent with the main pattern so far, which is that on food.com "healthy" mostly seems to mean *low-fat* rather than healthier overall.

---

## Framing a Prediction Problem

**Prediction problem:** Predict how many **calories** a recipe has, using only the information its author provides when posting it.

**Type:** This is a **regression** problem, because calories are a continuous number, not a category.

This prediction ties back to the main question. The earlier sections showed that the "healthy" tag gives only part of the picture: healthy-tagged recipes have fewer calories, but more sugar. Most recipes posted online also have no nutrition label at all. A model that estimates calories from the ingredient list would give cooks an estimate that doesn't depend on the author's own claims. It also lets me check whether the "healthy" tag tells us anything about calories once the model already knows the ingredients.

### Response variable

The response variable is **`log_calories`**, the natural log of `calories`. The 26 recipes with no calorie value are dropped, which leaves **83,756 recipes**.

I predict log calories instead of raw calories for two reasons:

1. **Raw calories are extremely skewed** (median about 306, maximum 45,609). A model fit to raw calories would spend most of its effort trying to match a few huge whole-dish recipes.
2. **On the log scale, errors are relative.** Being 100 calories off matters much more for a 150-calorie salad than for a 2,000-calorie cake. On the log scale, being off by the same *percentage* counts the same for both.

<iframe src="assets/log_calories_hist.html" width="100%" height="500" frameborder="0"></iframe>

On the log scale, calories are roughly bell-shaped. There's a small tail on the left from recipes listed at only a few calories, such as spice blends and drinks.

### Evaluation metric

I evaluate the models with **RMSE (root mean squared error) on `log_calories`**.

- **Why RMSE:** because the target is a log, RMSE measures typical *percentage* error. For example, an RMSE of 0.5 means predictions are usually off by a factor of about e^0.5 ≈ 1.65. RMSE squares each error before averaging, so big misses (like predicting 200 calories for a 1,500-calorie recipe) count much more than small ones. I chose it over **MAE**, which treats every error the same no matter how large, because a big miss is much worse for someone using the estimate.
- **R²** is also reported, to show how much of the variation in calories the model explains compared with always guessing the average. Always guessing the average log calories gives a test RMSE of **0.951**, which is the bar any model has to beat.
- Metrics like accuracy, precision, recall, and F1-score don't apply, because they're for classification.

### Information known at the time of prediction

The "time of prediction" is **the moment an author posts a recipe**. The model may only use what's known at that moment:

| Allowed features | Why they're known when the recipe is posted |
|:---|:---|
| `ingredients`, `n_ingredients` | The author writes the ingredient list |
| `steps`, `n_steps` | The author writes the instructions |
| `minutes` | The author enters the cooking time |
| `tags` (and `course`, which is built from them) | The tags are chosen when the recipe is posted |
| `name` | The author names the recipe |

**Not allowed:**

- **The other nutrition columns** (`total_fat_pdv`, `sugar_pdv`, `protein_pdv`, `carbs_pdv`, and so on). They come from the same nutrition label as `calories`. Calories can almost be computed from fat, carbs, and protein, so using these columns would be like reading the answer off the label. And the whole point is to estimate calories for recipes that *don't* have a label.
- **`avg_rating` and anything else from reviews.** Reviews are written *after* a recipe is posted, so they aren't available at the time of prediction.

**Checking the nutrition-related tags.** Tags like `'low-calorie'` would leak the answer if food.com generated them automatically from the nutrition label. I checked, and they don't follow any strict cutoff. **About 10% of recipes tagged `'low-calorie'` have more than 490 calories, and about 1% have more than 1,000.** So these tags are claims chosen when the recipe is posted, not values computed from the label, and it's fair to use them as features. This matches the theme of the project: the tags carry *some* information about calories, but they're far from reliable.

---

## Baseline Model

### The model

The baseline is a **linear regression** that predicts `log_calories` from three simple features. Everything is built as a single scikit-learn `Pipeline`: a `ColumnTransformer` that prepares the features, followed by `LinearRegression`.

Before fitting, I split the data into an **80% training set (67,004 recipes)** and a **20% test set (16,752 recipes)**. The model never sees the test set while training. The final model uses the same split, so the two can be compared fairly.

### Features

The model has **3 features: 2 quantitative, 0 ordinal, and 1 nominal.** All three are known when a recipe is posted.

| Feature | Type | Encoding / transformation |
|:---|:---|:---|
| `n_ingredients` | **Quantitative** (a count) | Used as-is. |
| `minutes` | **Quantitative** | The one missing value (the recipe listed at 0 minutes) is filled with the median. Then it's transformed with `log(1 + minutes)`, because cooking times range from 1 minute to several months, and the raw values would let a few extreme recipes dominate the fit. |
| `course` | **Nominal** (11 categories: desserts, main-dish, beverages, …) | **One-hot encoded** with `OneHotEncoder(drop='first')`, which gives 10 binary columns. One category is dropped because it's implied when all the others are 0. Keeping it would make the columns redundant for linear regression. |

None of the features are ordinal. The courses have no natural order, so they're encoded as unordered categories and not as numbers like 1, 2, 3.

### Performance

| Model | Split | RMSE (log calories) | R² | Median % error |
|:---|:---|---:|---:|---:|
| Always guess the mean | Test | 0.951 | 0.000 | — |
| Baseline | Train | 0.880 | 0.148 | 44.2% |
| **Baseline** | **Test** | **0.884** | **0.137** | **44.4%** |

### Is this model "good"?

**No, I don't think the baseline is a good model.** It does generalize well, but it barely learns anything.

- **It barely beats guessing.** Its test RMSE of **0.884** is only a little better than the **0.951** you'd get by always predicting the average, and it explains only about **14%** of the variation in calories (R² = 0.137).
- **Its errors are too big to be useful.** An RMSE of 0.884 on the log scale means predictions are typically off by a factor of about e^0.884 ≈ 2.4, and the median prediction is **44%** away from the true calorie count. Someone deciding between recipes couldn't rely on that.
- **It isn't overfitting.** Training and test scores are almost the same (RMSE 0.880 vs. 0.884), so it should do about as well on new recipes as on the ones it was trained on. The problem is that it's **too simple**, not that it memorized the training data.

These results make sense. Knowing that a recipe is a 9-ingredient dessert that takes 40 minutes doesn't tell you whether it's a light fruit sorbet or a heavy butter cake. To do better, the model needs to know **which ingredients** a recipe uses. That's the main improvement in the final model.

---

## Final Model

The baseline knew *how many* ingredients a recipe had, but not *what* they were. That was its main weakness. Calories come mostly from what's in the dish: two sticks of butter and a cup of heavy cream versus a bag of spinach and some lemon juice. The final model keeps every baseline feature and adds features built from the recipe's text, which is all written by the author when the recipe is posted.

### Features added and why

| New feature | How it's built | Why it should help, given how the data is produced |
|:---|:---|:---|
| **Whole ingredients** | TF-IDF, treating each full ingredient (`'heavy cream'`, `'cream cheese'`) as one token | The nutrition label is calculated from the ingredients, so the ingredient list is the most direct source of information about calories that's available when a recipe is posted. Keeping each ingredient whole separates `'cream cheese'` from `'cream'`, and `'light coconut milk'` from `'coconut milk'`. These pairs have very different calories. |
| **Ingredient words** | TF-IDF on the individual words in the ingredient list (`'butter'`, `'sugar'`, `'chicken'`) | Authors type ingredients however they like, so the same food appears under many names: `'unsalted butter'`, `'salted butter'`, and `'butter'`. Splitting into words lets these variations share what the model learns about butter. |
| **Tags** | One 0/1 column per tag that appears in at least 5 recipes | Tags describe the kind of dish (`'cakes'`, `'for-large-groups'`) and the author's dietary claims (`'low-calorie'`, `'healthy'`). The hypothesis test showed these claims are only partly reliable, so the model learns *how much* to trust each one instead of taking them at face value. |
| **Recipe name** | TF-IDF on words and two-word phrases (`'pound cake'`, `'side salad'`) | Authors often name the dish in a way the ingredient list doesn't show directly, for example whether it's a full dessert or a light side. |
| **Step text** | TF-IDF on words in the instructions (up to 20,000 words) | Calories are listed *per serving*, and the dataset has no servings column. The steps are where authors mention serving sizes (`'cut into 24 squares'`, `'serves 2'`) and cooking methods (`'deep fry'` vs. `'steam'`), which affect calories per serving. |
| **`n_steps`** | Used as-is (quantitative) | More elaborate recipes tend to be richer: its rank correlation with calories is about 0.25. |

**About TF-IDF:** it gives less weight to words that appear in almost every recipe, like `'salt'` and `'water'`, and more weight to words that say something specific about a dish. With `sublinear_tf`, an ingredient mentioned several times doesn't count many times over.

The baseline features are encoded the same way as before. `n_ingredients` is used as-is. `minutes` has its one missing value filled with the median and is then transformed with `log(1 + minutes)`. `course` is one-hot encoded with one category dropped.

### Modeling algorithm

The final model is **Ridge regression**, which is linear regression with an L2 penalty that shrinks coefficients toward zero. The text features add tens of thousands of sparse columns, many of them for rare words. Plain linear regression would overfit by giving big coefficients to words that happen to appear in a few high- or low-calorie recipes. The penalty keeps the coefficients small unless the data strongly supports them. Everything is in one scikit-learn `Pipeline` (`ColumnTransformer` → `Ridge`), so the same transformations are applied in the same way to the training and test data.

### Choosing hyperparameters

I tuned two hyperparameters with **`GridSearchCV` using 5-fold cross-validation on the training set only**. The test set was not used for tuning.

- **`alpha`** (how strongly Ridge shrinks coefficients): tried **1, 3, 10, 30**. If it's too small, the model memorizes rare words. If it's too large, it ignores useful ingredients.
- **`min_df` for the whole-ingredient features** (how many recipes an ingredient must appear in to become a feature): tried **2, 5, 10**. Lower values keep rare but possibly important ingredients like `'ghee'`, but add noise.

| alpha \ ingredient min_df | 2 | 5 | 10 |
|:---|---:|---:|---:|
| 1 | 0.7472 | 0.7473 | 0.7467 |
| 3 | 0.7213 | 0.7219 | 0.7222 |
| **10** | **0.7104** | 0.7105 | 0.7107 |
| 30 | 0.7145 | 0.7143 | 0.7142 |

*Average cross-validated RMSE (log calories) for each combination.*

The best combination was **`alpha = 10`** and **`min_df = 2`**, with a cross-validated RMSE of **0.710**. `alpha` mattered much more than `min_df`, which made almost no difference. `GridSearchCV` then refit this combination on the full training set.

**Choosing the overall model:** I also tried a nonlinear model, a gradient-boosted tree model (`HistGradientBoostingRegressor`). It can learn interactions such as butter *and* sugar together, but it needs dense input, so it could only use the 300 most common ingredients and 200 most common tags. It reached a test RMSE of **0.743**, worse than Ridge. For this problem, using the full detail of the ingredient, name, and step text mattered more than modeling interactions, so I chose Ridge.

### Improvement over the baseline

Both models were evaluated on the **same test set**, which neither model saw during training or tuning.

| Model | Test RMSE (log calories) | Test R² | Median % error |
|:---|---:|---:|---:|
| Always guess the mean | 0.951 | 0.000 | — |
| Baseline (linear regression, 3 features) | 0.884 | 0.137 | 44.4% |
| Gradient boosting (tried, not chosen) | 0.743 | 0.390 | 36.0% |
| **Final (Ridge + text features)** | **0.706** | **0.450** | **34.8%** |

- **Test RMSE dropped from 0.884 to 0.706.** On the log scale, the typical error went from a factor of about 2.4 to a factor of about 2.0.
- **R² more than tripled**, from 0.14 to 0.45. The final model explains about 45% of the variation in calories, compared with 14% for the baseline.
- **The median prediction error fell from 44% to 35%.**
- **It generalizes about as well as cross-validation predicted.** Training RMSE (0.630) is lower than test RMSE, which is expected with this many text features. But the test RMSE (0.706) matches the cross-validated RMSE (0.710), so the tuned `alpha` keeps overfitting in check.

<iframe src="assets/pred_vs_actual.html" width="100%" height="550" frameborder="0"></iframe>

Each point is one of 3,000 randomly chosen test recipes, and the dashed line marks perfect predictions. For typical recipes, predictions follow the line closely. Like most regression models, the model pulls predictions toward the middle: very low-calorie recipes tend to be overestimated, and very high-calorie ones (often whole-dish totals) tend to be underestimated.

**Why R² stops around 0.45:** calories are listed *per serving*, and the dataset doesn't say how many servings a recipe makes. One author might split a chocolate cake into 8 servings and another into 16, which doubles the calories per serving for the same ingredients. No feature available at posting time can fully fix that.

### What the model says about the "healthy" tag

<iframe src="assets/top_ingredient_coefs.html" width="100%" height="650" frameborder="0"></iframe>

The ingredients with the largest effects match common sense. Whole cuts of meat, liqueurs, and full-fat `'coconut milk'` (+0.63) raise predicted calories. Coffee, fish, and lighter swaps like `'light coconut milk'` (−0.49) lower them.

The tag coefficients bring the analysis back to the main question:

| Tag | Coefficient (log calories) | Effect on predicted calories |
|:---|---:|---:|
| `low-calorie` | −0.173 | about 16% fewer |
| `low-carb` | −0.094 | about 9% fewer |
| `low-fat` | −0.020 | about 2% fewer |
| **`healthy`** | **−0.003** | **essentially none** |
| `healthy-2` | +0.052 | about 5% *more* |

Once the model knows a recipe's ingredients, the **`healthy` tag adds almost no information about its calories**. Healthy-tagged recipes do tend to have fewer calories, but that seems to come from *what's in them*, which the ingredient list already shows. The tag itself adds little beyond that. Because the text features overlap with one another, individual coefficients should be read as rough signals rather than exact effects.

---

## Fairness Analysis

The people most interested in calorie estimates are probably the ones browsing healthy recipes. Those recipes are also where I'd *expect* the model to struggle. Healthy recipes often use substitutions (`'light coconut milk'`, `'fat-free cream cheese'`, sugar substitutes) that look a lot like their full-calorie versions, and the earlier sections showed that the "healthy" label itself is unreliable. So the fairness question is: **does the final model predict calories worse for recipes tagged healthy than for other recipes?**

- **Group X:** recipes tagged healthy (`is_healthy` is `True`). There are **3,282** in the test set.
- **Group Y:** all other recipes (`is_healthy` is `False`). There are **13,470** in the test set.
- **Evaluation metric:** **RMSE on log calories**, the same metric used to evaluate the model. This is a regression model, so RMSE is a natural choice, and classification metrics like precision and recall don't apply.
- **Null hypothesis:** The model is fair. Its RMSE for healthy and other recipes is roughly the same, and any difference is due to random chance.
- **Alternative hypothesis:** The model is unfair. Its RMSE is **higher** (worse) for healthy recipes than for other recipes.
- **Test statistic:** **RMSE(healthy) − RMSE(not healthy).** Larger values mean the model does worse on healthy recipes, so only large positive values count as evidence for the alternative. I chose a one-sided alternative before running the test, because the concern is specifically that the model underserves healthy recipes.
- **Significance level:** 0.05.
- **Method:** a permutation test with **1,000** shuffles. I used only the **test set**, so the errors reflect how the model does on recipes it hasn't seen, and I used the fitted final model without changing it. Each shuffle moves the healthy labels around among the test recipes while keeping the model's predictions the same. That simulates a world where being tagged healthy has nothing to do with how large the model's errors are.

### Results

| Group | Number of test recipes | RMSE (log calories) |
|:---|---:|---:|
| Tagged healthy (X) | 3,282 | 0.670 |
| Not tagged healthy (Y) | 13,470 | 0.714 |

<iframe src="assets/fairness_perm.html" width="100%" height="500" frameborder="0"></iframe>

The observed difference is **0.670 − 0.714 = −0.043**. It's negative, meaning the model's errors were actually a bit *smaller* for healthy recipes. Almost every shuffled difference was larger than the observed one, so the **p-value is 0.992**.

### Conclusion

The p-value of 0.992 is far above 0.05, so I **fail to reject the null hypothesis**. This test found **no evidence** that the model performs worse for recipes tagged healthy. That doesn't *prove* the model is fair, only that this data doesn't suggest it's unfair to healthy recipes in the way I tested. The difference went in the opposite direction, but the test was one-sided, so I report that only as an observation, not as a separate finding. One plausible explanation is that healthy recipes are less likely to be the huge whole-dish recipes (full cakes, batches of candy) that the model has the most trouble with.

### Back to the main question

**Does "healthy" really mean healthy?** Only partly. On food.com, recipes tagged healthy tend to have fewer calories and much less fat, but **more sugar**, so the label seems to mean *low-fat* more than healthier overall. Once a model knows a recipe's ingredients, the `healthy` tag adds almost nothing to its calorie estimate. And a calorie estimator built from the ingredient list appears to work at least as well for healthy recipes as for any others. For a cook trying to eat well, the ingredient list seems to be a more reliable guide than the label.

So the next time you see a recipe tagged "healthy," take it with a grain of salt, or, judging by the data, a grain of sugar.
