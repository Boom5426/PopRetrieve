# Manuscript source — Briefings in Bioinformatics version

LaTeX source and built PDFs for **PopRetrieve: benchmarking population-level retrieval of
single-cell drug responses**, formatted for *Briefings in Bioinformatics* (Oxford University Press).

## Build

```
make        # manuscript -> PopRetrieve_manuscript.pdf
make si     # supplementary data -> PopRetrieve_SI.pdf
```

Each target runs `pdflatex`, `bibtex`, `pdflatex`, `pdflatex`. Build intermediates (`.aux`,
`.bbl`, `.log`, …) are not tracked; `make` regenerates them.

## Files

| File | What it is |
| --- | --- |
| `PopRetrieve_manuscript.tex` | Main text, single column, double spaced, line numbered |
| `PopRetrieve_SI.tex` | Supplementary data: Supplementary Methods, Notes S1–S7, Tables S1–S8 |
| `references.bib` | Shared bibliography |
| `bib-pubmed.bst` | PubMed-consistent numbered style, as the journal asks for |
| `figures/fig1–6.pdf` | The six main figures, also the files supplied separately at submission |
| `tables/supp_table7–8.tex` | Long supplementary tables included by the SI |
| `PopRetrieve_manuscript.pdf`, `PopRetrieve_SI.pdf` | Built PDFs (25 and 26 pages) |

## What differs from the earlier Wiley-formatted version

| Area | Before (Small) | Now (Briefings in Bioinformatics) |
| --- | --- | --- |
| Layout | Two column, 10 pt, A4 | Single column, 11 pt, double spaced |
| Citations | Superscript brackets after punctuation | Inline brackets before punctuation, `[1, 3–5]` |
| Methods | `Experimental Section`, placed last | `Materials and methods`, placed after the Introduction |
| Headings | Numbered, title case | Unnumbered, sentence case |
| End matter | Acknowledgements carried the funding text; `Conflict of Interest` | Separate `Funding`; `Competing interests`; `Data availability` |
| New sections | — | `Key Points`, `Author biographies` |
| Supplementary | `Supporting Information` / `Note S1` | `Supplementary data` / `Supplementary Note S1`, plus Note S7 recording generative AI use |
| Title | `When Does Single-Cell Resolution Improve Drug Retrieval?` | `benchmarking population-level retrieval of single-cell drug responses` |
| Abstract | Opened on the gap; closed on what the findings connect | Opens on the task, names the benchmark and its scale, closes on the guidance and the released software |
| Guidance | — | `Table 1`: which rung of the ladder each retrieval setting supports, with the evidence for each row |

## Still to fill in before submission

Marked in red in the built PDF:

- Corresponding author telephone number (title page).
- Model versions and dates of generative AI use (Supplementary Note S7).
- Zenodo DOIs for the processed data and for the code release — the journal requires a
  repository that issues DOIs, which the current Hugging Face and GitHub links do not.
- Author biographies: positions and degrees need confirming by each author.
