# Phase 1: Foundations (Weeks 1–3)

Everything later in the course builds on this phase: Python, the scientific Python stack, and the mathematics behind machine learning. No prior programming experience is assumed.

## Week 1: Python Fundamentals and the Engineer's Toolkit

- **Environment and tools:** terminal basics, Git and GitHub (branches, pull requests, issues), virtual environments (`uv`/`venv`), VS Code, Jupyter, using AI coding assistants responsibly
- **Core Python:** types, variables, strings, lists, tuples, dicts, sets, comprehensions
- **Control flow and functions:** conditionals, loops, functions, `*args`/`**kwargs`, scope, lambdas
- **Modules and packages:** imports, project structure, `pip`, `pyproject.toml`
- **Lab:** set up your fork of the course repo; write a text-statistics CLI tool (word counts, n-grams). It previews tokenization ideas used later.
- **Activity:** Git workflow drill. Each student opens a pull request to the class repo.

## Week 2: Python for Scientific Computing

- **Intermediate Python:** OOP (classes, inheritance, dunder methods), iterators and generators, decorators, context managers, type hints, dataclasses
- **Quality:** error handling, logging, unit testing with `pytest`, code style (`ruff`)
- **NumPy:** arrays, vectorization, broadcasting, indexing, linear-algebra routines, random sampling
- **Pandas:** DataFrames, cleaning, grouping, joins, handling missing data
- **Visualization:** Matplotlib and Seaborn basics
- **Lab:** rewrite loop-based code in vectorized NumPy and benchmark the speedup; run exploratory data analysis on a real dataset.
- **Activity:** "Spot the bug" code review session.

## Week 3: Mathematics for AI (implemented in NumPy)

- **Linear algebra:** vectors, matrices, dot products, norms, matrix multiplication as transformation, rank, eigenvalues and eigenvectors, SVD
- **Calculus:** derivatives, partial derivatives, gradients, the chain rule, Jacobians, numerical vs. analytical gradients
- **Probability and statistics:** random variables, common distributions, expectation and variance, Bayes' rule, maximum likelihood estimation (MLE)
- **Optimization basics:** objective functions, convexity, gradient descent
- **Information theory (intro):** entropy, cross-entropy, KL divergence
- **Lab:** implement each concept in NumPy (matrix operations, numerical gradients, sampling from distributions); visualize gradient descent on 2-D functions.
- **Project milestone:** teams formed (1–3 students).
