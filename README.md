# Customer Data Cleaning & Entity Resolution Pipeline

A Python-based data-cleaning and entity-resolution project using
customer records from the **Juice Corner Ordering & Delivery System**
dataset.

The project explores customer-data quality, standardises identifying
fields, generates possible duplicate-record pairs, and applies
rule-based matching decisions. It is designed as a practical
demonstration of data preparation and entity matching techniques
relevant to restaurant, food-delivery, and customer-data workflows.

> **Dataset note:** Although this project was initially planned as a
> restaurant entity-resolution project, the table used for the matching
> workflow is `customers.csv`. Therefore, the implemented matching task
> is **customer entity resolution**, not restaurant-branch matching.

## Project objectives

-   Inspect and profile a relational customer dataset.
-   Identify missing values, exact duplicates, and repeated names.
-   Standardise customer names, email addresses, and phone numbers.
-   Generate candidate pairs from records with identical standardised
    names.
-   Compare candidate records using contact-field agreement.
-   Use RapidFuzz to explore string similarity for spelling variations.
-   Categorise candidate pairs for further investigation instead of
    automatically merging customers.
-   Export cleaned data, matching results, and a data-quality summary.

## Dataset

The project uses the `customers.csv` table from the Juice Corner
Ordering & Delivery System dataset.

The original customer table contains 5,000 rows and 12 columns:

-   `id`
-   `name`
-   `phone`
-   `email`
-   `password_hash`
-   `phone_verified`
-   `email_verified`
-   `loyalty_balance`
-   `referral_code`
-   `referred_by`
-   `created_at`
-   `updated_at`

For the analysis, the following fields were excluded:

-   `password_hash` --- sensitive authentication data; never required
    for entity matching.
-   `referral_code` and `referred_by` --- outside the scope of this
    matching workflow.

The working dataset therefore contains 5,000 rows and 9 columns. Raw
phone numbers and email addresses should be treated as personal
information: do not publish them in screenshots, public repositories, or
reports.

## Technology stack

-   **Python** --- implementation
-   **Pandas** --- data loading, transformation, grouping, and reporting
-   **NumPy** --- missing-value handling and numerical utilities
-   **RapidFuzz** --- string similarity calculations
-   **Matplotlib / Seaborn** --- data visualisation
-   **Regular expressions (`re`)** --- text normalisation
-   **Google Colab / Jupyter Notebook** --- development environment

## Workflow

### 1. Data loading and exploration

The ZIP archive is extracted and the relevant customer CSV is loaded
into a Pandas DataFrame. The initial inspection covers dimensions,
columns, data types, sample records, and descriptive statistics.

### 2. Data-quality assessment

The workflow checks:

-   Missing values
-   Exact duplicate rows
-   Duplicate customer IDs
-   Repeated customer names
-   Duplicate email addresses
-   Duplicate phone numbers

### 3. Data standardisation

A working copy is created. The following normalisation is applied:

-   Names are converted to lowercase, trimmed, stripped of punctuation,
    and whitespace-normalised.
-   Emails are trimmed and converted to lowercase.
-   Phone values are converted to digit-only strings.

The original columns are retained alongside the normalised fields so
that transformations can be inspected.

### 4. Candidate generation

Records sharing the same normalised name are grouped. Every pair within
each repeated-name group is generated as a candidate pair.

This reduces the search space compared with comparing every customer
against every other customer. It does, however, only find exact
normalised-name groups; it will not discover spelling variants unless a
separate fuzzy candidate-generation step is used.

### 5. Candidate comparison and classification

For each candidate pair, the workflow compares the normalised email and
phone fields and records whether each field agrees.

The initial decision rules are:

  -----------------------------------------------------------------------
  Condition                           Classification
  ----------------------------------- -----------------------------------
  Email or phone agrees               Strong match candidate

  Contact fields do not agree and     Manual review --- name only
  name similarity is at least 90      

  Otherwise                           No match
  -----------------------------------------------------------------------

A similarity score is a string-similarity measure, **not a probability**
that two records belong to the same person. A strong match candidate
should still be checked before records are merged.

### 6. Fuzzy name similarity

RapidFuzz is used to calculate name similarity and identify spelling
variations. The notebook includes an initial all-pairs comparison
approach for this demonstration.

