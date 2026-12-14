# Chapter authoring guide

This is the authoring guide for **chapters**: book chapters, usually paired with a tutorial on the same topic. **Read §1–§3 before writing anything** — what a chapter is, how it relates to its tutorial, and the three ways you will be asked to make one. §4–§6 are reference. Read it together with the [shared rules](../shared/guide.md), which every artifact follows and this guide does not repeat.

## Contents

1. **Scope and contract** — which chapters this governs, the override protocol.
2. **The chapter and its tutorial** — depth versus concision, the chapter contains its tutorial, the stuck-student test, standing alone.
3. **The three requests** — chapter → tutorial, tutorial → chapter, topic → both.
4. **Writing a chapter** — the opening, real-world background, explaining slowly, structure.
5. **Code, data, and figures.**
6. **Checking a chapter.**

---

## 1. Scope and contract

This guide governs every chapter we write, in any Quarto book in this ecosystem. It does **not** govern other people's books that we turn into tutorials, such as [*Introduction to Modern Statistics*](https://openintrostat.github.io/ims/) by Mine Çetinkaya-Rundel and Johanna Hardin, or [*Analyzing US Census Data: Methods, Maps, and Models in R*](https://walker-data.com/census-r/) by Kyle Walker. Those chapters are source material (see §3).

**This guide is the default contract.** A project may override a rule, but only explicitly: stated in its own guide, named as a departure from this one, and justified. Silent divergence is a bug. The Primer, for example, gives every example chapter its Cardinal Virtues structure (Wisdom, Justice, Courage, Temperance), a paired predictive/causal question, and Preceptor and Population Tables. All of that lives in the Primer's own guide, not here.

**Shared rules.** Prose, facts and links, formatting, code, data, figures, and numbers follow the [shared rules](../shared/guide.md), the same as tutorials.

---

## 2. The chapter and its tutorial

### Depth versus concision

