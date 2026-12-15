# Projects

Every tutorial package in the [learnr2-tutorials](https://github.com/learnr2-tutorials) organization follows the [guide](guide.md) and the [style rules](style.md). This file lists each package, the source it is built from, and its tutorials in order, then the books chosen for collections not yet started. Use the completed packages as worked examples. Each package's project guide, its `PROJECT-GUIDE.md`, records where the package departs from the guide. When the guide and a tutorial disagree and the project guide records no departure, the guide wins, and the tutorial needs fixing.

When a package or a tutorial is added, renamed, or removed, update this file. Each tutorial's link goes to its folder, `inst/tutorials/<name>/`. The tutorial number is its `learnr2: ordering:` value.

## Completed projects

| Package | Source | Tutorials |
|---|---|---|
| [`openintro.modern`](#openintromodern) | [*Introduction to Modern Statistics*](https://openintrostat.github.io/ims/) by Mine Çetinkaya-Rundel and Johanna Hardin | 27, one per chapter |
| [`walker.census`](#walkercensus) | [*Analyzing US Census Data: Methods, Maps, and Models in R*](https://walker-data.com/census-r/) by Kyle Walker | 12, one per chapter |

### openintro.modern

[Repository](https://github.com/learnr2-tutorials/openintro.modern) · [Website](https://learnr2-tutorials.github.io/openintro.modern/) · [Project guide](https://github.com/learnr2-tutorials/openintro.modern/blob/main/PROJECT-GUIDE.md)

**Source:** [*Introduction to Modern Statistics*](https://openintrostat.github.io/ims/) by Mine Çetinkaya-Rundel and Johanna Hardin, a book.

| # | Tutorial | Source chapter |
|---|---|---|
| 1 | [Hello Data](https://github.com/learnr2-tutorials/openintro.modern/tree/main/inst/tutorials/hello-data) | [Chapter 1: Hello data](https://openintrostat.github.io/ims/data-hello.html) |
| 2 | [Study Design](https://github.com/learnr2-tutorials/openintro.modern/tree/main/inst/tutorials/study-design) | [Chapter 2: Study design](https://openintrostat.github.io/ims/data-design.html) |
| 3 | [Applications: Data](https://github.com/learnr2-tutorials/openintro.modern/tree/main/inst/tutorials/applications-data) | [Chapter 3: Applications: Data](https://openintrostat.github.io/ims/data-applications.html) |
| 4 | [Exploring Categorical Data](https://github.com/learnr2-tutorials/openintro.modern/tree/main/inst/tutorials/exploring-categorical-data) | [Chapter 4: Exploring categorical data](https://openintrostat.github.io/ims/explore-categorical.html) |
| 5 | [Exploring Numerical Data](https://github.com/learnr2-tutorials/openintro.modern/tree/main/inst/tutorials/exploring-numerical-data) | [Chapter 5: Exploring numerical data](https://openintrostat.github.io/ims/explore-numerical.html) |
| 6 | [Applications: Explore](https://github.com/learnr2-tutorials/openintro.modern/tree/main/inst/tutorials/applications-explore) | [Chapter 6: Applications: Explore](https://openintrostat.github.io/ims/explore-applications.html) |
| 7 | [Linear Regression with a Single Predictor](https://github.com/learnr2-tutorials/openintro.modern/tree/main/inst/tutorials/linear-regression-single) | [Chapter 7: Linear regression with a single predictor](https://openintrostat.github.io/ims/model-slr.html) |
| 8 | [Linear Regression with Multiple Predictors](https://github.com/learnr2-tutorials/openintro.modern/tree/main/inst/tutorials/linear-regression-multiple) | [Chapter 8: Linear regression with multiple predictors](https://openintrostat.github.io/ims/model-mlr.html) |
| 9 | [Logistic Regression](https://github.com/learnr2-tutorials/openintro.modern/tree/main/inst/tutorials/logistic-regression) | [Chapter 9: Logistic regression](https://openintrostat.github.io/ims/model-logistic.html) |
| 10 | [Applications: Model](https://github.com/learnr2-tutorials/openintro.modern/tree/main/inst/tutorials/applications-model) | [Chapter 10: Applications: Model](https://openintrostat.github.io/ims/model-applications.html) |
| 11 | [Hypothesis Testing with Randomization](https://github.com/learnr2-tutorials/openintro.modern/tree/main/inst/tutorials/hypothesis-testing) | [Chapter 11: Hypothesis testing with randomization](https://openintrostat.github.io/ims/foundations-randomization.html) |
| 12 | [Confidence Intervals with Bootstrapping](https://github.com/learnr2-tutorials/openintro.modern/tree/main/inst/tutorials/confidence-intervals-bootstrap) | [Chapter 12: Confidence intervals with bootstrapping](https://openintrostat.github.io/ims/foundations-bootstrapping.html) |
| 13 | [Inference with Mathematical Models](https://github.com/learnr2-tutorials/openintro.modern/tree/main/inst/tutorials/inference-mathematical-models) | [Chapter 13: Inference with mathematical models](https://openintrostat.github.io/ims/foundations-mathematical.html) |
| 14 | [Decision Errors](https://github.com/learnr2-tutorials/openintro.modern/tree/main/inst/tutorials/decision-errors) | [Chapter 14: Decision errors](https://openintrostat.github.io/ims/foundations-errors.html) |
| 15 | [Applications: Foundations](https://github.com/learnr2-tutorials/openintro.modern/tree/main/inst/tutorials/applications-foundations) | [Chapter 15: Applications: Foundations](https://openintrostat.github.io/ims/foundations-applications.html) |
| 16 | [Inference for a Single Proportion](https://github.com/learnr2-tutorials/openintro.modern/tree/main/inst/tutorials/inference-single-proportion) | [Chapter 16: Inference for a single proportion](https://openintrostat.github.io/ims/inference-one-prop.html) |
| 17 | [Inference for Comparing Two Proportions](https://github.com/learnr2-tutorials/openintro.modern/tree/main/inst/tutorials/comparing-two-proportions) | [Chapter 17: Inference for comparing two proportions](https://openintrostat.github.io/ims/inference-two-props.html) |
| 18 | [Inference for Two-Way Tables](https://github.com/learnr2-tutorials/openintro.modern/tree/main/inst/tutorials/inference-two-way-tables) | [Chapter 18: Inference for two-way tables](https://openintrostat.github.io/ims/inference-tables.html) |
| 19 | [Inference for a Single Mean](https://github.com/learnr2-tutorials/openintro.modern/tree/main/inst/tutorials/inference-single-mean) | [Chapter 19: Inference for a single mean](https://openintrostat.github.io/ims/inference-one-mean.html) |
| 20 | [Inference for Comparing Two Independent Means](https://github.com/learnr2-tutorials/openintro.modern/tree/main/inst/tutorials/comparing-independent-means) | [Chapter 20: Inference for comparing two independent means](https://openintrostat.github.io/ims/inference-two-means.html) |
| 21 | [Inference for Comparing Paired Means](https://github.com/learnr2-tutorials/openintro.modern/tree/main/inst/tutorials/comparing-paired-means) | [Chapter 21: Inference for comparing paired means](https://openintrostat.github.io/ims/inference-paired-means.html) |
| 22 | [Inference for Comparing Many Means](https://github.com/learnr2-tutorials/openintro.modern/tree/main/inst/tutorials/comparing-many-means) | [Chapter 22: Inference for comparing many means](https://openintrostat.github.io/ims/inference-many-means.html) |
| 23 | [Applications: Infer](https://github.com/learnr2-tutorials/openintro.modern/tree/main/inst/tutorials/applications-infer) | [Chapter 23: Applications: Infer](https://openintrostat.github.io/ims/inference-applications.html) |
| 24 | [Inference for Linear Regression with a Single Predictor](https://github.com/learnr2-tutorials/openintro.modern/tree/main/inst/tutorials/regression-single-inference) | [Chapter 24: Inference for linear regression with a single predictor](https://openintrostat.github.io/ims/inf-model-slr.html) |
| 25 | [Inference for Linear Regression with Multiple Predictors](https://github.com/learnr2-tutorials/openintro.modern/tree/main/inst/tutorials/regression-multiple-inference) | [Chapter 25: Inference for linear regression with multiple predictors](https://openintrostat.github.io/ims/inf-model-mlr.html) |
| 26 | [Inference for Logistic Regression](https://github.com/learnr2-tutorials/openintro.modern/tree/main/inst/tutorials/logistic-regression-inference) | [Chapter 26: Inference for logistic regression](https://openintrostat.github.io/ims/inf-model-logistic.html) |
| 27 | [Applications: Model and Infer](https://github.com/learnr2-tutorials/openintro.modern/tree/main/inst/tutorials/applications-model-infer) | [Chapter 27: Applications: Model and infer](https://openintrostat.github.io/ims/inf-model-applications.html) |

### walker.census

[Repository](https://github.com/learnr2-tutorials/walker.census) · [Website](https://learnr2-tutorials.github.io/walker.census/) · [Project guide](https://github.com/learnr2-tutorials/walker.census/blob/main/PROJECT-GUIDE.md)

**Source:** [*Analyzing US Census Data: Methods, Maps, and Models in R*](https://walker-data.com/census-r/) by Kyle Walker, a book.

| # | Tutorial | Source chapter |
|---|---|---|
| 1 | [The United States Census and the R Programming Language](https://github.com/learnr2-tutorials/walker.census/tree/main/inst/tutorials/census-and-r) | [Chapter 1: The United States Census and the R programming language](https://walker-data.com/census-r/the-united-states-census-and-the-r-programming-language.html) |
| 2 | [An Introduction to Tidycensus](https://github.com/learnr2-tutorials/walker.census/tree/main/inst/tutorials/an-introduction-to-tidycensus) | [Chapter 2: An introduction to tidycensus](https://walker-data.com/census-r/an-introduction-to-tidycensus.html) |
| 3 | [Wrangling Census Data with Tidyverse Tools](https://github.com/learnr2-tutorials/walker.census/tree/main/inst/tutorials/wrangling-census-data) | [Chapter 3: Wrangling Census data with tidyverse tools](https://walker-data.com/census-r/wrangling-census-data-with-tidyverse-tools.html) |
| 4 | [Exploring US Census Data with Visualization](https://github.com/learnr2-tutorials/walker.census/tree/main/inst/tutorials/census-visualization) | [Chapter 4: Exploring US Census data with visualization](https://walker-data.com/census-r/exploring-us-census-data-with-visualization.html) |
| 5 | [Census Geographic Data and Applications in R](https://github.com/learnr2-tutorials/walker.census/tree/main/inst/tutorials/census-geographic-data) | [Chapter 5: Census geographic data and applications in R](https://walker-data.com/census-r/census-geographic-data-and-applications-in-r.html) |
| 6 | [Mapping Census Data with R](https://github.com/learnr2-tutorials/walker.census/tree/main/inst/tutorials/mapping-census-data) | [Chapter 6: Mapping Census data with R](https://walker-data.com/census-r/mapping-census-data-with-r.html) |
| 7 | [Spatial Analysis with US Census Data](https://github.com/learnr2-tutorials/walker.census/tree/main/inst/tutorials/spatial-analysis) | [Chapter 7: Spatial analysis with US Census data](https://walker-data.com/census-r/spatial-analysis-with-us-census-data.html) |
| 8 | [Modeling US Census Data](https://github.com/learnr2-tutorials/walker.census/tree/main/inst/tutorials/modeling-census-data) | [Chapter 8: Modeling US Census data](https://walker-data.com/census-r/modeling-us-census-data.html) |
| 9 | [Introduction to Census Microdata](https://github.com/learnr2-tutorials/walker.census/tree/main/inst/tutorials/introduction-to-microdata) | [Chapter 9: Introduction to Census microdata](https://walker-data.com/census-r/introduction-to-census-microdata.html) |
| 10 | [Analyzing Census Microdata](https://github.com/learnr2-tutorials/walker.census/tree/main/inst/tutorials/analyzing-census-microdata) | [Chapter 10: Analyzing Census microdata](https://walker-data.com/census-r/analyzing-census-microdata.html) |
| 11 | [Other Census and Government Data Resources](https://github.com/learnr2-tutorials/walker.census/tree/main/inst/tutorials/other-government-data) | [Chapter 11: Other Census and government data resources](https://walker-data.com/census-r/other-census-and-government-data-resources.html) |
| 12 | [Working with Census Data Outside the United States](https://github.com/learnr2-tutorials/walker.census/tree/main/inst/tutorials/census-data-outside-us) | [Chapter 12: Working with Census data outside the United States](https://walker-data.com/census-r/working-with-census-data-outside-the-united-states.html) |

## Forthcoming projects

Books chosen for a collection that does not exist yet, each in its latest edition. Each has its planned package name (guide §8, *Naming the package*). Work from a book's source files where they are public (guide §7, *A book chapter*).

| Name | Book | Edition | Authors | License | Source files |
|---|---|---|---|---|---|
| `openintro.statistics` | [*OpenIntro Statistics*](https://www.openintro.org/book/os/) | 4th, 2019 | David Diez, Mine Çetinkaya-Rundel, and Christopher D Barr | [CC BY-SA 3.0](https://github.com/OpenIntroStat/openintro-statistics/blob/master/LICENSE.md) | LaTeX, [OpenIntroStat/openintro-statistics](https://github.com/OpenIntroStat/openintro-statistics) |
| `openintro.highschool` | [*Advanced High School Statistics*](https://www.openintro.org/book/ahss/) | 4th, 2026 | Leah Dorazio, David Diez, Mine Çetinkaya-Rundel, and Christopher D Barr | [CC BY-SA 3.0](https://github.com/OpenIntroOrg/advanced-high-school-statistics/blob/master/LICENSE) | LaTeX, [OpenIntroOrg/advanced-high-school-statistics](https://github.com/OpenIntroOrg/advanced-high-school-statistics) |
| `openintro.biomedical` | [*Introductory Statistics for the Life and Biomedical Sciences*](https://www.openintro.org/book/biostat/) | 1st, 2020 | Julie Vu and David Harrington | CC BY-SA: [3.0](https://www.openintro.org/license) on openintro.org, [4.0](https://leanpub.com/biostat) on Leanpub. Check the book's copyright page. | None public. The [PDF](https://leanpub.com/biostat) only. |
| `openintro.randomization` | [*Introductory Statistics with Randomization and Simulation*](https://www.openintro.org/book/isrs/) | 1st, 2014 | David M Diez, Christopher D Barr, and Mine Çetinkaya-Rundel | [CC BY-SA 3.0](https://www.openintro.org/license) | None public. The PDF only. |

OpenIntro calls *Introductory Statistics with Randomization and Simulation* de-emphasized: *Introduction to Modern Statistics*, already a collection, is its successor. Decide whether it needs a collection of its own before starting one.
