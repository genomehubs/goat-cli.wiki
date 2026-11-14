## Introduction

`goat-cli` is a command line tool for [Genomes on a Tree (GoaT)](https://goat.genomehubs.org/), with the aim of making genome metadata across the tree of life easy to access for all. Output is tab separated by default (CSV and JSON are available too), so it is easy to view, filter and pass on to other tools.

GoaT has other interfaces too: the [website](https://goat.genomehubs.org/) and the [API](https://goat.genomehubs.org/api-docs/), which `goat-cli` uses.

## Which version this wiki describes

This wiki describes **goat-cli 0.3.0** (November 2026). [Install it](https://github.com/genomehubs/goat-cli/wiki/1.-Getting-started) from the release binaries, crates.io or bioconda, and check with `goat-cli --version`. Older versions (0.2.x) have a different command line in places.

## What's new in 0.3.0

- **Reports**: `taxon hist`, `taxon scatter`, `taxon arc` and `taxon sources`, printed as tables.
- **Records**: `taxon record` and `assembly record` show every field of a record with its value, aggregation and sources, or its names or lineage.
- **Output formats**: `-F/--format tsv|csv|json` on most commands.
- **Expressions**: `OR`, value lists, `!` negation, `null`, functions such as `max()` and `length()`, `:direct`-style subsets, and searching without a taxon. Typos get a "did you mean" suggestion. See [EXPRESSIONS.md](https://github.com/genomehubs/goat-cli/blob/main/EXPRESSIONS.md), which ends with recipes for tracking projects and samples.
- **Sorting and depth**: `--sort-by`/`--sort-order` on `search`; `--tax-depth` with `-d`.
- **Shell completions**: `goat-cli completions <shell>`.
- **Speed**: up to 8 requests at once, gzip, and a cached field list.
- **No OpenSSL needed**: the binaries run on current Linux distributions.
- Fixes throughout, e.g. exit codes, `arc -t` proportions, lineage counts, `newick -n`, and API errors that used to be printed as data.

The full list is in the [changelog](https://github.com/genomehubs/goat-cli/blob/main/CHANGELOG.md).

## Sections

- **[Getting started](https://github.com/genomehubs/goat-cli/wiki/1.-Getting-started)**: install, shell completions.
- **[Basics](https://github.com/genomehubs/goat-cli/wiki/2.-Basic)**: searching, counting, looking up and records, for the taxon and assembly indexes.
- **[Advanced](https://github.com/genomehubs/goat-cli/wiki/3.-Advanced)**: expressions, choosing variables, estimates and direct values, sorting, output formats.
- **[Tutorial](https://github.com/genomehubs/goat-cli/wiki/4.-Tutorial)**: a walk through `goat-cli` with flowering plants.
- **[Reports and trees](https://github.com/genomehubs/goat-cli/wiki/5.-Reports-and-trees)**: histograms, scatter plots, arcs, sources and newick trees.

Known problems in the GoaT API that affect `goat-cli` are listed in [ISSUES.md](https://github.com/genomehubs/goat-cli/blob/main/ISSUES.md).

## Acknowledgements

Many thanks to Richard Challis, Sujai Kumar, and Cibele Sotero-Caio, who develop and maintain the GoaT databases, website, and API.

## Citation

If you use GoaT, please cite:

Challis R, Kumar S, Sotero-Caio C, Brown M, Blaxter M. Genomes on a Tree (GoaT): A versatile, scalable search engine for genomic and sequencing project metadata across the eukaryotic tree of life. *Wellcome Open Research* 2023, 8:24. [doi:10.12688/wellcomeopenres.18658.1](https://doi.org/10.12688/wellcomeopenres.18658.1)