All-pairs comparison has quadratic time complexity and becomes expensive
as the dataset grows. A production pipeline should use scalable
candidate blocking (for example, phonetic keys, prefixes, or
locality-based blocks) before applying fuzzy comparisons.

### 7. Reporting and export

The notebook creates CSV outputs for the cleaned customer data,
candidate matching results, fuzzy matching results (if that cell is
run), and the data-quality report.

## Data-quality observations

The following observations were reported during the notebook run:

  -----------------------------------------------------------------------
  Metric                                                  Observed result
  ------------------------------ ----------------------------------------
  Customer records                                                  5,000

  Working columns after                                                 9
  excluding                      
  unnecessary/sensitive fields   

  Missing values in the working                                         0
  dataset                        

  Exact duplicate rows                                                  0

  Duplicate customer IDs                                                0

  Rows flagged by Pandas as                                         4,102
  repeated names (`duplicated()` 
  count)                         

  Distinct normalised names                                           877
  occurring more than once       

  Duplicate email values                                                0

  Duplicate phone values                                                0
  -----------------------------------------------------------------------

Repeated names do **not** establish that customer records are
duplicates. Different people can share the same name. In this dataset,
the absence of repeated email and phone values means that name-only
candidates should not be automatically merged.

## How to run

1.  Open the notebook in Google Colab or Jupyter.

2.  Install the required packages:

    ``` bash
    pip install pandas numpy rapidfuzz matplotlib seaborn
    ```

3.  Upload the dataset ZIP archive when prompted by the notebook.

4.  Extract the archive and confirm the path to `customers.csv`.

5.  Run the notebook cells in order.

6.  Review the matching summaries and inspect candidate pairs before
    interpreting them.

7.  Download the generated CSV outputs.

If running outside Colab, replace the Colab upload/extraction cells with
a local file path.

## Expected output files

Depending on which export cells are run, the project produces:

-   `cleaned_customer_data.csv`
-   `customer_entity_matching_results.csv`
-   `data_quality_report.csv`
-   `fuzzy_customer_matches.csv`

The matching output contains customer IDs and comparison results. Keep
any output containing personal information private; use redacted or
synthetic examples in a public portfolio.

## Limitations

-   The matching workflow is a prototype and has not been evaluated
    against a labelled ground-truth dataset.
-   No precision, recall, F1-score, or matching-accuracy claim is made.
-   Exact-name candidate generation misses misspellings and alternate
    spellings unless the fuzzy matching stage is used to generate
    candidates.
-   Name similarity alone cannot confirm identity.
-   Matching rules and thresholds are initial heuristics and require
    validation with reviewed examples.
-   Contact-field equality can be useful evidence, but shared or reused
    contact details can also create false matches.
-   The source table contains customer information. Sensitive fields and
    raw contact details must not be exposed in public outputs.

## Future improvements

-   Create a manually labelled validation sample of true matches and
    non-matches.
-   Measure precision, recall, and F1-score on that sample.
-   Add scalable blocking to reduce the number of fuzzy comparisons.
-   Combine name, email, phone, address, and other appropriate
    attributes with explicit missing-value handling.
-   Calibrate thresholds using reviewed examples rather than selecting
    them arbitrarily.
-   Add a human-review queue and retain an audit trail for merge
    decisions.
-   Extend entity resolution to restaurant branches and menu/product
    records using the corresponding tables in the relational dataset.
-   Add automated tests and a reproducible command-line pipeline.

## Repository structure

A suggested repository layout is:

``` text
customer-data-cleaning-entity-resolution/
├── data/
│   └── README.md              # Dataset source and access instructions; do not commit private data
├── notebooks/
│   └── Restaurant_Data_Cleaning_Entity_Resolution.ipynb
├── outputs/
│   ├── cleaned_customer_data.csv
│   ├── customer_entity_matching_results.csv
│   ├── data_quality_report.csv
│   └── fuzzy_customer_matches.csv
├── README.md
└── requirements.txt
```

Do not commit the original ZIP, customer contact details, password
hashes, or unredacted customer-level exports to a public Git repository.

## Summary

This project demonstrates a practical customer-data preparation and
entity-resolution workflow: profiling, standardisation, duplicate
analysis, candidate generation, fuzzy string comparison, rule-based
classification, and exportable quality reports. Its main design
principle is to **flag uncertain records for review rather than
automatically merging customers based on name similarity alone**.
