# making-tutorials

This repo explains, mostly to AI agents, how to take a source and turn it into a
learnr2 tutorial. The source is usually a book chapter, but it can also be an
article, or simply a statistical concept. The repo also holds example tutorials
made this way. It belongs to the [learnr2-tutorials](https://github.com/learnr2-tutorials)
organization and is shared publicly so others can read, borrow, and adapt it.

**This guidance builds on
[*Tutorials in the Age of AI*](https://ppbds.github.io/learnr2/articles/ai.html),
a vignette in the [learnr2](https://ppbds.github.io/learnr2/) package.** That
vignette sets out the philosophy: "Students no longer code. They check." Read it
first. The guide turns it into working rules and records the few places where it
departs from the vignette.

The guidance is plain Markdown and is not tied to any one AI tool. A project points
its agent here from whatever instruction file that agent reads (`AGENTS.md`,
`CLAUDE.md`, `GEMINI.md`, `.github/copilot-instructions.md`, …).

## What a tutorial is

An interactive learnr2 lesson that ships inside an R package. A student works
through it at their own pace. Most steps have the student direct an AI to change a
QMD file, render it, and paste evidence of what they did. Then the page shows our
answer and a short "knowledge drop".

## What you will be asked to do

Make a tutorial from one of three kinds of source:

1. **A book chapter.** "Here is a book chapter. Make a tutorial." This is the most
   common request. Current examples:
   [`ims.tutorials`](https://github.com/learnr2-tutorials/ims.tutorials), with one
   tutorial per chapter of
   [*Introduction to Modern Statistics*](https://openintrostat.github.io/ims/) by
   Mine Çetinkaya-Rundel and Johanna Hardin, and
   [`tidycensus.tutorials`](https://github.com/learnr2-tutorials/tidycensus.tutorials),
   with one tutorial per chapter of
   [*Analyzing US Census Data: Methods, Maps, and Models in R*](https://walker-data.com/census-r/)
   by Kyle Walker.
2. **An article.** "Here is an article. Make a tutorial." A paper, a report, or a
   piece of data journalism works much like a book chapter.
3. **A statistical concept.** "We want to teach selection effects using baseball
   data. Make a tutorial." Expect back-and-forth with the person before writing
   anything, to find a good example and dataset.

## Start here

1. Read the [guide](guide.md). §7 covers each kind of source.
2. Read the [style rules](style.md): prose, facts and links, formatting, code,
   data, figures, and numbers.
3. Read your project's own guide, which the project's instruction file points to.

## Example tutorials

The `examples/` folder holds example tutorials, one folder per tutorial. Use them
as models: when the guide and an example disagree, the guide wins, and the example
needs fixing. None are here yet.

## How projects use this repo

The guide and style rules are the **default contract**. A project's own guide reads
them in first, then adds only what is specific to that project. It may depart from a
rule here only by an **explicit, on-the-record override**: stated in its own guide,
named as a departure, and justified. Silent divergence is a bug. A lesson that
applies to every project gets fixed here, not in the project.

The projects that build on this repo are
[`ims.tutorials`](https://github.com/learnr2-tutorials/ims.tutorials) and
[`tidycensus.tutorials`](https://github.com/learnr2-tutorials/tidycensus.tutorials).
Each records its overrides in its own instruction file.

## Layout

```
README.md    this file
guide.md     the tutorial guide
style.md     the style rules
examples/    example tutorials, one folder each (not yet added)
```

## License

[MIT](LICENSE).
