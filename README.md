# Study of Residue Integrals

[Read the full paper (PDF)](Chenxi-Study%20of%20Residue%20Integrals.pdf)

This project contains the reconstructed LaTeX source for Chenxi Yao's paper
*Dive into the Application of AI in Mathematics Learning* (December 2024).
The source was restored from the supplied PDF while preserving the original
wording, mathematical development, page order, and blue AI-response passages.

## Files

- `main.tex` -- editable LaTeX source.
- `Chenxi-Study of Residue Integrals.pdf` -- PDF rebuilt from `main.tex`.

## Build

With Tectonic:

```text
tectonic main.tex
```

Alternatively, the document can be built with a standard LaTeX installation:

```text
pdflatex main.tex
pdflatex main.tex
```

The document uses only the standard `article` class together with `amsmath`,
`amssymb`, and `xcolor`.
