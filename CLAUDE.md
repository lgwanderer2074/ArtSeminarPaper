# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository status

This repository is currently **empty** — no source files, no commits, and no
established build tooling. The repository name ("ArtSeminarPaper") indicates it
is intended for an academic art seminar paper.

Because no project structure exists yet, there are no build, lint, or test
commands to document. Before assuming any workflow, inspect the working tree
first (e.g. `ls`, `git status`, `git log`) to learn what has actually been
added, and update this file as the project takes shape.

## Working in this repository

- This is a writing project, not a software codebase. The primary deliverable
  is prose (the seminar paper), so prioritize the document's content,
  structure, and argument over code concerns.
- The paper's format and toolchain are not yet decided. Once the first
  document file appears, identify the format from its extension and contents
  before acting:
  - `.tex` → LaTeX. Look for `latexmk`, a `Makefile`, or `.latexmkrc`; build
    with `latexmk -pdf <main>.tex` (or `pdflatex` + `bibtex`/`biber`). Manage
    references via `.bib` files.
  - `.md` → Markdown. Check for a Pandoc invocation (e.g. in a `Makefile` or
    script) before assuming a build step; plain Markdown may need none.
  - A word-processor document → no build step; edit in place.
- Keep the bibliography/citation source (e.g. `.bib`) consistent with the
  paper's citation style; do not hand-edit generated bibliography output.

## Conventions

- Prefer real, verifiable scholarly sources. Do not fabricate citations,
  references, quotations, or page numbers in the paper.
- When the project structure or build process becomes established, replace the
  "Repository status" section above with concrete commands and an architecture
  overview so future sessions can be productive immediately.
