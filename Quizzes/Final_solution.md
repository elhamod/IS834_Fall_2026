# IS834 — Final Exam Solution (Fall 2026)

```
IS834 — Business Analytics with Python          Final Exam
Fall 2026                                        Thursday, November 19

Time: 75 minutes.  Total: 95 points.  Four sections, A–D.
Closed book. No notes, internet, or AI tools. No code is run during the exam.

In every code block, assume pandas (as pd), seaborn (as sns), matplotlib.pyplot
(as plt) and the scikit-learn functions it uses are already imported, and DATA is
the course data folder.

"Choose one": exactly one option is correct.
"Choose all that apply": one or more options may be correct. Each correct option
you tick earns its share of the points; each wrong option you tick takes the same
share away. A question never scores below zero, and ticking every option scores zero.

Written answers: keep to the sentence limit given with the question.
A numbered black circle (❶, ❷, ❸) marks something blanked out for you to fill in.
```

---

### Formula sheet

**Confusion matrix**, as `confusion_matrix` prints it: rows are the truth, columns are the prediction.

```
                  predicted False    predicted True
actual False            w                  x
actual True             y                  z
```

| Measure | Formula | In plain English |
| --- | --- | --- |
| Accuracy | (w + z) / (w + x + y + z) | Of all the cases, the share the model got right |
| Precision for a class | correct predictions of that class / all predictions of that class | Of the cases the model **predicted** to be in the class, the share that really were |
| Recall for a class | correct predictions of that class / all cases really in that class | Of the cases **really** in the class, the share the model predicted to be in it |

---

#### Section A (20 points)

A resort hotel's revenue team keeps each booking as a dictionary. `country` is the guest's country (a three-letter code), `nights` is the number of nights booked, `rate` is the price per night, and `canceled` is `True` when the guest canceled the booking.

```python
bookings = [
    {"country": "GBR", "nights": 1, "rate": 75,  "canceled": False},
    {"country": "PRT", "nights": 3, "rate": 82,  "canceled": True},
    {"country": "USA", "nights": 4, "rate": 97,  "canceled": False},
    {"country": "PRT", "nights": 4, "rate": 145, "canceled": False},
    {"country": "GBR", "nights": 2, "rate": 98,  "canceled": False},
]
```

##### Question A1 (11 points)

**Code:**

```python
revenue = 0
kept = []
for b in bookings:
    # (a): revenue = 0 is moved to here
    if b["canceled"]:
        continue
    stay = b["nights"] * b["rate"]
    revenue = revenue + stay
    kept.append(b["country"])
    print(b["country"], stay)

print("revenue:", revenue)
print(len(kept), kept[0] == kept[-1])
```

**The following is printed:**

```
GBR 75
USA 388
PRT 580
GBR 196
revenue: 1239
❶
```

**(a)** (3 points) Suppose the line `revenue = 0` is moved from the top of the code to where the comment `# (a)` marks, and nothing else changes. What is printed on the `revenue:` line instead of `1239`?

`______________________`

**(b)** (3 points) The line at **❶** is printed by `print(len(kept), kept[0] == kept[-1])`. Fill in its two values (1.5 points each).

`len(kept)` prints `______________`   `kept[0] == kept[-1]` prints `______________`

**(c)** (3 points) Choose one. Suppose `continue` is replaced with `break`, and nothing else changes. What is printed on the `revenue:` line instead of `1239`?

- A. `0`
- B. `75`
- C. `1239`
- D. `1485`

**(d)** (2 points) The team now wants to skip one-night stays as well as canceled bookings. Choose one. Which line, in place of `if b["canceled"]:`, skips both?

- A. `if b["canceled"] and b["nights"] < 2:`
- B. `if b["canceled"] or b["nights"] <= 2:`
- C. `if b["canceled"] or b["nights"] < 2:`
- D. `if b["canceled"] and b["nights"] <= 2:`

##### Question A2 (7 points)

**Code:**

