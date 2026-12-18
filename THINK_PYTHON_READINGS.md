# Extra reading: *Think Python*

*Think Python* (3rd edition) by Allen B. Downey is a free introduction to Python. Read it online at
<https://allendowney.github.io/ThinkPython/>. Every chapter page has a button that opens the chapter
as a notebook in Google Colab, so you can run the examples as you read.

Most of what is listed here is already in the [CS1910 Reader](book/README.md), our course text,
rearranged into the order we teach it. Use this page if you want to read *Think Python* itself.

This page lists, for each CS1910 topic, the sections of *Think Python* that go with it. Read them
alongside the lecture and the class workbook for the topic. Where *Think Python* skips something
we cover, the topic says so and points you to the workbook or lecture that does.

**A few things to know before you start:**

- *Think Python* teaches topics in a different order from us. It introduces functions (`def`)
  early, in Chapter 3, so many of its examples are inside a function even before we reach the
  Functions topic. If you see `def`, read past it: the part about the current topic still makes sense.
- The book draws with a module called `jupyturtle`. Its commands differ a little from the
  `turtle` commands we use in class.
- Every chapter ends with a **Debugging** section and a **Glossary**. Both are worth reading.
- The **Ask a virtual assistant** exercises at the end of each chapter are good practice
  for asking an AI tool useful questions and checking its answers.

---

## 1 — Course Orientation

