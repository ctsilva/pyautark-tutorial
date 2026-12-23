# Urban data analytics with pyautark

Explore Manhattan neighborhoods, streets and buildings in six Jupyter notebooks.
The lessons follow the [Autark tutorial](https://github.com/ctsilva/autark-tutorial)
for SIBGRAPI 2026. You describe an analysis in Python, then the widget runs it in
the browser using DuckDB and WebGPU.

**Alpha edition.** This checkout uses pyautark 0.3.0a1, from [pyautark PR #11](https://github.com/urban-toolkit/pyautark/pull/11)
at [afe202d](https://github.com/urban-toolkit/pyautark/commit/afe202d70bb864e26882a57ff4d35102cd630266).
Its widget is built on Autark 5.0.0 and autk-grammar 5.7.5. Names may still change before pyautark 0.3.0.
The PyPI 0.2.0 wheel lacks several APIs used here. For the earlier course that uses the
released wheel, see the [0.2.0 edition](https://github.com/ctsilva/pyautark-tutorial/tree/cc7f472b314a6c8d06e8777ea1181547f642b6fe).

## Running it

Use [uv](https://docs.astral.sh/uv/), Git and a WebGPU-enabled browser such as Chrome or Edge.
From the tutorial folder, run

```sh
uv sync --locked
uv run --locked jupyter lab
```

The first sync fetches the pinned Python package from GitHub. Its widget is already built.
Start Jupyter here so that URLs under `/files/data/` resolve to the bundled samples.
Use the project kernel and run each notebook from the top. You can start a fresh kernel for each part.
The basemap in part 04 fetches tiles from its provider. Skip that cell when offline.
DuckDB may also need to download runtime assets and extensions on first use.

If you previously used the PyPI edition, stop the old Jupyter server, run the commands above,
restart the kernel and reload the notebook tab. The first notebook prints the pyautark version,
which should be 0.3.0a1, and checks for the APIs this edition needs.

## Lessons

| Notebook | Question | Techniques |
| --- | --- | --- |
| [01 Overview](01-overview.ipynb) | How does a Python spec become an interactive map? | Fit a layer, inspect UrbanSpec and export inline data. |
| [02 Formats](02-formats.ipynb) | What can you find in a local OpenStreetMap extract? | Read mixed WKT rows, inspect GeoTIFF metadata, filter PBF tags and map a pandas table. |
| [03 Data](03-data.ipynb) | Which neighborhoods are largest and where do complaints cluster? | Set workspace units, query a region with SQL, filter in pandas, join spatially and smooth a heatmap. |
| [04 Maps](04-maps.ipynb) | How does a map change as you adjust its layers? | Set web map zoom, try live opacity and border controls, pick and hide features, and edit a named region. |
| [05 Plots](05-plots.ipynb) | How do neighborhood sizes vary across districts? | Link plots and maps, filter a table, compare box plots, annotate groups and follow selections across series. |
| [06 Compute](06-compute.ipynb) | Which buildings have the most floor space and which streets see the sky? | Query GPU results with SQL, measure multipart roads and rank streets by sky exposure. |

## Comparison with the JavaScript lessons

The six notebooks include 39 widgets. See the [chapter comparison](https://github.com/urban-toolkit/pyautark/blob/afe202d70bb864e26882a57ff4d35102cd630266/tests/parity/phase11.md)
for differences in data and interactions. In particular, the SQL exercise in part 03 uses
a fixed polygon. Editing the region in part 04 leaves the earlier query unchanged.

## Working with a local pyautark checkout

To try an unpublished change without editing the tutorial lockfile, use the existing
environment and replace the Git package temporarily. The example assumes a sibling checkout
named `pyautark-pr` with a compatible widget and schema.

```sh
uv pip install --no-deps --editable ../pyautark-pr/python
uv run --no-sync jupyter lab
```

Restart the kernel and reload the page after changing the widget. To return to the pinned
source, run `uv sync --locked --reinstall-package pyautark`.

## Repository layout

- `tutorial.py` resolves sample URLs for Jupyter and reads JSON in Python.
- `data/` holds the examples, including a Lower Manhattan extract © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).
- `scripts/check.py` executes notebooks and checks rendering in Chrome. To check a single
  lesson, use `uv run --locked python scripts/check.py 05`.
