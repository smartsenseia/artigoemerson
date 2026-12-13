# DCMD with dual heat recovery and recirculation: manuscript

LaTeX source of the article:

**Evaluating the efficiency and water recovery of direct contact membrane distillation (DCMD) systems with dual heat recovery and recirculation of retentate and permeate**

Corresponding author: Emerson B. dos Anjos (co-authored with Ramon de Paoli Mendes and collaborators).

## Summary

A transient model of **hollow-fiber DCMD modules** with **dual heat recovery** and **partial recirculation of the retentate** is used to evaluate a desalination plant in six operating modes: batch, semi-batch, volume control, salinity control, continuous and steady state. The study compares the energy efficiency and water recovery of each mode.

## Repository layout

| Path | Content |
|---|---|
| `main.tex`, `ref.bib` | Manuscript and references |
| `IMAGENS/` | Figures |
| `main.pdf` | Compiled manuscript |
| `artigo emerson.docx` | Word version of the text |
| `comandos.txt` | Build commands |

## Build

```bash
pdflatex main.tex && bibtex main && pdflatex main.tex && pdflatex main.tex
```
