# education-artifacts

Guidance for AI agents that build education artifacts: the tutorials, book chapters, and class
exercises we teach data science with. It is shared publicly so others can read,
borrow, and adapt it.

The guides are plain Markdown and are not tied to any one AI tool. A project points
its agent here from whatever instruction file that agent reads (`AGENTS.md`,
`CLAUDE.md`, `GEMINI.md`, `.github/copilot-instructions.md`, …).

## The artifacts

**Tutorials.** Interactive learnr2 lessons that ship inside R packages. A student
works through them at their own pace. Most steps have the student direct an AI to
change a QMD file, render it, and paste evidence of what they did. Then the page
shows our answer and a short "knowledge drop".

**Chapters.** Book chapters, usually paired with a tutorial on the same topic,
though a chapter can stand alone. A tutorial is concise by nature: its explanations
are brief and its detail is limited. A chapter is the opposite. It is about the
length of a short textbook chapter, like those in
[*Introduction to Modern Statistics*](https://openintrostat.github.io/ims/), and it
explains the same material slowly and in depth, with fuller examples than a
tutorial can hold. A paired chapter contains essentially every word of its
tutorial. The test of a pair: a student who is stuck on the tutorial reads the
chapter, and then the tutorial then becomes almost trivial.

**Exercises.** Class exercises that students work in small groups during class
meetings, built from a tutorial/chapter pair. Not yet covered here.

## What you will be asked to do

Requests come in three shapes:

1. **Chapter → tutorial.** "Here is a book chapter. Make a tutorial." The chapter
   may be from someone else's book, such as
   [*Introduction to Modern Statistics*](https://openintrostat.github.io/ims/) by Mine Çetinkaya-Rundel and Johanna Hardin, or
   [*Analyzing US Census Data: Methods, Maps, and Models in R*](https://walker-data.com/census-r/) by Kyle Walker, or it may be one of ours. See current examples:
   [`ims.tutorials`](https://github.com/PPBDS/ims.tutorials), with one tutorial
   per chapter of *Introduction to Modern Statistics*, and
   [`tidycensus.tutorials`](https://github.com/PPBDS/tidycensus.tutorials), with one
   tutorial per chapter of *Analyzing US Census Data*.
2. **Tutorial → chapter.** "Here is a tutorial. Make a book chapter." For example,
   a chapter to pair with a `vscode.tutorials` tutorial.
3. **Topic → both.** "We want to teach selection effects using baseball data. Make
   a chapter and a tutorial." Expect back-and-forth with the person before writing
   anything, to find a good example and dataset.

## Start here

Whatever you are building, read the [shared rules](shared/guide.md): prose,
facts and links, formatting, code, data, figures, and numbers. Then read the guide
for your artifact:

| You are building… | Read |
|---|---|
| a tutorial | [`tutorials/guide.md`](tutorials/guide.md) |
| a chapter | [`chapters/guide.md`](chapters/guide.md) |
| an exercise | not yet written |

Then read your project's own guide, which the project's instruction file points to.

## How projects use this repo

The guides here are the **default contract**. A project's own guide reads them in
first, then adds only what is specific to that project. It may depart from a rule
here only by an **explicit, on-the-record override**: stated in its own guide,
named as a departure, and justified. Silent divergence is a bug. A lesson that
applies to every project gets fixed here, not in the project.

The projects that build on this repo:

- **`misc.tutorials`, `ims.tutorials`, `tidycensus.tutorials`**: tutorials that
  follow the tutorial guide with few or no departures.
- **`vscode.tutorials`** (and `tutorial.helpers`' own tutorials): the
  infrastructure tutorials that teach the tools every other tutorial assumes. They
  follow the tutorial guide with two recorded departures: no analysis arc, and a
  mechanics exception in the first few tutorials.
- **Preceptor's Primer** (`primer`, `primer.tutorials`, `primer.exercises`): its
  book chapters, tutorials, and class exercises. Everything built on the Cardinal
  Virtues (Wisdom, Justice, Courage, Temperance), Preceptor and Population Tables,
  and the Data Generating Mechanism is specific to the Primer and lives there.

## Layout

One folder per kind of artifact, each holding that artifact's guide, plus the
rules they share:

```
README.md            this file
shared/guide.md      the rules every artifact follows
tutorials/guide.md   the tutorial guide
chapters/guide.md    the chapter guide
```

## License

[MIT](LICENSE).
