# igfbp3-inhibitor-design

Analyzing small-molecule and protein inhibitors of IGF Binding Protein 3 using modern
computational chemistry tools.

> **Scope.** This is a reproducible computational investigation, not a validated drug and
> not a new model. Model-to-model agreement is not experimental validation. No claim of
> discovery, affinity validation or novelty is made from predictions alone.

## Setup

Requires [`uv`](https://docs.astral.sh/uv/). Python 3.11 is fetched automatically.

```bash
uv venv --python 3.11
uv pip install -e ".[dev]"
```

## Layout

```
data/                  # reference structures, curated compounds.csv
src/inhibitor_design/  # structure.py, metrics.py, cli.py
scripts/               # prepare_inputs.py, remote jobs, summarize.py
tests/                 # synthetic fixtures and regression tests
results/               # metrics.csv, selected structures, figures
README.md, pyproject.toml, .gitignore
```

Downloaded structures and assay exports are **not** committed.

## Key inputs

| Input | Source |
|---|---|
| Reference complex | PDB **7WRQ** — cryo-EM human IGF-1 / IGFBP-3 / ALS |
| Target sequence | UniProt **P17936** — human IGFBP-3, mature secreted form |
| Historical activity | BindingDB / PubChem (incl. assay 93214) |
