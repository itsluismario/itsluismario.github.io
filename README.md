# Luis Mario's personal website

A personal website built with Quarto, featuring posts about my Master
of Data Science experience and computational analyses in Python and R.

Live website: https://itsluismario.github.io

## Prerequisites

The site was built using:

- Quarto 1.10.18
- uv 0.12.7
- R 4.6.1
- Git

Python is pinned in `.python-version`. Python dependencies are recorded
in `uv.lock`, and R dependencies are recorded in `renv.lock`.

## Build from a fresh clone

Run these commands in a terminal:

```bash
git clone https://github.com/itsluismario/itsluismario.github.io.git
cd itsluismario.github.io

uv sync --locked
Rscript -e 'renv::restore(prompt = FALSE)'
uv run quarto render
```

Run all build commands from the repository root, where `_quarto.yml`
and `.Rprofile` are located. The R project automatically activates
renv and bootstraps it when necessary.

The rendered website is written to `docs/`.

To preview the website locally:

```bash
uv run quarto preview
```

Open the local URL printed in the terminal. Press Ctrl+C to stop
the preview.

## Data

Both computational posts use
[Palmer Penguins](https://allisonhorst.github.io/palmerpenguins/),
collected by Dr. Kristen Gorman and the Palmer Station Antarctica
LTER program and released under CC0.

The data are included in the Python and R `palmerpenguins` packages.
Internet access is required to install tools and restore dependencies.
The analyses do not download data during rendering.

## Posts

- First Weeks as a Data Scientist: a personal introduction.
- How does penguin body mass vary by species?: a Python analysis.
- Do heavier penguins have longer flippers?: an R analysis.

## Publishing

GitHub Pages serves the rendered files from `docs/` on the `main`
branch. After changing the source files, render the site and commit
the updated source and rendered output.

## R and Python in one post

The post "How do monthly contributions affect long-term savings?"
uses Python to simulate savings and R to summarize and visualize
the results. Objects are transferred from Python to R through
`reticulate`.

The data are synthetic and generated with a fixed random seed.
No external data download is required.

Render from the repository root using `uv run quarto render`.
This lets reticulate use the project's Python environment.