# CS1910 — Introduction to Computing

Course materials for CS1910 at UPEI. Everything you need for lectures, labs, homework, and
reading is here.

## What's here

| Folder | What it is |
|---|---|
| [`book/`](book/) | The CS1910 Reader, the course text: one chapter notebook per topic |
| [`THINK_PYTHON_READINGS.md`](THINK_PYTHON_READINGS.md) | The matching sections of *Think Python* itself, for each topic |
| `lectures/` | Lecture slides, in-class handouts, and the workbook notebooks used in class |
| `labs/` | Lab notebooks |
| `practice/` | Practice workbooks to do on your own, one per topic |
| `homework/` | Homework assignments |
| `case_study/` | Case studies, done in groups |

Folders are numbered in teaching order: `01-Course-Orientation`, `02-Computational-Thinking`,
and so on. The same numbers line up across `book/`, `lectures/`, `labs/`, `practice/` and `homework/`,
so topic 08 is `08-Functions` in each of them.

## Textbook: the CS1910 Reader

The course text is the **CS1910 Reader**, in [`book/`](book/). It has one chapter for each
topic (02 to 14), in the order we teach them, so the chapter for this week's lecture is in the
folder with the same number. Each chapter is a notebook: open it in Colab, run the setup cell
at the top, then read and run the cells in order. [`book/README.md`](book/README.md) lists the
chapters and explains the setup cell.

The Reader is a remix of *Think Python* (3rd edition) by Allen B. Downey, rearranged to follow
CS1910, with extra material on computational thinking, `while` loops and problem solving
written for this course. It is licensed CC BY-NC-SA 4.0 (text) and MIT (code); see
[`book/LICENSE.md`](book/LICENSE.md).

*Think Python* itself is free to read online at <https://allendowney.github.io/ThinkPython/>.
If you would rather read it in its original order, or want a second explanation,
[`THINK_PYTHON_READINGS.md`](THINK_PYTHON_READINGS.md) lists its sections for each topic. Its
later chapters (classes, objects and more) go beyond this course if you want to keep going.

## Working with the notebooks

You do not need to install anything. Open any `.ipynb` in Google Colab and it will run.

**Getting your own copy:** in Colab, *File → Save a copy in Drive* before you start working,
or your changes will not be kept.

## Getting updates

This repo is updated through the term. To pull the latest:

```bash
git pull
```

If you would rather not use git, download individual notebooks from the GitHub page as you
need them.

---

*This repository is generated from the course's canonical repository. Please don't open pull
requests against it — bring corrections and questions to your instructor instead.*
