# Building *Area Before Radius*

Extract the ZIP before opening the project. From the folder containing `_quarto.yml`, run the command for the edition you want.

| Edition | Command | Output |
| --- | --- | --- |
| Web book | `quarto render --to html` | `_book/index.html` and the accompanying chapter pages |
| PDF | `quarto render --to pdf` | A single PDF in `_book/` |
| Live HTML preview | `quarto preview --to html` | A local preview that updates as you edit |

Install [Quarto](https://quarto.org/docs/get-started/) if needed. For PDF, use a TeX installation with XeLaTeX and KOMA-Script. Quarto can install TinyTeX with `quarto install tinytex`.

## Editing the book

The opening page is `index.qmd`. The foreword, author's note, prologue, and 27 numbered essays are Markdown files. Their reading order and the two part titles are in `_quarto.yml`. Figure links use filenames relative to the chapter files. Keep figures alongside the chapters or update the links when moving them.

## Adding references

Chapter 1 keeps Aristotle’s *Metaphysics* and Ehrenfels’s melody example in the prose. Four superscript links lead to explanatory notes in `notes-and-references.qmd`. Each note ends with a citation that links to the full entry in the bibliography. The two works discussed directly in the essay are also listed through the `nocite` entries in `_quarto.yml`.

To add a note to another chapter, add its source to `references.bib` and create a section for the chapter in `notes-and-references.qmd`. Give the note a unique anchor such as `abr2-example`. In the essay, use `^[5](notes-and-references.qmd#abr2-example)^` for a superscript link. Label the note **5.** and cite the BibTeX key with `[@source-key]`. Superscript links in the essays are numbered by hand. The bibliography numbers citations automatically in their order of first citation. When reusing sources or changing note order, label the notes independently of their bibliography numbers.

The citation style is stored locally in `numbered-notes.csl`.
