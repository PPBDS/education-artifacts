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

Books chosen for a collection that does not exist yet, each in its latest edition, grouped by subject. Work from a book's source files where they are public (guide §7, *A book chapter*).

A book's package name is chosen with care when its collection is taken up (guide §8, *Naming the package*); "Not chosen" marks the rest. Its edition, full author list, license, and source files were checked against the book's own pages and repos in December 2026. A year is given only where a page confirmed it. The license decides how much of the book a tutorial may copy (guide §7, *The source's license*): a book with no license stated is all rights reserved, so its tutorials restate it in their own words. Read the license again, and the book's copyright page, before writing any tutorial.

### Introductory statistics

| Name | Book | Edition | Authors | License | Source files |
|---|---|---|---|---|---|
| `openintro.statistics` | [*OpenIntro Statistics*](https://www.openintro.org/book/os/) | 4th, 2019 | David Diez, Mine Çetinkaya-Rundel, and Christopher D Barr | [CC BY-SA 3.0](https://github.com/OpenIntroStat/openintro-statistics/blob/master/LICENSE.md) | LaTeX, [OpenIntroStat/openintro-statistics](https://github.com/OpenIntroStat/openintro-statistics) |
| `openintro.highschool` | [*Advanced High School Statistics*](https://www.openintro.org/book/ahss/) | 4th, 2026 | Leah Dorazio, David Diez, Mine Çetinkaya-Rundel, and Christopher D Barr | [CC BY-SA 3.0](https://github.com/OpenIntroOrg/advanced-high-school-statistics/blob/master/LICENSE) | LaTeX, [OpenIntroOrg/advanced-high-school-statistics](https://github.com/OpenIntroOrg/advanced-high-school-statistics) |
| `openintro.biomedical` | [*Introductory Statistics for the Life and Biomedical Sciences*](https://www.openintro.org/book/biostat/) | 1st, 2020 | Julie Vu and David Harrington | CC BY-SA: [3.0](https://www.openintro.org/license) on openintro.org, [4.0](https://leanpub.com/biostat) on Leanpub. Check the book's copyright page. | None public. The [PDF](https://leanpub.com/biostat) only. |
| `openintro.randomization` | [*Introductory Statistics with Randomization and Simulation*](https://www.openintro.org/book/isrs/) | 1st, 2014 | David M Diez, Christopher D Barr, and Mine Çetinkaya-Rundel | [CC BY-SA 3.0](https://www.openintro.org/license) | None public. The PDF only. |
| Not chosen | [*Introductory Statistics*](https://openstax.org/details/books/introductory-statistics-2e) | 2nd | Barbara Illowsky and Susan Dean | [CC BY-NC-SA 4.0](https://openstax.org/books/introductory-statistics-2e/pages/preface). Some third-party art carries its own license. | CNXML, [openstax/osbooks-introductory-statistics-bundle](https://github.com/openstax/osbooks-introductory-statistics-bundle) |
| Not chosen | [*Statistical Inference via Data Science: A ModernDive into R and the Tidyverse*](https://moderndive.com/v2/) | 2nd | Chester Ismay, Albert Y. Kim, and Arturo Valdivia | [CC BY-NC-SA 4.0](https://moderndive.com/v2/) | R Markdown, [moderndive/ModernDive_book](https://github.com/moderndive/ModernDive_book), `v2` branch |
| Not chosen | [*Think Stats*](https://allendowney.github.io/ThinkStats) | 3rd | Allen B. Downey | [Creative Commons, non-commercial](https://allendowney.github.io/ThinkStats/); variant and version not stated. The repo's MIT license probably covers only the code. | Jupyter notebooks, [AllenDowney/ThinkStats](https://github.com/AllenDowney/ThinkStats) |
| Not chosen | [*Introduction to Probability*](https://probabilitybook.net) | [2nd, 2019](https://www.routledge.com/Introduction-to-Probability-Second-Edition/Blitzstein-Hwang/p/book/9781138369917) | Joseph K. Blitzstein and Jessica Hwang | None found; free PDF. Check the PDF's copyright page. | None public. The PDF only. |

OpenIntro calls *Introductory Statistics with Randomization and Simulation* de-emphasized: *Introduction to Modern Statistics*, already a collection, is its successor. Decide whether it needs a collection of its own before starting one.

### Statistical learning and machine learning

| Name | Book | Edition | Authors | License | Source files |
|---|---|---|---|---|---|
| Not chosen | [*An Introduction to Statistical Learning*](https://www.statlearning.com) | R: 2nd, 2021. Python: 2023. | Gareth James, Daniela Witten, Trevor Hastie, and Robert Tibshirani. The Python edition adds Jonathan Taylor. | [All rights reserved](https://www.statlearning.com); free PDFs. | None public. The Python labs only: [intro-stat-learning/ISLP_labs](https://github.com/intro-stat-learning/ISLP_labs) (BSD-2, code). |
| Not chosen | [*The Elements of Statistical Learning*](https://hastie.su.domains/ElemStatLearn) | 2nd, 2009 (12th printing, 2017) | Trevor Hastie, Robert Tibshirani, and Jerome Friedman | [All rights reserved](https://hastie.su.domains/ElemStatLearn/download.html) (Springer); free PDF by the publisher's permission. | None public. The PDF only. |
| Not chosen | [*Pattern Recognition and Machine Learning*](https://www.microsoft.com/en-us/research/people/cmbishop/prml-book) | 1st, 2006 | Christopher M. Bishop | None stated. Its figures may be reproduced for non-commercial use, with acknowledgement. | None public. The PDF only. |
| Not chosen | [*Deep Learning*](https://www.deeplearningbook.org) | 1st, 2016 | Ian Goodfellow, Yoshua Bengio, and Aaron Courville | None stated; free to read online. | None public. HTML only. |
| Not chosen | [*Probabilistic Machine Learning*](https://probml.github.io/pml-book) | Two volumes: *An Introduction*, 2022; *Advanced Topics*, 2023 | Kevin P. Murphy | [CC BY-NC-ND](https://probml.github.io/pml-book) for the draft PDFs; version not stated. | None public. The PDFs only; [probml/pml-book](https://github.com/probml/pml-book) and [probml/pml2-book](https://github.com/probml/pml2-book) hold releases and issues, under an MIT license for the repos. |
| Not chosen | [*Computer Age Statistical Inference*](https://hastie.su.domains/CASI) | 1st, 2016 (Student Edition, 2021) | Bradley Efron and Trevor Hastie | [Personal use only](https://hastie.su.domains/CASI); free PDF. | None public. The PDF only. |

### Bayesian

| Name | Book | Edition | Authors | License | Source files |
|---|---|---|---|---|---|
| Not chosen | [*Bayesian Data Analysis*](https://sites.stat.columbia.edu/gelman/book) | 3rd | Andrew Gelman, John B. Carlin, Hal S. Stern, David B. Dunson, Aki Vehtari, and Donald B. Rubin | None stated; [free PDF for non-commercial purposes](https://sites.stat.columbia.edu/gelman/book). | None public. Demo code only: [avehtari/BDA_R_demos](https://github.com/avehtari/BDA_R_demos), [avehtari/BDA_py_demos](https://github.com/avehtari/BDA_py_demos). |
| Not chosen | [*Bayes Rules!*](https://www.bayesrulesbook.com) | 1st | Alicia A. Johnson, Miles Q. Ott, and Mine Dogucu | [CC BY-NC-SA 4.0](https://www.bayesrulesbook.com/preface.html) | None found. The companion package is [bayes-rules/bayesrules](https://github.com/bayes-rules/bayesrules). |
| Not chosen | [*Think Bayes*](https://allendowney.github.io/ThinkBayes2) | 2nd, 2023 | Allen B. Downey | [CC BY-NC-SA 4.0](https://github.com/AllenDowney/ThinkBayes2), per the README. The repo's LICENSE.txt is MIT, probably for the code. | Jupyter notebooks, [AllenDowney/ThinkBayes2](https://github.com/AllenDowney/ThinkBayes2) |

### Regression and causal inference

| Name | Book | Edition | Authors | License | Source files |
|---|---|---|---|---|---|
| Not chosen | [*Regression and Other Stories*](https://avehtari.github.io/ROS-Examples) | 1st, 2020 | Andrew Gelman, Jennifer Hill, and Aki Vehtari | [Personal use only](https://avehtari.github.io/ROS-Examples/); no redistribution or derivative works. | None public. Example code and data only: [avehtari/ROS-Examples](https://github.com/avehtari/ROS-Examples) (no license). |
| Not chosen | [*Causal Inference: What If*](https://miguelhernan.org/whatifbook) | No edition number; revised online without a change log. Print edition planned. | Miguel A. Hernán and James M. Robins | None stated; [free PDF](https://miguelhernan.org/whatifbook), © Miguel Hernán. | None public. |
| Not chosen | [*Causal Inference: The Mixtape*](https://mixtape.scunning.com) | 2nd, in progress online (1st, Yale, 2021) | Scott Cunningham | None stated on the site. | None public. Data and code only: [scunning1975/mixtape](https://github.com/scunning1975/mixtape) (MIT). |

### Data science with R

| Name | Book | Edition | Authors | License | Source files |
|---|---|---|---|---|---|
| Not chosen | [*R for Data Science*](https://r4ds.hadley.nz) | 2nd | Hadley Wickham, Mine Çetinkaya-Rundel, and Garrett Grolemund | [CC BY-NC-ND 3.0 US](https://github.com/hadley/r4ds/blob/main/LICENSE) | Quarto, [hadley/r4ds](https://github.com/hadley/r4ds) |
| Not chosen | [*Advanced R*](https://adv-r.hadley.nz) | 2nd | Hadley Wickham | [CC BY-NC-SA 4.0](https://adv-r.hadley.nz); code also MIT. | R Markdown, [hadley/adv-r](https://github.com/hadley/adv-r) |
| Not chosen | [*ggplot2: Elegant Graphics for Data Analysis*](https://ggplot2-book.org) | 3rd, in progress online | Hadley Wickham, Danielle Navarro, and Thomas Lin Pedersen | [None](https://github.com/hadley/ggplot2-book/issues/163): free to read online by the publisher's permission. | Quarto, [hadley/ggplot2-book](https://github.com/hadley/ggplot2-book) |
| Not chosen | [*Tidy Modeling with R*](https://www.tmwr.org) | 1st (online version 1.0.0, 2023) | Max Kuhn and Julia Silge | [CC BY-NC-SA 4.0](https://github.com/tidymodels/TMwR/blob/main/README.md), for the online version. | R Markdown, [tidymodels/TMwR](https://github.com/tidymodels/TMwR) |
| Not chosen | *Introduction to Data Science*: [*Data Wrangling and Visualization with R*](https://rafalab.github.io/dsbook-part-1/) and [*Statistics and Prediction Algorithms Through Case Studies*](https://rafalab.github.io/dsbook-part-2/) | 2nd, in two parts | Rafael A. Irizarry | CC BY-NC-SA 4.0, stated in each part's index | Quarto, [rafalab/dsbook-part-1](https://github.com/rafalab/dsbook-part-1) and [rafalab/dsbook-part-2](https://github.com/rafalab/dsbook-part-2) |

The first edition of *Introduction to Data Science*, at [rafalab.dfci.harvard.edu/dsbook](https://rafalab.dfci.harvard.edu/dsbook), is marked out of date. Use the two parts of the second.

### Data science with Python

| Name | Book | Edition | Authors | License | Source files |
|---|---|---|---|---|---|
| Not chosen | [*Python Data Science Handbook*](https://jakevdp.github.io/PythonDataScienceHandbook) | 1st, 2016 | Jake VanderPlas | [CC BY-NC-ND 3.0](https://github.com/jakevdp/PythonDataScienceHandbook/blob/master/LICENSE-TEXT); code MIT. | Jupyter notebooks, [jakevdp/PythonDataScienceHandbook](https://github.com/jakevdp/PythonDataScienceHandbook) |
| Not chosen | [*Python for Data Analysis*](https://wesmckinney.com/book) | 3rd, 2022 | Wes McKinney | [All rights reserved](https://wesmckinney.com/book/); free to read online. Code MIT. | None public. Code notebooks only: [wesm/pydata-book](https://github.com/wesm/pydata-book), `3rd-edition` branch. |

### Forecasting

| Name | Book | Edition | Authors | License | Source files |
|---|---|---|---|---|---|
| Not chosen | [*Forecasting: Principles and Practice*](https://otexts.com/fpp3) | 3rd, 2021 in print; revised online since ([changelog](https://otexts.com/fpp3/changelog.html)) | Rob J Hyndman and George Athanasopoulos | None stated; free to read online. | None public. Data package only: [robjhyndman/fpp3](https://github.com/robjhyndman/fpp3). |
