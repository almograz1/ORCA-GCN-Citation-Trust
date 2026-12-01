# ORCA-GCN CAIF

`ORCA_GCN_CAIF.ipynb` scores one journal's citations and says whether they show
signs of manipulation. It downloads the data from OpenAlex, gives every citation
a trust weight between 0 and 1, and compares the journal with peer journals in
its field.

## What it reports

| <div align="center">Value</div> | <div align="center">Meaning</div> |
|:---|:---|
| CAIF | summed trust weight of the citations received, per paper |
| NCAIF | CAIF divided by the mean CAIF of the field peers |
| `verdict` | the manipulation answer, based on the two flags below |
| `decision` | Z gate: `PUBLISH` if Z >= 1.96 against shuffled citation graphs, else `FLAGGED` |

| <div align="center">`verdict`</div> | <div align="center">When</div> |
|:---|:---|
| `MANIPULATION SUSPECTED` | the self-citation flag or the single-donor flag is on |
| `NO FIELD BASELINE` | no flag, and fewer than 2 field peers |
| `NO MANIPULATION SIGNAL` | no flag |

- **Self-citation flag:** the 95% lower bound (Wilson) of the self-citation share
  is at least 30%, with at least 20 citations in the window.
- **Single-donor flag:** one other journal gives at least 25% of the citations,
  with at least 50 citations in the window.

The Z gate is reported beside the verdict and does not change it. Self-citations
get weight 0 in CAIF.

## Pipeline

| <div align="center">Notebook cells</div> | <div align="center">Step</div> |
|:---|:---|
| 0-2 | setup, settings, utilities |
| 3-5 | download from OpenAlex, build the graph and the input streams |
| 6-10 | curvature, text embeddings, time score, GCN, fusion |
| 11 | trust head trained on weak labels |
| 12 | CAIF, NCAIF, null model, flags, verdict |
| 13 | 18 tests |
| 14 | calibration sweep (report only; `RUN_SWEEP=False` skips it) |

By default it samples 400 random papers published in 2022-2023, counts the
citations they received in 2024 (downloading at most 150 per paper), and samples
12 peer journals with 100 papers each.

## Run locally

Tested on Linux with Python 3.13 and an NVIDIA RTX 5080. From the repository
root:

```bash
python3.13 -m venv .venv
.venv/bin/pip install -r src/requirements.txt
.venv/bin/pip install --no-deps GraphRicciCurvature==0.6.1
.venv/bin/python -m ipykernel install --user --name orca-gcn \
    --display-name "orca-gcn (.venv)" --env PATH "$PWD/.venv/bin:$PATH"
```

Then open `src/ORCA_GCN_CAIF.ipynb`, choose the `orca-gcn (.venv)` kernel and run
all cells. Cell 0 calls `pip`, so the kernel's `PATH` must start with the venv.

From the command line:

```bash
cd src
../.venv/bin/jupyter execute ORCA_GCN_CAIF.ipynb --kernel_name=orca-gcn \
    --output=/tmp/orca_run.ipynb
```

Clear the notebook outputs before committing it.

## OpenAlex API key

Get a free key at https://openalex.org/settings/api and put it in the
`OPENALEX_API_KEY` environment variable (on Colab: a secret with that name, with
notebook access on). Never write it into a cell or commit it.

A key is not needed when all the saved steps are already in the results folder.
In every other case set one: without it a new run stops in Cell 1, and a run
that has `raw_works.pkl` but no `peers.pkl` saves an empty peer list.

A run with nothing saved took about 16 minutes and 2,600 requests in testing,
which is most of the free daily budget.

## Settings

All settings are in the `Config` class in Cell 1.

| <div align="center">Setting</div> | <div align="center">Default</div> | <div align="center">Meaning</div> |
|:---|:---|:---|
| `JOURNAL_IDS` | `("S137773608",)` (Nature) | OpenAlex source ID |
| `JOURNAL_NAME` | `None` | if set, looked up and used instead of the ID |
| `FIELD_ID` | `27` (Medicine) | field of the peers; `None` takes the papers' majority field |
| `YEAR_START`, `YEAR_END` | 2022, 2023 | publication window; citations are from the following year |
| `TARGET_SAMPLE_PAPERS` | 400 | papers sampled from the journal |
| `CITERS_PER_PAPER` | 150 | citing works downloaded per paper, at most |
| `FIELD_PEER_K`, `PEER_MAX_PAPERS` | 12, 100 | number of peers, papers per peer |
| `SAMPLE_SEED` | 1 | seed of the random samples |

When you change the journal, change `FIELD_ID` too.

## Saved results

On Colab, results go to `MyDrive/ORCA-GCN/caches/orca_gcn_caif`. A local run
picks its folder in Cell 0:

| <div align="center">Order</div> | <div align="center">Folder</div> | <div align="center">Used when</div> |
|:---|:---|:---|
| 1 | `$ORCA_DRIVE_CACHE` | it is set and holds saved steps (`raw_works.pkl`) |
| 2 | `$ORCA_LOCAL_CACHE`, default `orca_gcn_caif` next to the notebook | otherwise |

If the chosen folder has no saved steps, the run downloads the data and saves it
there. Reports are written to the chosen folder. A folder that holds saved steps
made with other settings stops the run; the next folder is not tried.

To set the variables for the kernel, add them to the `env` block of its
`kernel.json` (find it with `jupyter kernelspec list`).

| <div align="center">File</div> | <div align="center">Content</div> |
|:---|:---|
| `caif_report.json` | the result |
| `test_report.json` | the 18 tests |
| `edge_audit.parquet` | signals and trust weight of every citation |
| `sweep.csv`, `sweep_summary.json` | calibration sweep |
| `cfg_<hash>.json` | the settings of a run, without the key |
| `cache_settings.json` | the settings the saved steps were made with |
| `peer_sizes.log` | size of each downloaded peer |
| `*.pkl` | saved steps |

**One folder holds the results of one set of settings.** The settings behind the
saved steps are recorded in `cache_settings.json`. If you change the journal,
field, years, sampling or model settings, Cell 1 stops and names what differs;
point `CACHE_ROOT` in Cell 0 at a new folder. Settings that only affect the final
report (flag thresholds, Z threshold, null model) and how the work runs (device,
timeouts, workers, API cache, sweep) can change without a new folder.

The `.pkl` files can run code when loaded, so only load folders you created. A
folder made on a GPU needs a GPU to load.

OpenAlex answers are cached separately, in `$OPENALEX_CACHE` (default
`openalex_cache` next to the notebook) or `MyDrive/ORCA-GCN/caches/openalex_cache`
on Colab, and are reused for 30 days.

## Colab

Open the notebook, add the key as a secret and run all cells; Cell 0 installs the
packages and connects Drive. This version has not been tested on Colab yet.

## Notes on the code

Each code cell is described in the text cell above it. `[BOOK ...]` tags refer to
`ORCA-GCN-project-book.docx` in the repository root.

## Changes beyond the original design

Added during evaluation:

| <div align="center">Area</div> | <div align="center">Change</div> |
|:---|:---|
| Download | shared cache of OpenAlex answers; optional citation budget |
| Sampling | random papers and citers, scaled by exact totals; exact journal paper count |
| Training | deterministic kernels and fixed start weights; optional weak-label rules |
| Metric | self-citations get weight 0; thin and capped peers left out of the field mean |
| Verdict | self-citation (Wilson bound) and single-donor flags; verdict separate from the Z gate |
| Run | parallel null model, device setting, provenance and extra fields in the report |
