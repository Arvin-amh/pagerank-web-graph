# PageRank for a Small Web Graph

An HTML link-analysis notebook that turns a small set of pages into a graph, computes page rankings, and uses those ranks to order search results.

## What it does

- Parses local HTML fixtures to find outgoing links and builds the corresponding link matrix.
- Supports both ordinary links and the weighted-link examples included in the repository.
- Computes ranks with a direct eigenvector calculation and an iterative power method.
- Uses the ranks to order local search results and plots the resulting graph or rankings.

## Repository contents

- `project.ipynb` — Parsing and transition-matrix construction, direct eigenvector and power-iteration methods, ranking output, and graph visualization.
- `Pages/` — Unweighted example pages.
- `WeightedPages/` — Example pages with weighted links.
- `parser.sh` — Command-line helper supplied with the project.
- `requirements.txt` — Python dependencies.

## Run or reproduce

From the repository root, create a Python environment, install `python -m pip install -r requirements.txt jupyterlab`, and run `jupyter lab`. Open the notebook from that working directory so the sample HTML folders resolve.

## Notes

Compare the direct eigensolver and power-iteration results on the same input directory. The supplied HTML fixtures make it possible to run offline.
