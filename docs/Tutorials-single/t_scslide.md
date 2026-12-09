# Sample-level cell-state distributions with scSLIDE

scSLIDE represents each **sample** through its distribution of cells near
landmarks in a cell-state/phenotype-aware representation. It is not RNA velocity,
and its sample embedding is not a replacement for a cell-level AnnData embedding.
This adapter calls the separately maintained native-Python backend, rather than
copying or changing its numerical algorithms.

## Installation and availability

This tutorial requires an OmicVerse release that provides `ov.single.scslide`
and the optional Scanpy dependency for the example preprocessing. OmicVerse
2.5.0 does not provide this API. The minimum supported OmicVerse version must be
specified when a compatible release becomes available.

Use a fresh Python 3.11 environment with a compatible OmicVerse installation
(including its `[scanpy]` extra). Install the independent
[scSLIDE-py backend](https://github.com/LCGaoZzz/scSLIDE-py) from its versioned
wheel with the `[anndata]` extra and pinned constraints:

```bash
python -m pip install --constraint "https://raw.githubusercontent.com/LCGaoZzz/scSLIDE-py/57605d55054a3c26b0d30721f696ef67eab1809d/constraints/verified-primary-py311.txt" \
  "scslide-py[anndata] @ https://raw.githubusercontent.com/LCGaoZzz/scSLIDE-py/57605d55054a3c26b0d30721f696ef67eab1809d/artifacts/scslide_py-0.3.3-py3-none-any.whl#sha256=02043e3c1215320beca93c9ce58645f4fdebf29796dbbdc30d7ce00a580aacbd"
```

The command pins backend version 0.3.3 and its SHA256 for reproducible installation.
Before running the notebook, check that the installed OmicVerse exposes the adapter:

```python
import omicverse as ov

print("omicverse", ov.__version__)
if not callable(getattr(ov.single, "scslide", None)):
    raise RuntimeError("Install an OmicVerse release that provides ov.single.scslide.")
```

Use a clean installation rather than mixing source checkouts and installed packages.

The initial adapter targets in-memory NumPy/CSR/CSC AnnData. It does not claim
backed, Dask, GPU or full standalone-backend coverage. It copies the input object;
large datasets should use the backend's documented storage APIs directly until
adapter-specific storage tests have been completed.

## Input contract

`obs` contains `sample`, `subject` and `condition` (or explicitly selected names).
A subject can have multiple samples; those samples are not independent replicates.
Each sample has a single response and subject identity. Keep raw counts in a named
layer, existing log-normalized expression in another layer, a boolean HVG mask in
`var`, and a cell-state embedding in `obsm`. The adapter does not silently perform
normalization, HVG selection or embedding construction.

The accompanying notebook generates small synthetic counts and explicitly prepares
all these fields. Its simulated severity is only a demonstration, not a disease
finding or an external validation dataset.

## Public call

```python
result = ov.single.scslide(
    adata,
    sample_key="sample",
    response_key="condition",
    subject_key="subject",
    counts_layer="counts",
    data_layer="data",
    embedding_key="X_pca",
    n_jobs=1,
    random_state=17,
    workflow_kwargs={
        "ncells_per_group": 15,
        "ncells_landmark": 60,
        "ncomp_pls": 3,
        "k_nn": 3,
        "knn_range": 30,
        "ncomp_diffusion": 3,
        "fit_curve": False,
    },
)
sample_adata = result.sample_adata
```

`sample_adata.obs` is **samples**, `sample_adata.var` is **landmarks**. Its `counts`
layer represents cell-to-landmark assignments, not UMI expression.
`sample_adata.obsm['X_scslide_diffmap']` is the sample-level geometry.
`result.prepared.adata` is the backend's cell-level working copy, and
`result.prepared.pls_model` retains the fitted model. The original `adata` is not
modified. A rectangular cell-to-landmark relation is not placed into a cell-level
square `.obsp` slot.

## Reading, plotting and saving

In this synthetic example DC2 and DC3 have negligible variation. Instead of a
degenerate DC1/DC2 scatter, plot DC1 against the observed numeric response.
This is a diagnostic using one diffusion coordinate and one response variable,
not a two-dimensional diffusion embedding. For real cohorts, inspect component
variation and the response scale before choosing a visualization.

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.ticker import MaxNLocator

# DC2 and DC3 carry no useful variation in this simple synthetic example.
# Use a plotting-only copy; retain the original diffusion coordinates.
dc1 = sample_adata.obsm["X_scslide_diffmap"][:, 0]
response = sample_adata.obs["condition"].to_numpy(dtype=float)
assert np.isfinite(dc1).all() and np.ptp(dc1) > 1e-8
assert np.isfinite(response).all() and np.ptp(response) > 0

plot_adata = sample_adata.copy()
plot_adata.obsm["X_dc1_response"] = np.column_stack([dc1, response])
ax = ov.pl.embedding(
    plot_adata, basis="X_dc1_response", size=100, marker="o",
    frameon=True, show=False, title="Sample-level DC1 vs. response",
)
ax.set_xlabel("Diffusion component 1 (DC1)")
ax.set_ylabel("Simulated response")
# Embedding plots hide ticks by default; restore numeric scales for this diagnostic.
ax.xaxis.set_major_locator(MaxNLocator(nbins=5))
ax.yaxis.set_major_locator(MaxNLocator(nbins=6, integer=True))
ax.tick_params(bottom=True, left=True, labelbottom=True, labelleft=True)
plt.show()
```

Save the original sample object and the native results, not the plotting-only copy:

```python
sample_adata.write_h5ad("scslide_samples.h5ad")
result.diffusion.embeddings.to_csv("sample_diffusion_source_data.csv")
result.sample_object.counts.to_csv("landmark_by_sample_counts.csv")
```

When a curve is requested, the adapter adds `obs['scslide_trajectory']` to the sample
object. Its direction is geometrically arbitrary until scientifically anchored.
An overall reversal also reverses trajectory coefficients; do not interpret a raw
positive coefficient as disease upregulation without defining orientation.

## Interpretation and limitations

The response participates in supervised representation learning. Separation by that
same response is not independent prediction. Use subject-level study designs and
appropriate held-out evaluation for generalization. Descriptive gene/trajectory
associations do not automatically have confirmatory FDR guarantees after learning a
trajectory. Experimental OOF, count-splitting and permutation modes are intentionally
not exposed by this adapter. Optional descriptive DE can be requested explicitly via
native workflow parameters; choose real available covariates rather than silently
assuming defaults apply to a new cohort.

This example illustrates sample-level representation and export only. It does
not fit a principal curve or run differential expression. A cohort-specific
analysis should explicitly define the trajectory orientation, cell type and
covariates before requesting descriptive differential expression.

## Executable notebook

```{toctree}
:maxdepth: 1

t_scslide_example
```

## References

- Original scSLIDE: <https://github.com/satijalab/scSLIDE>
- Author workflow: <https://satijalab.org/seurat/articles/scslide_vignette>
- Independent Python backend: <https://github.com/LCGaoZzz/scSLIDE-py>

The Python backend is an independent implementation. Its use does not imply
endorsement by the original authors or a universal speed or FDR advantage.