```python
def label_stay(nights, long_stay=7):
    if nights >= long_stay:
        return "long"
    elif nights >= 3:
        return "medium"
    else:
        return "short"
```

**(a)** (2 points) What does `label_stay(4)` return?

`______________________`

**(b)** (3 points) What does `label_stay(4, 4)` return?

`______________________`

**(c)** (2 points) Choose one. What does `label_stay(label_stay(4))` return?

- A. `"long"`
- B. `"medium"`
- C. `"short"`
- D. Nothing — it stops with an error.

##### Question A3 (2 points)

**Code:**

```python
code = bookings[2]["country"]
code.lower()
print(code, code[-2:], bookings[2].get("meal", "unknown"))
```

Choose all that apply. Which statements are true?

- A. After the second line, `code` holds `"usa"`.
- B. `code[-2:]` is `"SA"`.
- C. The third line adds a `"meal"` key to `bookings[2]`.
- D. The third line prints `unknown` as its last value.

### Solutions — Section A

**A1(a) —** `196`**.** `revenue` is reset to 0 at the top of every pass, so after the loop it holds only the last kept booking's stay: GBR's 2 × 98.

**A1(b) — `4` and `True` (❶ is `4 True`).**

- `4`: four bookings reach `append`; `continue` skips everything below it for the canceled PRT booking, including the `append`.
- `True`: the first kept country is GBR and the last is GBR; `-1` is the last item.

**A1(c) — B,** `75`**.** `break` ends the loop at the first canceled booking (the second one), so only GBR's 1 × 75 was added.

- A `0`: thinks `break` exits before the first booking is counted. C `1239`: treats `break` like `continue`. D `1485`: counts the canceled PRT booking too (1239 + 3 × 82).

**A1(d) — C,** `if b["canceled"] or b["nights"] < 2:`

- A `and … < 2`: "skip canceled and one-night stays" reads right in English, but `and` skips only a booking that is both, and here there is none.
- B `or … <= 2`: right connector, wrong boundary; it also skips the two-night GBR stay.
- D `and … <= 2`: both mistakes at once.

**A2(a) —** `"medium"`**.** 4 is not ≥ 7, but it is ≥ 3.

**A2(b) —** `"long"`**.** The second argument, 4, replaces the default, so `long_stay` is 4, and 4 ≥ 4 is true, so the first branch returns.

**A2(c) — D, an error.** The inner call returns the text `"medium"`, so the outer call runs `"medium" >= 7`, comparing text with a number, which Python refuses (a `TypeError`).

- B `"medium"`: thinks the outer call just passes the inner result through. A / C: treats `"medium"` as if it were a number and picks a branch.

**A3 — B and D.** The code prints `USA SA unknown`.

- A ✗: `code.lower()` hands back a new string that is never stored, so `code` is still `"USA"`.
- B ✓: `-2` counts two from the end, and the slice runs to the end.
- C ✗: `.get()` only reads; it returns the fallback without adding the key.
- D ✓: the booking has no `"meal"` key, so `.get()` returns `"unknown"` instead of raising an error.

---

#### Section B (35 points)

Every question in this section uses the DataFrame `nf`: one row per movie or TV show on Netflix.
Each part starts from `nf` exactly as loaded below.

**Code:**

```python
nf = pd.read_csv(DATA + "netflix_titles.csv")
nf = nf[['type', 'title', 'director', 'country', 'date_added', 'release_year', 'duration']]
print(nf.shape)
```

**The following is printed:**

```
(7787, 7)
```

**Code:**

```python
five = ['Bird Box', 'Narcos', 'Okja', 'Stranger Things', 'The Irishman']
nf[nf.title.isin(five)]
```

**The following is printed:**

