# Bibliometrics

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/JPArangoRenteria/Bibliometrics/blob/main/trigeminal_neuralgia_gnn_v4.ipynb)

**A reproducible research tool for exploring trigeminal neuralgia literature with PubMed, bibliometric analysis, and graph neural networks.**

> The analyses in this repository are exploratory and should not be used for clinical decision-making.

## Overview

This project retrieves publication metadata from PubMed and uses it to:

- summarize publication, author, journal, and MeSH-term trends;
- construct a paper-level co-authorship network;
- calculate node features and graph statistics;
- learn paper embeddings with a small Graph Convolutional Network (GCN); and
- compare unsupervised cluster assignments.

The main workflow is in [`trigeminal_neuralgia_gnn_v4.ipynb`](trigeminal_neuralgia_gnn_v4.ipynb).

## Quick start

### Google Colab

1. Open the notebook with the **Open in Colab** badge.
2. Set `ENTREZ_EMAIL` in the configuration cell or Colab secrets.
3. Optionally set `ENTREZ_API_KEY` for a higher NCBI request rate.
4. Run the notebook from top to bottom.

### Local environment

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
jupyter lab
```

On Windows:

```powershell
.venv\Scripts\Activate.ps1
```

Then open `trigeminal_neuralgia_gnn_v4.ipynb` and choose the `.venv` kernel.

## Configuration

| Setting | Environment variable | Default |
|---|---|---|
| NCBI identity | `ENTREZ_EMAIL` | No default — required |
| NCBI API key | `ENTREZ_API_KEY` | Optional |
| PubMed query | `SEARCH_QUERY` | Trigeminal-neuralgia literature query |
| Maximum records | `MAX_PAPERS` | `500` |
| Random seed | `RANDOM_SEED` | `42` |

Example:

```bash
export ENTREZ_EMAIL="you@example.org"
export MAX_PAPERS="500"
```

Never commit personal API keys or private contact information.

## Project structure

```text
.
├── trigeminal_neuralgia_gnn_v4.ipynb  # Main analysis notebook
├── requirements.txt                   # Python dependencies
├── README.md                          # Project documentation
├── CONTRIBUTING.md                    # Development guidelines
├── CITATION.cff                       # Citation metadata
├── LICENSE                            # MIT license
└── .gitignore                         # Generated and private files
```

## Generated outputs

The notebook exports reusable results to `data/` and `outputs/`:

- `pubmed_metadata.csv` — retrieved publication metadata;
- `coauthorship_graph.graphml` — NetworkX co-authorship graph;
- `paper_embeddings.csv` — GCN embeddings and cluster assignments;
- `bibliometric_overview.png` — publication summary figures;
- `paper_embedding_clusters.png` — embedding visualization; and
- `run_summary.json` / `run_summary.csv` — run settings and evaluation metrics.

## Reproducibility and limitations

- PubMed data may change as records are added or corrected.
- Results depend on the query, date range, retrieval date, and NCBI availability.
- Author matching uses PubMed author strings and may merge or separate names imperfectly.
- Fixed seeds improve repeatability but do not guarantee identical hardware-dependent floating-point results.
- The clustering workflow is descriptive, not a validated clinical or scientific finding.
- Missing or inconsistent abstracts, journal names, and MeSH terms affect derived features.

## Privacy and responsible use

Do not upload clinical records or personally identifiable information. Publication metadata is public, but user-specific NCBI configuration and API keys must remain private.

## Contributing

Contributions are welcome. Please read [`CONTRIBUTING.md`](CONTRIBUTING.md), keep examples free of secrets, and document research assumptions in pull requests.

## Citation

If you use this repository in research, please cite it using [`CITATION.cff`](CITATION.cff). Record the PubMed search query and retrieval date alongside reported results.

## License

Released under the [MIT License](LICENSE).
