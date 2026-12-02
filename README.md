# Projects-2
## LoveRead Book Catalog & Print Circulation Analysis

**Course:** SDS 307 · Modern Regression Analysis · Fall 2026  
**Project Type:** Individual Project  
**Notebook:** [book_circulation_analysis.ipynb](./Untitled13.ipynb) *(Tip: Rename your Colab file to `book_circulation_analysis.ipynb` before uploading)*  
**Dataset:** 10,002 scraped Russian book editions ([`loveread_books_data.csv`](./loveread_books_data.csv)) → 8,593 valid records after cleaning ([`loveread_books_cleaned.csv`](./loveread_books_cleaned.csv))
**Question:**
 What factors—such as book age, page count, title length, and publisher—are associated with higher print circulation on LoveRead?


---

### 1. Tech Stack

| Category | Tools / Libraries |
| :--- | :--- |
| **Web Scraping** | `BeautifulSoup`, `requests` |
| **Data Processing** | `pandas`, `numpy` |
| **Visualization** | `matplotlib`, `seaborn` |
| **Statistical & Predictive Modeling** | `scipy.stats`, `statsmodels`, `scikit-learn` |

---

### 2. Data Collection Pipeline

LoveRead (`loveread.ec`) catalog pages are static HTML, allowing direct HTTP scraping without browser automation:
1. Fetch book catalog and individual book detail pages with polite rate limiting and custom `User-Agent` headers.
2. Parse metadata fields (`title`, `author`, `publisher`, `publication_year`, `isbn`, `num_pages`, `circulation`, `format`, `language`) using `BeautifulSoup`.
3. Export raw scraped records incrementally to `loveread_books_data.csv`.
4. **Final raw dataset:** 10,002 rows × 10 fields.

---

### 3. Data Cleaning & Feature Engineering

#### Dataset Before vs After Cleaning

| Metric | Before Cleaning | After Cleaning |
| :--- | :--- | :--- |
| **Shape** | 10,002 × 10 | 8,593 × 13 |
| **Null Page Count (`num_pages`)** | 1,120 | 0 (dropped incomplete records) |
| **Null Print Circulation (`circulation`)** | 946 | 0 (dropped incomplete records) |
| **Null ISBN (`isbn`)** | 766 | 26 (primary ISBN extracted) |
| **Null Publisher (`publisher`)** | 734 | 24 (retained with valid metrics) |
| **Null Publication Year** | 514 | 0 (dropped incomplete records) |

#### 5-Step Cleaning Workflow
1. **Text & Unit Stripping:** Removed Russian unit suffixes (`" г"` from publication year, `" стр."` from page count, `" экз."` from circulation) and stripped extra whitespace.
2. **ISBN Normalization:** Split multi-ISBN strings (e.g., `"5-17-027746-6, 5-9725-0632-7"`) to retain the primary edition identifier.
3. **Missing Value Filtering:** Dropped 1,409 records missing core quantitative variables (`circulation`, `num_pages`, or `publication_year`) to preserve statistical integrity without artificial imputation.
4. **Type Conversion:** Converted `publication_year`, `num_pages`, and `circulation` from raw text strings to numeric (`float64`) types.
5. **Outlier Detection:** Inspected `circulation` and `num_pages` via IQR and log-scale distributions — extreme print runs (up to 1,800,000 copies for major bestsellers) were flagged and retained as genuine market observations.

#### Engineered Features

| Feature | Description |
| :--- | :--- |
| `book_age` | Years elapsed since publication (`2025 - publication_year`) |
| `title_length` | Character count of the book title |
| `has_upgrade` | Boolean indicator flagging reissued or updated editions |
| `log_circulation` | Natural logarithm $\ln(\text{circulation})$ to correct right-skewness in regression |

---

### 4. Exploratory Data Analysis (EDA)

#### Distribution Visualizations
1. **Print Circulation Distribution (Log Scale):**
   - Raw circulation is heavily right-skewed: median is **7,000 copies**, while the mean is **17,617 copies** due to mega-bestsellers reaching 1.8M copies.
   - Log transformation produces an approximately symmetric bell curve suitable for linear regression.
2. **Page Count Distribution (`num_pages`):**
   - Roughly normal distribution centered around a median of **356 pages** (IQR: 320–448 pages), reflecting standard paperback novel lengths.
3. **Publication Year Time Series (1980–2015):**
   - Catalog volume accelerates sharply in the 2000s, peaking between **2006 and 2010** (with 2010 reaching 1,335 cataloged titles) before tapering off in 2012–2015.
4. **Book Age vs. Log Circulation (Scatter + OLS Trend):**
   - Clear positive linear trend ($r = 0.28$), showing that older titles in the archive systematically recorded higher print runs than later editions.

#### Descriptive Statistics Summary

| Feature | Median | Mean | Std Dev | Q1 (25%) | Q3 (75%) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `circulation` (copies) | 7,000.00 | 17,616.52 | 48,289.43 | 5,000.00 | 13,000.00 |
| `num_pages` (pages) | 356.00 | 381.90 | 123.68 | 320.00 | 448.00 |
| `publication_year` | 2007.00 | 2006.25 | 4.10 | 2004.00 | 2009.00 |
| `book_age` (years) | 18.00 | 18.75 | 4.10 | 16.00 | 21.00 |
| `title_length` (chars) | 17.00 | 18.47 | 8.58 | 13.00 | 22.00 |

---

### 5. Hypothesis Testing & Regression Analysis

All hypotheses were evaluated on log-transformed circulation using two-sample t-tests and Ordinary Least Squares (OLS) multiple regression:

