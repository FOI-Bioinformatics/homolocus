# Changelog

All notable changes to homolocus are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.1.0] - 2026-11-20

The first release. Thresholds and score weights are unvalidated starting values; see section 18 of the specification.

### Added

- **Inputs:**
  - reference regions from GenBank, as a whole genome with a contig and 1-based coordinates, or as a region-only file;
  - target assemblies from GenBank or FASTA, with the format detected from content and each genome named after its file;
  - reference and target files may be gzip-compressed (`.fna.gz`, `.gbff.gz`), detected from the content; genome names drop the `.gz` (`strain.fna.gz` is `strain`);
  - Pyrodigal gene prediction for FASTA and for GenBank without CDS (`auto` or `pyrodigal` annotation);
  - CDS translation rules, with skipped pseudogenes, internal stops and compound CDS recorded in the run metadata;
  - clear input errors: a damaged gzip file, a GenBank file saved without its sequence (naming the file and record), duplicate gene IDs (listed), and duplicate genome names (explained as coming from the file names).
- **Search:**
  - DIAMOND protein search (2.2.9 or later) that keeps every hit and HSP, aggregated per gene pair with union-based coverage;
  - DIAMOND's masking of repeats and low-complexity regions is off by default (`--masking`, `DiamondSearch.masking`; `tantan` turns it on), so an identical repeat-rich protein aligns over its whole length;
  - each DIAMOND command is stopped after `--timeout` seconds (`DiamondSearch.timeout`, default 3600), and the run fails with an error naming the command instead of waiting forever on a stalled search;
  - paralogous reference genes grouped into families from a DIAMOND self-search.
- **Family names:** families are named from the reference annotation, using their genes' `/gene` qualifiers, else informative `/product` values. Products such as "hypothetical protein" don't name a family. The name is in `GeneFamily.name`, `FamilyEvidence.family_name`, the candidate TSVs' `family_name` column and `analysis.json` `families`.
- **Detection:**
  - candidate regions found per contig from chains and windows of matching events, tolerant of missing and inserted genes, duplicated homologues, rearranged order and reversed regions;
  - a weighted score of content, similarity, order, orientation and spacing, with every component exposed;
  - flags for split proteins, fused proteins, partial genes and candidates at a contig edge;
  - each candidate called `forward` or `reversed` relative to the reference (gene order, then strand), in `Cluster.reversed`;
  - settings that no candidate could meet fail before any genome is searched: `min_matches` above the number of reference families, and a reference region without searchable protein-coding genes.
- **Several target genomes:**
  - `--genome` takes one or more files, and `RegionFinder.find_all()` returns `GenomeSetResults`;
  - families and the self-search are computed once, and each genome's results equal a run on it alone;
  - `--names FILE` (file name, tab, presentation name) sets the genomes' shown names and order, also available as `Genome.display_name` and `Genome.label`;
  - `GenomeSetResults[key]` looks up genome names before display names, so a display name cannot hide another genome.
- **Results:** `RegionResults` with ranked candidates, `to_dataframe()` and `genes_dataframe()`. Printing a genome, contig, reference or results shows a one-line summary without sequences or raw DIAMOND output.
- **Output:**
  - a deterministic output directory with `summary.tsv`, per-candidate TSVs, raw DIAMOND tables, `analysis.json` and PNG plots;
  - `summary.tsv` includes `direction` and `missing_families`;
  - `analysis.json` `warnings` include the GenBank parse warnings of the reference and the target (prefixed `reference: ` and `target: `), kept in the API as `Genome.parse_warnings` and `ReferenceRegion.parse_warnings`;
  - several genomes get a folder each (named after the file), a combined `summary.tsv` with a `genome` column, and a combined overview plot.
- **Plots:**
  - an overview, a per-candidate plot and a combined multi-genome overview;
  - the overview draws the best three candidates per genome (`--plot-candidates`, 0 for all) and notes how many more are in `summary.tsv`; overviews longer than 30 lines (`--plot-lines-per-page`) continue in `regions_002.png`, …; `--no-plots` skips plotting. In the API, `PlotOptions`, `write(output_dir, plots=...)` and `plot_pages()`; `analysis.json` records the plot options;
  - every candidate is drawn in the reference direction, and a reversed one sits on a descending axis marked `reversed`;
  - family colours are shared across plots, gene arrows are labelled by `/gene` name (else family ID) on two alternating rows, and the legend wraps to fit;
  - matched genes fade with the identity of their match (full at 100 %, half at `--min-identity`), with an identity key.
- **Command line:**
  - `homolocus find`, with every setting as a flag, exit codes 0, 1 and 2, and a stdout summary;
  - progress messages on stderr (the reference and its families, each genome read and searched with its candidate count, where results are written); `-q/--quiet` hides them and `-v/--verbose` adds each DIAMOND command. In Python they go to the `homolocus` logger, which prints nothing unless logging is configured;
  - `homolocus --version` prints the homolocus and DIAMOND versions;
  - an interrupted run (Ctrl-C) prints `homolocus: interrupted` and exits with 130.
- **Documentation:** README sections "Reading the results" and "Troubleshooting", and DIAMOND installation through conda.
- **Requirements:** Python 3.13 or newer, tested on 3.13 and 3.14. Tested minimum versions are Biopython 1.85, pandas 2.2.3, Matplotlib 3.9.2 and Pyrodigal 3.6.2, and DIAMOND 2.2.9.

[Unreleased]: https://github.com/FOI-Bioinformatics/homolocus/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/FOI-Bioinformatics/homolocus/releases/tag/v0.1.0