A tutorial is concise by nature. Its explanations are brief and its detail is limited, because a student reads at most two sentences between exercises. A chapter is the opposite. It is about the length of a short textbook chapter, like those in [*Introduction to Modern Statistics*](https://openintrostat.github.io/ims/), and it explains the same material slowly and in depth, with fuller examples than a tutorial can hold.

### The chapter contains its tutorial

Every concept, term, piece of code, result, and knowledge-drop point in the tutorial appears in the chapter, usually in the same words. The chapter then says more about each one. What the chapter leaves out is the tutorial's exercise machinery: the instructions telling the student what to do, the evidence they submit, the Continue buttons. Where the tutorial says *"plot X by Y,"* the chapter shows that plot and the code that makes it, then explains what the plot shows.

**Same order.** The chapter takes up the tutorial's material in the tutorial's order, so a student stuck on an exercise can find the passage that explains it.

### The stuck-student test

A student who is stuck on the tutorial reads the chapter, and the tutorial then becomes almost trivial. This is the test of every pair. Each step a student might find hard in the tutorial needs a passage in the chapter that explains it slowly. If an exercise would still puzzle a student who has read the chapter, the chapter is missing something.

### The chapter stands alone

A chapter can exist without a tutorial, and a reader who never opens the paired tutorial must understand everything in the chapter. So:

- **Define every term the chapter uses**, even one an earlier chapter defined. Chapters repeat definitions every time; tutorials space them out.
- **No meta-references.** The chapter never mentions its paired tutorial, its position in the curriculum, or the author's categories for organizing the material. The link runs one way: the tutorial names and links its chapter (tutorial guide §4, *Companion-text link*), and the chapter never names the tutorial.
- **Read, not worked.** A chapter has nothing to submit. A project may embed questions in a chapter only as a recorded override.

---

## 3. The three requests

### Chapter → tutorial

*"Here is a book chapter. Make a tutorial."* The tutorial guide governs the tutorial. When the chapter is ours, the tutorial is a condensation of it: the same data, the same code, the same terms, cut down to an exercise path. When the chapter is from someone else's book, it is source material only, and nothing in this guide applies to it.

### Tutorial → chapter

*"Here is a tutorial. Make a book chapter."*

1. **Inventory the tutorial.** Read all of it, including our answers and every knowledge drop. List what it teaches: each concept, term, piece of code, result, and knowledge-drop point. That list is the chapter's floor.
2. **Outline in the tutorial's order.** For each item on the list, decide what the chapter adds: a slower explanation, a worked example, more exploration of the data, background on the source.
3. **Write.** The tutorial's instructions become exposition. Our answer chunks become the chapter's code and output. Each knowledge drop becomes the core of a paragraph that says more.
4. **Check against the list** (§6), then apply the stuck-student test.

A tutorial that teaches a tool rather than an analysis — Git, a terminal, Quarto — becomes a chapter that walks through the same steps in prose. It shows every command, what the command prints, and a screenshot wherever the result is visual. It also explains what each step does and why. The Primer's [*Git and GitHub*](https://github.com/PPBDS/primer/blob/main/book/git-and-github.qmd) chapter is an example.

### Topic → both

*"We want to teach selection effects using baseball data. Make a chapter and a tutorial."* Do not start writing. First settle these with the person, which usually takes some back-and-forth:

- **The example and the dataset.** Propose a few candidates. Prefer rich data with an anomaly a student can discover (tutorial guide §4, *Analysis path*). Confirm the data is available from a stable source.
- **The question and the analysis path** — what the student will find, and in what order.
- **An outline of the chapter**, with the tutorial's topics marked within it.

Then write the tutorial first, and build the chapter around it using the tutorial → chapter steps. A chapter is easier to write against a finished tutorial than the reverse.

---

## 4. Writing a chapter

### The opening

Open with the problem: the question, why it matters to someone, and the data that can answer it. Do not open with the chapter itself. A quick check: if the opening paragraph uses *chapter*, *tutorial*, or a curriculum label to describe the chapter (rather than the problem), it is about the wrong subject. Rewrite it about the data, the question, or the real-world stakes.

### Real-world background

A central job of a chapter is to give the reader true factual depth about the problem and the data. Tutorials have no room for this, and chapters do. Useful background includes:

- the history of the data source: when it began, who collects it, how it has changed;
- the scale of the real-world problem, in actual numbers;
- how the data are measured or collected;
- who is in the data, and who is not.

**Background earns its place by being used later.** Choose facts that return in the analysis — a measurement procedure that matters when judging whether the data measure what the question asks, a screening step that matters when judging whom the data represent. A reader should be able to reach the later discussion and see why the chapter spent a paragraph on that fact earlier.

**No motivational filler.** Do not write sentences like *"this matters because…"* or *"most failures come from skipping this step."* The reader is already reading. What the reader needs is facts they do not have.

**Don't make things up** ([shared rules](../shared/guide.md) §2). The chapter links the source of each fact it gives.

### Explaining slowly

- **Define a term where it is first used**, with a concrete example.
- **Build in steps.** Show the intermediate results a tutorial skips: the data before and after each transformation, a rough plot before the finished one.
- **Give more examples than the tutorial can.** A second example, or a counter-example, often teaches what one example cannot.
- **Explore the data more fully.** Where the tutorial shows one or two plots, the chapter shows the distribution of each variable the analysis uses, and a paragraph names anything strange: missing values, outliers, coding quirks.
- **Explain, don't convince.** Depth means more facts, more steps, and more examples, not more words about why the material matters.

### Structure

- The chapter title is a `#` heading, sections are `##`, and subsections are `###` (capitalization per the [shared rules](../shared/guide.md) §3).
- Sections follow the tutorial's order (§2).
- End with a short summary that states what the chapter found or taught, with pointers to the one or two best sources for further reading.
- Quotations are welcome where they fit the material.

---

## 5. Code, data, and figures

### Code

- **Show the analysis code.** Every line of the tutorial's answer code appears in the chapter, along with the code for everything the chapter adds. A reader should be able to see the code behind any figure, table, or model. Whether that code is folded behind a "Show the code" button is a book-level choice in `_quarto.yml`.
- **Hide the presentation machinery** with `#| echo: false`: code that builds a display table, `knitr::include_graphics()` calls, and helper-function definitions.
- Code style follows the [shared rules](../shared/guide.md) §4.

### Data

- **Use the same data as the paired tutorial.** The general data rules (the full dataset, no fragile URLs at render time) are in the [shared rules](../shared/guide.md) §5.
- **Cache expensive chunks** with `#| cache: true`.

### Figures and numbers

Figures, alt text, rounding, and math follow the [shared rules](../shared/guide.md) §6–§7. One addition: every number in a chapter's prose comes from the rendered output, never from memory or an earlier draft.

---

## 6. Checking a chapter

1. **Render early and often.** Run `quarto render` on the chapter after every substantial change, and read the rendered HTML, not the source.
2. **Check every number** in the prose against the output it describes.
3. **Check it against its tutorial:**
   - **Coverage:** every item on the tutorial's inventory (§3) appears in the chapter.
   - **Order:** the chapter takes up the material in the tutorial's order.
   - **Consistency:** the same terms, data, code, and results on both sides.
   - **The stuck-student test:** read the tutorial's exercises as a student who has just read the chapter. Each one should be easy.
4. **Keep the pair in step.** When either side changes, update the other as part of the same piece of work.
