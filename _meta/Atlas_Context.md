# Atlas_Context.md

# AI Atlas - Project Constitution

## Purpose
The Atlas is a modular, cross-linked engineering reference, not a linear textbook.
It explains AI from mathematics through software and hardware by following the
transformation of information.

## Repository philosophy
- Every topic is a node in a dependency graph.
- The repository is the source; the book is built from it.
- Chapters are modular and may be expanded independently.
- Reading paths are investigation stories assembled from existing chapters.

## Repository layout

_meta/
    Atlas_Context.md        (this file)
    Atlas_Outline.md
    Atlas_Status.md
    Atlas_Glossary.md
    Atlas_Terminology.md
    Atlas_Reading_Paths.md

01_...
02_...
...

## Chapter structure

Hidden YAML metadata:
- id
- title
- status
- requires
- enables
- tags

Visible chapter sections:

1. Why this exists
2. Historical motivation
3. Intuition
4. Human analogy
5. Information-flow view
6. Mathematics
7. Tiny worked numerical example
8. Practical walkthrough
9. Software implementation
10. Hardware implementation
11. Complexity
12. Advantages
13. Limitations
14. Related topics
15. Summary

## Writing rules

- Build intuition before mathematics.
- Every mathematical topic gets a tiny numerical example.
- Every chapter should contain at least one human analogy.
- If a prerequisite has not yet been written, introduce it briefly and create/keep
  a TODO placeholder for its chapter.
- Maintain cross-references using Requires / Enables.
- Preserve the canonical folder structure.
- Whenever Atlas content is generated, update Atlas_Status.md.
- Return the updated repository as a ZIP archive.

## Reading paths

Reading paths are authored after the underlying concepts exist.
Eventually they will be interleaved into the book as guided investigations.

