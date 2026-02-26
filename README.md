# ACM-Style LaTeX Template

A minimal ACM-style two-column LaTeX template based on the `acmart` class. This repository provides a simple starting point for conference papers using ACM formatting.

**Files**
- **main.tex**: [main.tex](main.tex) — the primary document; title, authors, body, and bibliography are defined here.
- **preamble.tex**: [preamble.tex](preamble.tex) — additional hyphenation and package configuration.
- **.gitignore**: [.gitignore](.gitignore) — ignores auxiliary LaTeX build files.

**Prerequisites**
- A LaTeX distribution (TeX Live, MiKTeX).
- `latexmk` (recommended) or `pdflatex`/`bibtex`/`biber` toolchain.
- The `acmart` document class (usually included in modern TeX distributions).

**Build (recommended)**
Run from the repository root:

```bash
latexmk -pdf main.tex
```

Alternative (manual) build sequence:

```bash
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

If the project uses `biber` replace `bibtex` with `biber main`.

**Clean build artifacts**

```bash
latexmk -c
```

**Customization**
- Edit the document metadata (title, authors, affiliations, and ACM metadata) in `main.tex`.
- Add packages or custom macros to `preamble.tex`.
- Bibliography is loaded from `My_Library.bib` by default — update or replace as needed.

**Notes & Recommendations**
- This repo does not include a license file; add one if you plan to publish or share the template.
- Check ACM submission guidelines for specific class options or copyright requirements before submitting.

**Contributing**
- Make edits on a feature branch and open a PR. Keep changes focused (preamble, templates, or example content).

If you want, I can also add a sample `My_Library.bib`, CI build steps, or a simple Makefile—tell me which and I will add it.