| | type | title | director | country | date_added | release_year | duration |
|---|---|---|---|---|---|---|---|
| **934** | Movie | Bird Box | Susanne Bier | United States | December 21, 2018 | 2018 | 124 min |
| **4401** | TV Show | Narcos | NaN | United States, Colombia, Mexico | September 1, 2017 | 2017 | 3 Seasons |
| **4598** | Movie | Okja | Bong Joon Ho | South Korea, United States | June 28, 2017 | 2017 | 121 min |
| **5836** | TV Show | Stranger Things | NaN | United States | July 4, 2019 | 2019 | 3 Seasons |
| **6507** | Movie | The Irishman | Martin Scorsese | United States | November 27, 2019 | 2019 | 209 min |

**Code:**

```python
nf.isna().sum()
```

**The following is printed:**

```
type               0
title              0
director        2389
country          507
date_added        10
release_year       0
duration           0
dtype: int64
```

##### Question B1 (21 points)

**(a)** (4 points) Choose all that apply. Which statements about `nf.dropna()` are true?

- A. It keeps at most 5,398 rows.
- B. It keeps at least 4,881 rows.
- C. It keeps exactly 4,881 rows.
- D. It keeps all 7,787 rows and removes the `director`, `country` and `date_added` columns.

**(b)** (6 points)

**Code:**

```python
nf['label'] = "older"
nf.loc[nf.release_year >= 2019, 'label'] = "recent"
nf.loc[nf.type == "TV Show", 'label'] = "series"
nf[nf.title.isin(five)][['title', 'label']]
```

**The following is printed:**

| | title | label |
|---|---|---|
| **934** | Bird Box | ❶ |
| **4401** | Narcos | series |
| **4598** | Okja | older |
| **5836** | Stranger Things | ❷ |
| **6507** | The Irishman | ❸ |

Fill in **❶**, **❷** and **❸** (2 points each).

**❶** `______________`   **❷** `______________`   **❸** `______________`

**(c)** (4 points)

**Code:**

```python
nf['release_year'].describe()
```

**The following is printed:**

```
count    7787.000000
mean     2013.932580
std         8.757395
min      1925.000000
25%      2013.000000
50%      2017.000000
75%      2018.000000
max      2021.000000
Name: release_year, dtype: float64
```

Choose all that apply. Which statements does this output support?

- A. At least half of the titles were released in 2017 or later.
- B. At least a quarter of the titles were released in 2018 or later.
- C. Half of the titles were released before 2014.
- D. A quarter of the titles were released in 2013.

**(d)** (4 points)

**Code:**

```python
nf['minutes'] = nf['duration'].str.replace(" min", "").astype(int)
```

**The following is printed:**

```
ValueError: invalid literal for int() with base 10: '4 Seasons'
```

Choose one. Which change makes `minutes` a correct running time in minutes?

- A. Use `.astype(float)` instead of `.astype(int)`.
- B. Also add `.str.replace(" Seasons", "").str.replace(" Season", "")` before `.astype(int)`.
- C. Run the line on the movies only: `nf_movies = nf[nf.type == "Movie"]`, then the same line on `nf_movies`.
- D. Also add `.str.replace(" Seasons", "")` before `.astype(int)`.

**(e)** (3 points)

**Code:**

```python
print((nf.country == "United States").sum())
```

**The following is printed:**

```
2555
```

A manager asks how many titles in `nf` involve the United States. Is 2555 the right answer? Explain
why or why not. *(Maximum: 2 sentences.)*

##### Question B2 (14 points)

**Code:**

```python
nf['added'] = pd.to_datetime(nf['date_added'].str.strip())
nf['added_year'] = nf['added'].dt.year
print(nf['added'].max())
```

**The following is printed:**

```
2021-01-16 00:00:00
```

**Figure 1:**

![Figure 1](Final_countplot.png)

**(a)** (4 points) Choose one. Which line drew Figure 1?

- A. `sns.barplot(data=nf, x="added_year", y="release_year", hue="type")`
- B. `sns.boxplot(data=nf, x="added_year", y="release_year", hue="type")`
- C. `sns.countplot(data=nf, x="added_year", hue="type")`
- D. `sns.countplot(data=nf, x="type", hue="added_year")`

