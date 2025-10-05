# DA5401 – Assignment 5

**Manifold Visualization and Data Veracity in Multi-Label Classification**

---

* **Name:** Arkaprava Ghosh
* **Roll Number:** DA25C003

---

## Repository Structure

* **DA5401-JUL-NOV-2025-assignment5** (main repo)

  * **ghosharkaprava02**

    * **DA5401_A5_DA25C003.ipynb** → Main Jupyter Notebook
    * **README.md** → Documentation

---

## Documentation

This repository contains my submission for **Assignment 5** of DA5401.
The objective is to explore **data veracity challenges** in **multi-label gene expression classification** using **non-linear manifold learning** techniques — **t-SNE** and **Isomap**.

The notebook investigates how data visualization can help identify **noisy/ambiguous labels**, **outliers**, and **hard-to-learn samples** in the Yeast dataset.

---

## Contents of the Notebook

1. **Data Loading & Preprocessing**

   * Loaded the **Yeast dataset** (2,417 samples, 103 features, 14 labels) from ARFF format.
   * Parsed **label names** from the Mulan XML descriptor.
   * Created feature matrix `X` and multi-label matrix `Y`.
   * Standardized all features using **StandardScaler**.
   * For clearer visualization, grouped targets into:

     * Two most frequent **single-label classes**,
     * The most common **multi-label type**, and
     * An **“Other”** category.

2. **t-SNE Visualization (Part B)**

   * Applied **t-SNE** with multiple perplexity values: **5, 10, 20, 30, 40, 50, 100**.
   * Compared how varying perplexity affects **local vs global structure preservation**.
   * Generated 2D scatter plots color-coded by label groups.
   * Observed that:

     * Lower perplexity (5–10) captures fine-grained local clusters.
     * Medium perplexity (20–50) provides a balance between local and global structures.
     * High perplexity (100) smoothens the manifold but merges overlapping groups.
   * Identified **ambiguous regions** and **outliers**, pointing to possible **label noise** or **overlapping gene functions**.

3. **Isomap Visualization (Part C)**

   * Applied **Isomap** for 2D projection using geodesic distances.
   * Compared with t-SNE embeddings to study **global manifold structure**.
   * Found that Isomap preserves **overall data geometry** but separates clusters less distinctly.
   * Discussed how **manifold complexity** impacts the **difficulty of classification** tasks.

---

## Key Insights

* **t-SNE** effectively reveals **local neighborhood structures** and ambiguous overlapping regions.
* **Isomap** emphasizes **global connectivity** among samples, showing the broader manifold shape.
* Outliers and diffuse clusters highlight **data veracity challenges** like **noisy labels** or **inconsistent experiments**.
* **Feature standardization** significantly influences both algorithms’ performance.
* Visual exploration provides an intuitive way to assess dataset reliability in multi-label learning.

---

## Conclusion

This assignment demonstrates how **manifold learning** techniques such as **t-SNE** and **Isomap** can uncover **data veracity issues** in complex, multi-label datasets.
By examining both **local** and **global** structures, the analysis bridges the gap between **biological data interpretation** and **machine learning robustness**.