#### H1: Older books had larger print runs than newer books (Pre-2007 vs. 2007+)
- **Visualization:** Grouped bar chart & boxplot (Pre-2007 vs. 2007+)
- **Result:** **Confirmed** ($p = 3.75 \times 10^{-33}$)
- **Pre-2007 books:** Mean = 19,413 copies | Median = 10,000 copies
- **2007+ books:** Mean = 16,453 copies | Median = 7,000 copies

#### H2: Longer books ($\ge 400$ pages) have different print runs than shorter books ($< 400$ pages)
- **Visualization:** Grouped bar chart (`num_pages >= 400` vs. `< 400`)
- **Result:** **Statistically significant, small practical difference** ($p = 0.0074$)
- **Longer books ($\ge 400$ pages):** Mean = 16,313 copies | Median = 7,000 copies
- **Shorter books ($< 400$ pages):** Mean = 18,390 copies | Median = 7,000 copies

#### H3: Publisher identity significantly shifts expected print run size (OLS Regression)
- **Model:** $\ln(\text{circulation}) \sim \text{book\_age} + \text{num\_pages} + \text{title\_length} + \text{publisher}$ ($F = 121.2, p < 0.0001$)
- **Result:** **Confirmed** — Holding book age and page count constant, each additional year of book age increases expected print circulation by **~7.6%** ($p < 0.001$). Major publishers **Alfa-kniga** ($+44.9\%$ log-scale effect) and **Eksmo** ($+15.5\%$) achieve significantly higher per-edition print runs than smaller publishers, while **AST** prints smaller batches per individual edition.

---

### 6. Publisher, Author & Format Analysis

#### Top 10 Publishers in the Catalog
**Eksmo** and its imprints dominate the Russian commercial book market in this dataset:
1. **Эксмо (Eksmo):** 3,056 books (35.6%)
2. **АСТ (AST):** 487 books (5.7%)
3. **Эксмо, Домино:** 374 books (4.4%)
4. **Эксмо-Пресс:** 350 books (4.1%)
5. **Альфа-книга (Alfa-kniga):** 344 books (4.0%)
6. **Центрполиграф:** 329 books (3.8%)
7. **Азбука-классика:** 312 books (3.6%)
8. **Вече:** 245 books (2.9%)
9. **Амфора:** 188 books (2.2%)
10. **АСТ, Астрель:** 176 books (2.0%)

#### Prolific Authors & Physical Formats
- **Most Cataloged Authors:** Marina Serova (342 titles), Erle Stanley Gardner (161 titles), Chingiz Abdullaev (133 titles), Darya Dontsova (129 titles), and R.L. Stine (104 titles) — showing strong representation of detective fiction, mystery, and series publishing.
- **Dominant Print Format:** Standard pocket/trade paperback `84x108/32 (~130x205 mm)` accounts for over **56%** of all cataloged editions (4,855 books combined across spacing variants), followed by compact `70x90/32 (~113x165 mm)` editions (1,485 books).

---

### 7. Predictive Modeling: High-Circulation Classification

- **Task:** Classify books in the **top 30% of print circulation** ($\ge 10,100$ copies) as `"High Circulation"` (Class 1) vs. `"Standard Circulation"` (Class 0).
- **Model:** Random Forest Classifier (100 trees, 80/20 train-test split) achieving **70.7% test accuracy**.

#### Feature Importance (Ranked)
1. `title_length` (35.9%) — captures series/subtitle naming conventions
2. `book_age` (29.6%) — captures historical print-run era effects
3. `num_pages` (28.9%) — reflects book format and genre length
4. `publisher` indicators (5.6% combined across top publishers)
5. `has_upgrade` (< 0.1%)

---

### 8. Key Insights & Findings

1. **Historical Shift Toward Smaller Print Runs:** Older titles in the catalog have substantially larger print runs (+7.6% per year of age), reflecting the publishing industry's transition from massive single print runs in the early 2000s to smaller, more frequent print batches.
2. **Extreme Right-Skewness in Publishing:** While the typical book prints 7,000 copies, a small tail of mass-market hits reaches 100,000–1,800,000 copies, making log transformation essential for valid regression inference.
3. **Market Concentration:** Eksmo and its associated imprints account for over **44%** of all cataloged editions, demonstrating heavy consolidation in Russian-language commercial publishing.
4. **Length Does Not Drive Print Volume:** Page count shows virtually zero practical correlation with print circulation ($r = -0.02$ on log scale), indicating that publisher strategy and historical era matter far more than book thickness.

---

### 9. What I Learned (Personal Takeaways)

- **Turning raw scraped text into regression-ready variables:** Real-world web data rarely comes in clean numeric columns. Stripping Russian text units (`"стр."`, `"экз."`, `"г"`) and deciding when to drop incomplete rows versus impute values taught me how data cleaning choices directly shape downstream statistical reliability.
- **Why log transformations matter in regression:** Modeling raw print circulation produced distorted estimates due to multi-million-copy outliers. Applying a natural log transformation stabilized the variance and allowed me to interpret regression coefficients cleanly as percentage changes.
- **Communicating statistics in plain words:** Rather than just reporting $t$-statistics and $R^2$ values, framing findings around real publishing trends (such as declining average print runs over time and publisher market share) makes technical results immediately understandable to any reader.
## Graph
## EDA Visualization
![EDA Visualization Slide](eda_visualization_slide.png)

## Model Comparison Results
![Model Comparison Slide](model_comparison_slide.png)