**(b)** (4 points) A manager looks at Figure 1 and concludes that Netflix sharply cut the number of
titles it added in 2021. Why does the chart not support that conclusion? *(Maximum: 2 sentences.)*

`nf_movies` holds only the movies, with each one's running time in a numeric `minutes` column.

**Code:**

```python
sns.boxplot(data=nf_movies, x="minutes")
```

**Figure 2:**

![Figure 2](Final_boxplot.png)

**(c)** (4 points) True or false — 2 points each.

1. In Figure 2, about half of the movies run between roughly 85 and 115 minutes.  **TRUE / FALSE**
2. Every circle in Figure 2 is a data-entry error and should be removed before analysis.  **TRUE / FALSE**

**(d)** (2 points) The team wants to see whether newer movies tend to be shorter. Choose all that apply.
Which lines draw a chart that answers this?

- A. `sns.countplot(data=nf_movies, x="release_year", hue="minutes")`
- B. `sns.lineplot(data=nf_movies, x="release_year", y="minutes")`
- C. `sns.histplot(data=nf_movies, x="minutes", hue="release_year")`
- D. `sns.scatterplot(data=nf_movies, x="release_year", y="minutes")`

### Solutions — Section B

**B1(a) — A and B.** `dropna()` keeps a row only if none of its values is missing.

- A ✓: the 2,389 rows with no director are removed whatever else happens, so at most 7,787 − 2,389 = 5,398 rows survive.
- B ✓: the most rows that can be removed is 2,389 + 507 + 10 = 2,906, if no row is missing two values at once, which leaves 4,881.
- C ✗: adding the missing counts assumes no row is missing two values; the output does not show the overlap. (Actually 5,193 rows are kept.)
- D ✗: by default `dropna()` removes rows, not columns.

**B1(b) — ❶ `older`, ❷ `series`, ❸ `recent`.**

- ❶ Bird Box (2018): `2018 >= 2019` is false, so it keeps the starting `"older"`.
- ❷ Stranger Things (TV show, 2019): the second line sets `"recent"`, then the third line overwrites it with `"series"`. Each `.loc` line runs in turn; they are not `if`/`elif`.
- ❸ The Irishman (movie, 2019): set to `"recent"`; the third line changes only TV shows.

**B1(c) — A and B.**

- A ✓: the median (`50%`) is 2017, so at least half were released in 2017 or later.
- B ✓: the `75%` value is 2018, so at least a quarter were released in 2018 or later.
- C ✗: 2013.9 is the mean, not the median; a few very old titles pull the mean down.
- D ✗: the `25%` row is a cut point: a quarter were released in 2013 **or earlier**. It is not the share of titles from 2013.

**B1(d) — C.** `duration` is in minutes for movies but in seasons for TV shows, so only the movies' values can become minutes.

- A: the problem is not whole vs decimal numbers; `"4 Seasons"` is not a number either way.
- B: runs without an error, but turns `"4 Seasons"` into 4 and stores it as if it were 4 minutes; a season count is not a running time.
- D: still fails on `"1 Season"`, and even if it ran, it would put season counts into a minutes column.

**B1(e) — No. `==` counts only titles whose country is exactly `"United States"`, so co-productions such as Narcos (`"United States, Colombia, Mexico"`) and Okja (`"South Korea, United States"`) are left out, and the true number is higher.** (Actually 3,297 titles involve the United States.)

**B2(a) — C.** A count plot draws one bar per year with the number of rows in it, the two types side by side.

- A `barplot` with `y="release_year"`: draws the **average release year** for each added year (bars around 2,000 tall), not a count.
- B `boxplot`: draws the **spread of release years** for each added year and type, not a count.
- D `countplot` with `x="type"`: also counts, but puts the two types on the axis and the years in colour, giving two groups of bars rather than one group per year.

**B2(b) — The data ends on 16 January 2021, so the 2021 bar counts about two weeks of additions while every other bar counts a full year.**