- [Preface: Navigating the book](https://allendowney.github.io/ThinkPython/chap00.html#navigating-the-book) and [Getting started](https://allendowney.github.io/ThinkPython/chap00.html#getting-started): how the book and its notebooks work
- [1.6 Formal and natural languages](https://allendowney.github.io/ThinkPython/chap01.html#formal-and-natural-languages): why programming languages are so strict

## 2 — Computational Thinking

- [Chapter 1 introduction](https://allendowney.github.io/ThinkPython/chap01.html): programming as a way of thinking
- [4.1 The jupyturtle module](https://allendowney.github.io/ThinkPython/chap04.html#the-jupyturtle-module) and [4.2 Making a square](https://allendowney.github.io/ThinkPython/chap04.html#making-a-square): drawing with a turtle
- [4.3 Encapsulation and generalization](https://allendowney.github.io/ThinkPython/chap04.html#encapsulation-and-generalization) and [4.4 Approximating a circle](https://allendowney.github.io/ThinkPython/chap04.html#approximating-a-circle): breaking a drawing into parts and spotting the pattern
- [4.7 A development plan](https://allendowney.github.io/ThinkPython/chap04.html#a-development-plan): building a solution step by step

Chapter 4 uses `def`, which we meet in topic 8, so skim past it for now.
*Think Python* does not name the parts of computational thinking (decomposition, pattern
recognition, abstraction, algorithms) or teach pseudocode. For those, use
the Computational Thinking [class workbook](lectures/02-Computational-Thinking/CS1910_Computational-Thinking_Workbook.ipynb) and [practice workbook](practice/02-Computational-Thinking/CS1910_Computational-Thinking_TryAtHome.ipynb).

## 3 — Variables, Literals and Types

- [1.4 Strings](https://allendowney.github.io/ThinkPython/chap01.html#strings) and [1.5 Values and types](https://allendowney.github.io/ThinkPython/chap01.html#values-and-types): `int`, `float`, `str`, `type()`, and converting between types
- [2.1 Variables](https://allendowney.github.io/ThinkPython/chap02.html#variables), [2.2 State diagrams](https://allendowney.github.io/ThinkPython/chap02.html#state-diagrams) and [2.3 Variable names](https://allendowney.github.io/ThinkPython/chap02.html#variable-names): assignment, and the keywords you can't use as names
- [2.8 Comments](https://allendowney.github.io/ThinkPython/chap02.html#comments)
- [3.4 Repetition](https://allendowney.github.io/ThinkPython/chap03.html#repetition): a first look at `for` loops with `range()`
- [3.5 Variables and parameters are local](https://allendowney.github.io/ThinkPython/chap03.html#variables-and-parameters-are-local): scope
- [5.2 Boolean expressions](https://allendowney.github.io/ThinkPython/chap05.html#boolean-expressions): the `bool` type
- [6.2 And some have None](https://allendowney.github.io/ThinkPython/chap06.html#and-some-have-none): the value `None`

## 4 — Expressions

- [1.1 Arithmetic operators](https://allendowney.github.io/ThinkPython/chap01.html#arithmetic-operators) and [1.2 Expressions](https://allendowney.github.io/ThinkPython/chap01.html#expressions): operators, order of operations, and why `/` gives a `float`
- [1.3 Arithmetic functions](https://allendowney.github.io/ThinkPython/chap01.html#arithmetic-functions): `round` and `abs`
- [2.4 The import statement](https://allendowney.github.io/ThinkPython/chap02.html#the-import-statement) and [2.5 Expressions and statements](https://allendowney.github.io/ThinkPython/chap02.html#expressions-and-statements)
- [5.1 Integer division and modulus](https://allendowney.github.io/ThinkPython/chap05.html#integer-division-and-modulus): `//` and `%`
- [5.2 Boolean expressions](https://allendowney.github.io/ThinkPython/chap05.html#boolean-expressions) and [5.3 Logical operators](https://allendowney.github.io/ThinkPython/chap05.html#logical-operators): comparisons, `and`, `or`, `not`
- [5.7 Nested conditionals](https://allendowney.github.io/ThinkPython/chap05.html#nested-conditionals): chained comparisons like `0 < x < 10`
- [7.3 Updating variables](https://allendowney.github.io/ThinkPython/chap07.html#updating-variables): `+=`, `-=`, `*=`
- [18.4 Conditional expressions](https://allendowney.github.io/ThinkPython/chap18.html#conditional-expressions): `a if condition else b`

Short-circuit evaluation and floating-point rounding error are not in *Think Python*: see
the Expressions [class workbook](lectures/04-Expressions/CS1910_Expressions_Workbook.ipynb). The [practice workbook](practice/04-Expressions/CS1910_Expressions_TryAtHome.ipynb) also practises short-circuit evaluation.

## 5 — Input and Output

- [2.6 The print function](https://allendowney.github.io/ThinkPython/chap02.html#the-print-function) and [2.7 Arguments](https://allendowney.github.io/ThinkPython/chap02.html#arguments)
- [5.11 Keyboard input](https://allendowney.github.io/ThinkPython/chap05.html#keyboard-input): `input()` always gives you a string, and what happens when converting it fails
- [13.2 f-strings](https://allendowney.github.io/ThinkPython/chap13.html#f-strings): f-strings and format specifiers (this is in a later chapter, but it reads fine on its own)
- [7.1 Loops and strings](https://allendowney.github.io/ThinkPython/chap07.html#loops-and-strings): `print(..., end=' ')`
- [13.8 Debugging](https://allendowney.github.io/ThinkPython/chap13.html#debugging): `\t`, `\n` and other invisible characters
- [1.4 Strings](https://allendowney.github.io/ThinkPython/chap01.html#strings) (`len`) and [9.4 List operations](https://allendowney.github.io/ThinkPython/chap09.html#list-operations) (`sum`, `min`, `max`): built-in functions

For the full set of escape sequences, use the Input and Output [class workbook](lectures/05-Input-Output/CS1910_Input-Output_Workbook.ipynb) and [practice workbook](practice/05-Input-Output/CS1910_Input-Output_TryAtHome.ipynb).

## 6 — Decisions

- [5.2 Boolean expressions](https://allendowney.github.io/ThinkPython/chap05.html#boolean-expressions) and [5.3 Logical operators](https://allendowney.github.io/ThinkPython/chap05.html#logical-operators)
- [5.4 if statements](https://allendowney.github.io/ThinkPython/chap05.html#if-statements), [5.5 The else clause](https://allendowney.github.io/ThinkPython/chap05.html#the-else-clause) and [5.6 Chained conditionals](https://allendowney.github.io/ThinkPython/chap05.html#chained-conditionals): `if`, `else`, `elif`
- [5.7 Nested conditionals](https://allendowney.github.io/ThinkPython/chap05.html#nested-conditionals)
- [6.3 Return values and conditionals](https://allendowney.github.io/ThinkPython/chap06.html#return-values-and-conditionals) and [6.5 Boolean functions](https://allendowney.github.io/ThinkPython/chap06.html#boolean-functions): decisions inside functions (makes more sense after topic 8)
- [8.4 String comparison](https://allendowney.github.io/ThinkPython/chap08.html#string-comparison): how strings are ordered

Why `==` is unreliable for floats, and `math.isclose()`, are not in *Think Python*: see
the Decisions [class workbook](lectures/06-Decisions/CS1910_Decisions_Workbook.ipynb) and [practice workbook](practice/06-Decisions/CS1910_Decisions_TryAtHome.ipynb).

## 7 — Repetitions

- [3.4 Repetition](https://allendowney.github.io/ThinkPython/chap03.html#repetition): `for` loops and `range()`
- [7.1 Loops and strings](https://allendowney.github.io/ThinkPython/chap07.html#loops-and-strings): looping over a string
- [7.3 Updating variables](https://allendowney.github.io/ThinkPython/chap07.html#updating-variables) and [7.4 Looping and counting](https://allendowney.github.io/ThinkPython/chap07.html#looping-and-counting): the counter pattern
- [7.5 The in operator](https://allendowney.github.io/ThinkPython/chap07.html#the-in-operator) and [7.6 Search](https://allendowney.github.io/ThinkPython/chap07.html#search): searching with a loop
- [8.6 Writing files](https://allendowney.github.io/ThinkPython/chap08.html#writing-files): `break`

*Think Python* does **not** teach `while` loops or nested loops. For those, use
the Repetitions [class workbook](lectures/07-Repetitions/CS1910_Repetitions_Workbook.ipynb) and [practice workbook](practice/07-Repetitions/CS1910_Repetitions_TryAtHome.ipynb).

## 8 — Functions

- [3.1 Defining new functions](https://allendowney.github.io/ThinkPython/chap03.html#defining-new-functions), [3.2 Parameters](https://allendowney.github.io/ThinkPython/chap03.html#parameters) and [3.3 Calling functions](https://allendowney.github.io/ThinkPython/chap03.html#calling-functions)
- [3.5 Variables and parameters are local](https://allendowney.github.io/ThinkPython/chap03.html#variables-and-parameters-are-local) and [3.6 Stack diagrams](https://allendowney.github.io/ThinkPython/chap03.html#stack-diagrams): scope
- [3.8 Why functions?](https://allendowney.github.io/ThinkPython/chap03.html#why-functions)
- [4.3 Encapsulation and generalization](https://allendowney.github.io/ThinkPython/chap04.html#encapsulation-and-generalization) and [4.5 Refactoring](https://allendowney.github.io/ThinkPython/chap04.html#refactoring): turning repeated code into a function with parameters, and keyword arguments
- [4.8 Docstrings](https://allendowney.github.io/ThinkPython/chap04.html#docstrings)
- [6.1 Some functions have return values](https://allendowney.github.io/ThinkPython/chap06.html#some-functions-have-return-values) and [6.2 And some have None](https://allendowney.github.io/ThinkPython/chap06.html#and-some-have-none)
- [6.4 Incremental development](https://allendowney.github.io/ThinkPython/chap06.html#incremental-development) and [6.5 Boolean functions](https://allendowney.github.io/ThinkPython/chap06.html#boolean-functions)
- [6.9 Checking types](https://allendowney.github.io/ThinkPython/chap06.html#checking-types)
- [12.4 Optional parameters](https://allendowney.github.io/ThinkPython/chap12.html#optional-parameters): default arguments

Type hints are not in *Think Python*: see the Functions [class workbook](lectures/08-Functions/CS1910_Functions_Workbook.ipynb) and [practice workbook](practice/08-Functions/CS1910_Functions_TryAtHome.ipynb).
Sections 5.8–5.10 and 6.6–6.8 are about recursion, which CS1910 does not cover. Read them only if you're curious.

## 9 — Sequences

- [8.1 A string is a sequence](https://allendowney.github.io/ThinkPython/chap08.html#a-string-is-a-sequence): indexing, including negative indexes, and `IndexError`
- [8.2 String slices](https://allendowney.github.io/ThinkPython/chap08.html#string-slices)
- [8.3 Strings are immutable](https://allendowney.github.io/ThinkPython/chap08.html#strings-are-immutable)
- [8.4 String comparison](https://allendowney.github.io/ThinkPython/chap08.html#string-comparison)
- [8.5 String methods](https://allendowney.github.io/ThinkPython/chap08.html#string-methods) and [8.7 Find and replace](https://allendowney.github.io/ThinkPython/chap08.html#find-and-replace)
- [7.1 Loops and strings](https://allendowney.github.io/ThinkPython/chap07.html#loops-and-strings) and [7.5 The in operator](https://allendowney.github.io/ThinkPython/chap07.html#the-in-operator)

`str.find()` and slices with a step are not taught in *Think Python*: see
the Sequences [class workbook](lectures/09-Sequences/CS1910_Sequences_Workbook.ipynb) and [practice workbook](practice/09-Sequences/CS1910_Sequences_TryAtHome.ipynb). For how `ord()` values decide string order, see the
Sequences lecture. Sections 8.8–8.9 (regular
expressions) go beyond CS1910.

## 10 — Problem Solving and Debugging

*Think Python* has no single chapter on this. Instead, every chapter ends with a **Debugging**
section, so read the ones for the chapters you've covered. These are the most useful:

- [2.9 Debugging](https://allendowney.github.io/ThinkPython/chap02.html#debugging): syntax, runtime and semantic errors
- [3.7 Tracebacks](https://allendowney.github.io/ThinkPython/chap03.html#tracebacks): reading an error message
- [4.7 A development plan](https://allendowney.github.io/ThinkPython/chap04.html#a-development-plan)
- [6.4 Incremental development](https://allendowney.github.io/ThinkPython/chap06.html#incremental-development): adding `print` calls while you build
- [7.7 Doctest](https://allendowney.github.io/ThinkPython/chap07.html#doctest): writing test cases
- [13.8 Debugging](https://allendowney.github.io/ThinkPython/chap13.html#debugging): spotting invisible whitespace with `repr`
- [Chapter 19: Final thoughts](https://allendowney.github.io/ThinkPython/chap19.html): the "six R's" of debugging

For our four-stage problem-solving process, use the Problem Solving and Debugging
[class workbook](lectures/10-Problem-Solving-Debugging/CS1910_Problem-Solving-Debugging_Workbook.ipynb). For the debugger (`breakpoint()`), use the
[lab](labs/10-Problem-Solving-Debugging/CS1910_Problem-Solving-Debugging_Lab.ipynb) and the
[practice workbook](practice/10-Problem-Solving-Debugging/CS1910_Problem-Solving-Debugging_TryAtHome.ipynb).

## 11 — Lists

- [9.1 A list is a sequence](https://allendowney.github.io/ThinkPython/chap09.html#a-list-is-a-sequence), [9.2 Lists are mutable](https://allendowney.github.io/ThinkPython/chap09.html#lists-are-mutable) and [9.3 List slices](https://allendowney.github.io/ThinkPython/chap09.html#list-slices)
- [9.4 List operations](https://allendowney.github.io/ThinkPython/chap09.html#list-operations): `+`, `*`, `sum`, `min`, `max`
- [9.5 List methods](https://allendowney.github.io/ThinkPython/chap09.html#list-methods)
- [9.6 Lists and strings](https://allendowney.github.io/ThinkPython/chap09.html#lists-and-strings): `split` and `join`
- [9.7 Looping through a list](https://allendowney.github.io/ThinkPython/chap09.html#looping-through-a-list) and [9.8 Sorting lists](https://allendowney.github.io/ThinkPython/chap09.html#sorting-lists)
- [9.9 Objects and values](https://allendowney.github.io/ThinkPython/chap09.html#objects-and-values), [9.10 Aliasing](https://allendowney.github.io/ThinkPython/chap09.html#aliasing) and [9.11 List arguments](https://allendowney.github.io/ThinkPython/chap09.html#list-arguments): what happens when two names refer to the same list
- [9.13 Debugging](https://allendowney.github.io/ThinkPython/chap09.html#debugging): why list methods return `None`
- [7.5 The in operator](https://allendowney.github.io/ThinkPython/chap07.html#the-in-operator) and [7.6 Search](https://allendowney.github.io/ThinkPython/chap07.html#search)
- [11.5 Argument packing](https://allendowney.github.io/ThinkPython/chap11.html#argument-packing): the `*` operator
- [14.5 Copying](https://allendowney.github.io/ThinkPython/chap14.html#copying) and [16.6 Deep copy](https://allendowney.github.io/ThinkPython/chap16.html#deep-copy): shallow and deep copies (the examples use objects rather than lists, but the idea is the same)

The list methods `.index()`, `.copy()`, `.clear()`, `.reverse()`, `.count()` and `.sort()` are in
the Lists [class workbook](lectures/11-Lists/CS1910_Lists_Workbook.ipynb).

## 12 — Tuples and Comprehensions

- [11.1 Tuples are like lists](https://allendowney.github.io/ThinkPython/chap11.html#tuples-are-like-lists) and [11.2 But tuples are immutable](https://allendowney.github.io/ThinkPython/chap11.html#but-tuples-are-immutable)
- [11.3 Tuple assignment](https://allendowney.github.io/ThinkPython/chap11.html#tuple-assignment) and [11.4 Tuples as return values](https://allendowney.github.io/ThinkPython/chap11.html#tuples-as-return-values)
- [11.6 Zip](https://allendowney.github.io/ThinkPython/chap11.html#zip): `zip` and `enumerate`
- [11.7 Comparing and sorting](https://allendowney.github.io/ThinkPython/chap11.html#comparing-and-sorting): how tuples and lists are compared and sorted
- [18.5 List comprehensions](https://allendowney.github.io/ThinkPython/chap18.html#list-comprehensions)
- [9.1 A list is a sequence](https://allendowney.github.io/ThinkPython/chap09.html#a-list-is-a-sequence): lists inside lists

2D lists (grids, rows and columns) are not in *Think Python*: see
the Tuples and Comprehensions [class workbook](lectures/12-Tuples_Comprehensions/CS1910_Tuples_Comprehensions_Workbook.ipynb) and [practice workbook](practice/12-Tuples_Comprehensions/CS1910_Tuples_Comprehensions_TryAtHome.ipynb).

## 13 — Dictionaries

- [10.1 A dictionary is a mapping](https://allendowney.github.io/ThinkPython/chap10.html#a-dictionary-is-a-mapping) and [10.2 Creating dictionaries](https://allendowney.github.io/ThinkPython/chap10.html#creating-dictionaries)
- [10.3 The in operator](https://allendowney.github.io/ThinkPython/chap10.html#the-in-operator)
- [10.4 A collection of counters](https://allendowney.github.io/ThinkPython/chap10.html#a-collection-of-counters): counting with a dictionary
- [10.5 Looping and dictionaries](https://allendowney.github.io/ThinkPython/chap10.html#looping-and-dictionaries)
- [10.6 Lists and dictionaries](https://allendowney.github.io/ThinkPython/chap10.html#lists-and-dictionaries) and [10.7 Accumulating a list](https://allendowney.github.io/ThinkPython/chap10.html#accumulating-a-list): which values can be keys, and dictionaries of lists
- [10.11 Exercises](https://allendowney.github.io/ThinkPython/chap10.html#exercises): `.get(key, default)`
- [11.8 Inverting a dictionary](https://allendowney.github.io/ThinkPython/chap11.html#inverting-a-dictionary): looping with `.items()`
- [12.3 Word frequencies](https://allendowney.github.io/ThinkPython/chap12.html#word-frequencies) and [12.5 Dictionary subtraction](https://allendowney.github.io/ThinkPython/chap12.html#dictionary-subtraction)

Removing entries (`del`, `.pop()`), nested dictionaries, views and dictionary comprehensions are
in the Dictionaries [class workbook](lectures/13-Dictionaries/CS1910_Dictionaries_Workbook.ipynb) and [practice workbook](practice/13-Dictionaries/CS1910_Dictionaries_TryAtHome.ipynb).

## 14 — File Input/Output

- [Chapter 13 introduction](https://allendowney.github.io/ThinkPython/chap13.html) and [13.1 Filenames and paths](https://allendowney.github.io/ThinkPython/chap13.html#filenames-and-paths): why files outlast a program, and absolute and relative paths
- [7.2 Reading the word list](https://allendowney.github.io/ThinkPython/chap07.html#reading-the-word-list): reading a file line by line, and `.strip()`
- [8.6 Writing files](https://allendowney.github.io/ThinkPython/chap08.html#writing-files): writing and closing a file
- [9.6 Lists and strings](https://allendowney.github.io/ThinkPython/chap09.html#lists-and-strings): `split` and `join` for lines of data
- [13.2 f-strings](https://allendowney.github.io/ThinkPython/chap13.html#f-strings): writing numbers to a file
- [13.6 Checking for equivalent files](https://allendowney.github.io/ThinkPython/chap13.html#checking-for-equivalent-files): binary files
- [13.8 Debugging](https://allendowney.github.io/ThinkPython/chap13.html#debugging): whitespace problems in files

`with open(...) as f:` and append mode (`'a'`) are not in *Think Python*: see the File I/O
[Try at Home notebook](lectures/14-File-IO/CS1910_File-IO-TryAtHome_Handout.ipynb) and [practice workbook](practice/14-File-IO/CS1910_File-IO_TryAtHome.ipynb). Sections 13.3–13.7 (YAML,
shelve, walking directories) go beyond CS1910.

---

## Further reading

- [Chapter 12: Text Analysis and Generation](https://allendowney.github.io/ThinkPython/chap12.html) is close to the Spooky Authors case study.
- The Wordle exercise at the end of [Chapter 8](https://allendowney.github.io/ThinkPython/chap08.html#exercises) is a good warm-up for the Wordle case study.
- Chapters 14–17 introduce classes and objects, which go beyond CS1910.
