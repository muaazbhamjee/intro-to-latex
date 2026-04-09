# Introduction to LaTeX, Overleaf & Git

> **A hands-on lecture for researchers, postgraduates, and academics.**

This repository accompanies a lecture that introduces three essential tools for modern academic writing and collaboration:

| Tool | What it does |
|------|-------------|
| **LaTeX** | Professional typesetting — equations, figures, cross-references, bibliographies |
| **Overleaf** | Browser-based LaTeX editor with real-time collaboration |
| **Git / GitHub** | Version control for tracking changes and collaborating on documents |

## Repository contents

```
intro-to-latex/
├── slides/              # Beamer lecture slides (.tex)
├── exercises/           # Hands-on exercises (progressive difficulty)
│   ├── 01-hello-world/
│   ├── 02-document-structure/
│   ├── 03-math/
│   ├── 04-figures-tables/
│   └── 05-bibliography/
├── cheatsheet/          # One-page LaTeX quick-reference (.tex)
├── sample-paper/        # Full journal-style article template
└── .gitignore           # Ignores LaTeX build artefacts
```

## Getting started

### Option A — Use Overleaf (no installation needed)

1. Go to [overleaf.com](https://www.overleaf.com) and create a free account.
2. Click **New Project → Upload Project** and upload this repo as a `.zip`.
3. Open any `.tex` file and hit **Recompile**.

### Option B — Local LaTeX installation

Install a TeX distribution for your operating system:

- **Windows:** [MiKTeX](https://miktex.org/) or [TeX Live](https://tug.org/texlive/)
- **macOS:** [MacTeX](https://tug.org/mactex/)
- **Linux:** `sudo apt install texlive-full` (Debian/Ubuntu)

Then compile any `.tex` file:

```bash
pdflatex filename.tex
bibtex filename        # if using bibliography
pdflatex filename.tex  # run twice to resolve references
pdflatex filename.tex
```

### Option C — Overleaf + GitHub sync

1. Create a GitHub repository (or fork this one).
2. In Overleaf, click **New Project → Import from GitHub**.
3. Select your repo — Overleaf will pull all files.
4. Edit in Overleaf, then push/pull via **Menu → GitHub**.

> **Note:** The lecture mentions GitLab as another popular Git hosting platform.
> The workflow is very similar — Overleaf supports both GitHub and GitLab sync.

## Exercises

Work through these in order during or after the lecture:

| # | Exercise | You will learn |
|---|----------|---------------|
| 1 | Hello World | Compiling your first document |
| 2 | Document Structure | Sections, lists, packages |
| 3 | Mathematics | Equations, symbols, alignment |
| 4 | Figures & Tables | Floats, captions, cross-references |
| 5 | Bibliography | BibTeX references and citation styles |

Each folder contains a `.tex` file with `% TODO` comments marking where you should add your own content.

## Citation

If you use or adapt this material, please cite it as:

```bibtex
@misc{bhamjee2026latex,
  author       = {Bhamjee, Muaaz},
  title        = {Introduction to {LaTeX}, {Overleaf} \& {Git}},
  year         = {2026},
  howpublished = {\url{https://github.com/muaazbhamjee/intro-to-latex}},
  note         = {Lecture material, University of Pretoria},
}
```

## Licence

Released under the [GNU General Public Licence v3.0](LICENSE) — you are free to use, modify, and redistribute it under the same licence terms.

---

*Prepared for the Department of Mechanical and Aeronautical Engineering, University of Pretoria.*