**B2(c)1 — TRUE.** The box runs from about 86 to 114 minutes, and a box holds the middle half of the values.

**B2(c)2 — FALSE.** Circles are values far from the rest (here, short films and long ones such as the 209-minute *The Irishman*), not proof of an error; each needs checking before anything is removed.

**B2(d) — B and D.**

- B ✓: a line of the average running time per release year shows the trend over time.
- D ✓: one point per movie, release year against minutes, shows the relationship between two numeric columns.
- A ✗: counts movies per year, with hundreds of different running times as colours; the length trend cannot be read.
- C ✗: shows the spread of running times, with dozens of release years as colours; the same problem the other way round.

---

#### Section C (20 points)

An insurer assigns every repair claim to one of its claims officers, and the car is repaired at one
of the insurer's repair shops.

`claims` has one row per claim; `amount` is the repair bill, still missing for claims not yet priced.

**Code:**

```python
print(claims.shape)
claims.head(4)
```

**The following is printed:**

```
(2100, 4)
```

| | claim_id | officer_id | shop_id | amount |
|---|---|---|---|---|
| **0** | C_1 | O_12 | R_10 | 1830.0 |
| **1** | C_2 | O_15 | R_6 | 2210.0 |
| **2** | C_3 | O_2 | R_7 | 4070.0 |
| **3** | C_4 | O_7 | R_1 | 1590.0 |

**Code:**

```python
shops
```

**The following is printed:**

| | shop_id | city |
|---|---|---|
| **0** | R_1 | Boston |
| **1** | R_2 | Quincy |
| **2** | R_3 | Boston |
| **3** | R_4 | Cambridge |
| **4** | R_4 | Somerville |
| **5** | R_5 | Newton |
| **6** | R_6 | Boston |
| **7** | R_7 | Waltham |
| **8** | R_8 | Quincy |
| **9** | R_9 | Medford |
| **10** | R_10 | Newton |

##### Question C1 (10 points)

**Code:**

```python
print(claims.shop_id.value_counts())
merged = pd.merge(claims, shops, on="shop_id", how="left")
```

**The following is printed:**

```
shop_id
R_3     278
R_9     215
R_1     214
R_7     213
R_4     207
R_2     207
R_8     195
R_5     192
R_6     191
R_10    188
Name: count, dtype: int64
```

**(a)** (4 points) Choose one. How many rows does `merged` have?

- A. 2,100
- B. 2,101
- C. 2,111
- D. 2,307

**(b)** (3 points) Choose all that apply. Adding which of these to the `pd.merge` call would have
made it stop with an error?

- A. `validate="one_to_one"`
- B. `validate="one_to_many"`
- C. `validate="many_to_one"`
- D. `validate="many_to_many"`

**(c)** (3 points) The insurer's current list of approved shops, as seen in the code, has dropped R_10 and added R_11.

**Code:**

```python
approved = pd.DataFrame({'shop_id': ['R_1', 'R_2', 'R_3', 'R_4', 'R_5',
                                     'R_6', 'R_7', 'R_8', 'R_9', 'R_11']})
inner = pd.merge(claims, approved, on='shop_id', how='inner')
left  = pd.merge(claims, approved, on='shop_id', how='left')
right = pd.merge(claims, approved, on='shop_id', how='right')
print(inner.shape, left.shape, right.shape)
```

**The following is printed:**

```
(1912, 4) (2100, 4) (1913, 4)
```

Choose all that apply. Which statements are true?

- A. 188 claims went to a shop that is not in `approved`.
- B. `right` has a row for R_11, even though no claim went there.
- C. `inner` has a row for every shop in `approved`.
- D. `left` has a row for R_11.

##### Question C2 (10 points)

**(a)** (6 points)

**Code:**

```python
summary = (claims
           .groupby('shop_id', as_index=False)
           .agg(n_claims=('claim_id', 'count'),
                avg_bill=('amount', 'mean'))
           .sort_values('avg_bill', ascending=False))
summary.head(3).round(1)
```

