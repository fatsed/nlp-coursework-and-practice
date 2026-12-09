# Notebook reproducibility guide

These are coursework notebooks rather than a single packaged application. Dependencies and datasets may differ between notebooks.

- Open the notebook in Jupyter or Google Colab and read the setup cells first.
- Use a fresh Python environment when running locally; install only the packages needed by that notebook.
- For reproducible results, record the Python and library versions and the dataset source. Set random seeds where the exercise uses random sampling or model training.
- Run all cells from a fresh kernel in order to check that results do not depend on hidden notebook state.
- Keep downloaded datasets, API credentials and generated local files out of version control unless they are intended for redistribution.

For Persian text, preserve UTF-8 encoding and check how the notebook handles normalization before comparing results.

See the [repository README](README.md) for the directory overview.
