# nullhypothesislab-signal.github.io

Static Jekyll source for the [NullHypothesisLab-Signal](https://nullhypothesislab-signal.github.io) quantitative research archive.

The site is a dated public log of research notes, empirical studies, validation tools, and a paper-trading risk specification. Nothing here is investment advice.

## Live sections

- [Research Notes](https://nullhypothesislab-signal.github.io/notes/) — 15 notes
- [Empirical Studies](https://nullhypothesislab-signal.github.io/studies/) — 4 studies
- [Open-Source Tools](https://nullhypothesislab-signal.github.io/tools/)
- [Paper Trading](https://nullhypothesislab-signal.github.io/paper-trading/)
- [About](https://nullhypothesislab-signal.github.io/about/)

## Local preview

GitHub Pages builds this repository with Jekyll. To preview locally:

```bash
jekyll serve
```

Then open [http://127.0.0.1:4000](http://127.0.0.1:4000).

If you use Bundler:

```bash
bundle exec jekyll serve
```

## Companion repositories

- [`purged-wf`](https://github.com/nullhypothesislab-signal/purged-wf) — walk-forward splits, purged K-fold, combinatorial purged cross-validation, and performance analytics
- [`empirical-studies`](https://github.com/nullhypothesislab-signal/empirical-studies) — Python scripts for the four empirical studies

## Layout

```
_config.yml
_layouts/default.html
assets/css/style.css
index.md
about.md
notes/
studies/
tools/
paper-trading/
```