**The following is printed:**

| | shop_id | n_claims | avg_bill |
|---|---|---|---|
| **5** | R_5 | 192 | 4411.7 |
| **8** | R_8 | 195 | 4183.8 |
| **3** | R_3 | 278 | 3495.3 |

1. (2 points) Choose one. How many rows does `summary` have?

   - A. 3
   - B. 10
   - C. 11
   - D. It depends on how many claims have no `amount`.

2. (4 points) Choose all that apply. Which statements can be concluded from this output?

   - A. No shop has a higher average bill than R_5.
   - B. Every shop not shown has an average bill of 3495.3 or less.
   - C. R_8's bills add up to more than R_5's, because R_8 handled more claims.
   - D. R_3 handled the third-most claims of all the shops.

**(b)** (4 points)

**Code:**

```python
priced = claims.dropna()
pd.pivot_table(priced, index='shop_id', values='amount', aggfunc='mean', margins=True).round()
```

**The following is printed:**

```
         amount
shop_id
R_1      2206.0
R_10     3316.0
R_2      3069.0
R_3      3495.0
R_4      2024.0
R_5      4412.0
R_6      2581.0
R_7      2812.0
R_8      4184.0
R_9      2425.0
All      3043.0
```

Choose all that apply. Which of these describe **3043.0**?

- A. The average bill over all the claims in `priced`.
- B. The average of the ten shop averages above it.
- C. The total of all the bills in `priced`, divided by the number of rows in `priced`.
- D. The total of all the bills in `priced`.

### Solutions — Section C

**C1(a) — D, 2,307.** `R_4` appears twice in `shops`, so each of its 207 claims matches two rows and comes out twice: 2,100 + 207 = 2,307.

- A 2,100: a left join keeps every left row, but a key that repeats on the right makes extra rows.
- B 2,101: the duplicate adds one row per matching claim, not one in total.
- C 2,111: a merge matches rows; it does not stack the two tables.

**C1(b) — A, B and C.**

- C ✓ `many_to_one`: many claims per shop, each shop once in `shops`. It stops because `R_4` repeats in `shops`.
- A ✓ `one_to_one` and B ✓ `one_to_many`: both also require each `shop_id` to appear only once in `claims`, which is false (278 claims for R_3 alone), so both stop too.
- D ✗ `many_to_many`: allows repeats on both sides, so it never stops.

**C1(c) — A and B.**

- A ✓: `left` keeps all 2,100 claims and `inner` keeps only the 1,912 whose shop is in `approved`; the difference, 188, is the R_10 claims.
- B ✓: a right join keeps every row of `approved`; R_11 matches no claim, so it adds one row (1,912 + 1 = 1,913).
- C ✗: an inner join keeps only matches; R_11 has no claims, so it drops out.
- D ✗: a left join keeps only the shops that appear in `claims`, and no claim went to R_11.

**C2(a)1 — B, 10.** One row per shop; `.head(3)` only limits what is printed.

- A 3: that is only what `head(3)` shows. C 11: the rows of `shops`, which this code never uses. D: claims with a missing `amount` still belong to a shop, so there is one row per shop either way.

**C2(a)2 — A and B.** The table is sorted by `avg_bill`, largest first, and `summary` holds all ten shops.

- A ✓: R_5 is first in a descending sort.
- B ✓: the seven shops not printed come after R_3 in the sort, so none is above 3495.3.
- C ✗: three more claims do not outweigh a bill that is about 230 higher on average; nothing in the output shows that R_8's total is bigger. (Actually R_5's bills total 785,280 and R_8's 761,450.)
- D ✗: the rows are sorted by average bill, not by number of claims, and the other seven shops' counts are not shown.

**C2(b) — A and C** (two wordings of the same number). `margins=True` computes the `All` row from all the rows of `priced` at once.

