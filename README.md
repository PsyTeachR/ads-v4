# Applied Data Skills (v4)

<!-- badges: start -->
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.6365077.svg)](https://doi.org/10.5281/zenodo.6365077)
<!-- badges: end -->

The 2026 version of the course book for the Applied Data Skills course in the School of Psychology and Neuroscience at the University of Glasgow.

This repository contains the source files for the interactive textbook:

Nordmann, E. & DeBruine, L. (2026). Applied Data Skills. Version 4.0. Retrieved from https://psyteachr.github.io/ads-v4/. doi: [10.5281/zenodo.6365077](https://doi.org/10.5281/zenodo.6365077)

Previous versions: [v1](https://psyteachr.github.io/ads-v1/) (2022), [v2](https://psyteachr.github.io/ads-v2/) (2023), [v3](https://psyteachr.github.io/ads-v3/) (2024).


## Setup tips

If you want to render the book from the code, here are some tips for setting up quarto for this book.

* The book renders to `docs/`, which GitHub Pages serves from the `master` branch.
* `.Rprofile` sources the helper files in `R/` (psyTeachR styles, webexercises, glossary) for every chapter.
* The packages needed are listed in `DESCRIPTION`; install them with `devtools::install_deps()`. The book needs ggplot2 ≥ 4.0.
* The [fontawesome extension for quarto](https://github.com/quarto-ext/fontawesome) is already included in `_extensions/`.
* Most icons are created with [bootstrap icons](https://icons.getbootstrap.com/) (`font-family:"bootstrap-icons";`)