- B ✗: an average of averages, which differs when the groups have different sizes. (It would be 3,052 here.)
- D ✗: with `aggfunc='mean'`, the `All` row is an average too, not a total. A total of about 2,000 bills would be millions, not 3,043.

---

#### Section D (20 points)

A film studio wants to know, before a film comes out, whether it will make money.
`movies` has one row per film. `budget` is what the film cost to make; `domestic` is its US box
office; `worldwide` is its box office everywhere, including the US. All three are in millions of
dollars. `made_money` is True when `worldwide` is larger than `budget`. `year` is the year the film
came out, `genre` is its genre (such as Comedy), and `rating` is its US age rating (such as PG-13).

**Code:**

```python
movies = pd.read_csv(DATA + "movies.csv")
movies.head(3)
```

**The following is printed:**

| | movie | year | genre | rating | budget | domestic | worldwide | made_money |
|---|---|---|---|---|---|---|---|---|
| **0** | Evan Almighty | 2007 | Comedy | PG | 175.0 | 100.3 | 174.1 | False |
| **1** | Waterworld | 1995 | Action | PG-13 | 175.0 | 88.2 | 264.2 | True |
| **2** | King Arthur: Legend of the Sword | 2017 | Adventure | PG-13 | 175.0 | 39.2 | 140.0 | False |

##### Question D1 (10 points)

**Code:**

```python
X = movies[['budget', 'year']]
y = movies['made_money']
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=595, stratify=y)

model = DecisionTreeClassifier(max_depth=3, min_samples_leaf=50, random_state=595)
model.fit(X_train, y_train)
y_pred = model.predict(X_test)

print("accuracy:", round(accuracy_score(y_test, y_pred), 3))
print(pd.DataFrame(confusion_matrix(y_test, y_pred),
                   index=["actual False", "actual True"],
                   columns=["predicted False", "predicted True"]))
```

**The following is printed:**

```
accuracy: 0.684
              predicted False  predicted True
actual False                0             215
actual True                 0             466
```

**(a)** (4 points) Choose all that apply. Which statements are true?

- A. The model predicts that every test film made money.
- B. The model is exactly as accurate as always predicting "made money".
- C. The model correctly flags about 68% of the films that lost money.
- D. Because 0.684 is well above 0.5, the model is clearly better than guessing.

**(b)** (3 points) The analyst wants to add more columns to `X`. The studio will run the model on
finished films, one month before their release. Choose all that apply. Which of these columns can
the model use?

- A. `domestic`
- B. `rating`
- C. `genre`
- D. `worldwide`

**(c)** (3 points) The analyst refits the first model with `class_weight="balanced"`.

**Code:**

```python
balanced = DecisionTreeClassifier(max_depth=3, min_samples_leaf=50,
                                  class_weight="balanced", random_state=595)
balanced.fit(X_train, y_train)
balanced_pred = balanced.predict(X_test)

print("accuracy:", round(accuracy_score(y_test, balanced_pred), 3))
print(pd.DataFrame(confusion_matrix(y_test, balanced_pred),
                   index=["actual False", "actual True"],
                   columns=["predicted False", "predicted True"]))
```

**The following is printed:**

```
accuracy: 0.609
              predicted False  predicted True
actual False              159              56
actual True               210             256
```

The studio's main worry is backing a film that loses money. Choose one. Which number best shows
how well the balanced model serves that goal?

- A. 0.609
- B. 56 / 215
- C. 159 / 369
- D. 256 / 466

##### Question D2 (10 points)

The analyst now predicts `worldwide` itself, in millions of dollars.

**Code:**

```python
X = movies[['budget', 'year']]
y = movies['worldwide']
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=595)

linear = LinearRegression()
linear.fit(X_train, y_train)
tree = DecisionTreeRegressor(max_depth=8, random_state=595)
tree.fit(X_train, y_train)

rows = []
for name, m in [("Linear Regression", linear), ("Decision Tree", tree)]:
    rows.append({"model": name,
                 "train R2": r2_score(y_train, m.predict(X_train)),
                 "test R2": r2_score(y_test, m.predict(X_test)),
                 "test MAE": mean_absolute_error(y_test, m.predict(X_test))})
pd.DataFrame(rows).round(2)
```

**The following is printed:**

| | model | train R2 | test R2 | test MAE |
|---|---|---|---|---|
| **0** | Linear Regression | 0.43 | 0.41 | 57.79 |
| **1** | Decision Tree | 0.66 | 0.20 | 63.75 |

**(a)** (4 points) Choose all that apply. Which statements are true?

- A. On films it has not seen, the linear model's predictions miss by about $58 million on average.
- B. A deeper tree would predict new films better than this one.
- C. A shallower tree would likely predict new films better than this one.
- D. The linear model is overfitting, because its test R² is lower than its training R².

**(b)** (3 points) The studio could decide whether to back a film with Question D1's classifier,
or by comparing this linear model's predicted `worldwide` with the film's budget. Give one thing
the regression approach tells the studio that the classifier cannot. *(Maximum: 2 sentences.)*

**(c)** (3 points)

**Code:**

```python
new_film = pd.DataFrame({'budget': [100.0], 'year': [2018]})
linear.predict(new_film).round(1)
```

**The following is printed:**

```
array([269.6])
```

Choose one. Which is the best way to report this prediction to the studio?

- A. "This film will make $269.6 million worldwide."
- B. "The film should make about $270 million worldwide, though this model's predictions are typically off by around $58 million."
- C. "The film should make about $270 million worldwide, and this figure is accurate to within 41%, since the model's test R² is 0.41."
- D. "The film will certainly make between $212 million and $327 million worldwide, since this model's predictions are off by around $58 million on average."

### Solutions — Section D

**D1(a) — A and B.**

- A ✓: the `predicted False` column is all zeros.
- B ✓: predicting True for every film is right on exactly the 466 of 681 test films that made money, 0.684: the baseline. This model is the baseline.
- C ✗: it flags none of the 215 money-losing films (0 in the top-left cell); 68% is the overall accuracy.
- D ✗: the bar to beat is the baseline (0.684), not 0.5, and the model only matches it.

**D1(b) — B and C.**

- B ✓ `rating` and C ✓ `genre`: a finished film has both a month before release.
- A ✗ `domestic` and D ✗ `worldwide`: box office exists only after release, so the model could not use them a month before; `worldwide` also defines the answer itself.

**D1(c) — B, 56 / 215.** Of the 215 test films that really lost money, the balanced model would still back 56 (it predicts they make money). That share of missed money-losers is exactly the studio's worry; smaller is better.

- A 0.609: overall accuracy mixes both kinds of mistake.
- C 159 / 369: of the films flagged as losers, the share that really lost (precision); that matters when false alarms are costly, not when missed losers are.
- D 256 / 466: how well it recognises the money-makers, the other class.

**D2(a) — A and C.**

- A ✓: MAE is in the target's units, here $ millions, and is the average size of a miss on the test films.
- B ✗: the tree is already overfitting (R² 0.66 on training films, 0.20 on new ones); a deeper tree fits the training films even more closely and does worse on new ones.
- C ✓: that large train/test gap is overfitting, and a shallower tree memorises less.
- D ✗: 0.43 vs 0.41 is almost no gap; overfitting shows as a large gap.

**D2(b) — How much money the film is expected to make or lose, not just yes or no; for example, a film predicted to clear its budget by $150 million is a safer bet than one predicted to clear it by $5 million.** The studio can also set its own margin, such as backing a film only if its predicted `worldwide` beats the budget by more than the typical error.

**D2(c) — B.** A prediction should come with its typical error, and MAE is that typical error in dollars.

- A: reports a single number as if it were certain.
- C: R² is the share of the variation the model explains, not the accuracy of one prediction.
- D: MAE is the average miss, not a guaranteed range; many films miss by more than $58 million, so "certainly" is false.
