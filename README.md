# Hi, I'm Faisal Sharif

**Data Engineer & Python Open-Source Contributor** based in Bengaluru, India (5+ years of experience across cloud data warehousing, distributed Python data systems, and scientific computing).

- **Portfolio & Engineering Notes:** [faisal37990.github.io](https://faisal37990.github.io/)
- **Live Diagnostic App:** [Pipeline Data & Schema Diagnostic Studio](https://faisal37990.github.io/pipeline-diagnostic-studio/)
- **LinkedIn:** [linkedin.com/in/mohammedalfaisal-sharif](https://linkedin.com/in/mohammedalfaisal-sharif/)
- **Email:** [er.faisalsharif@gmail.com](mailto:er.faisalsharif@gmail.com)

---

### Featured Project

- **[`pipeline-diagnostic-studio`](https://github.com/faisal37990/pipeline-diagnostic-studio)** ([Live App](https://faisal37990.github.io/pipeline-diagnostic-studio/)) — Zero-backend browser diagnostic studio for inspecting JSON/SQL pipeline payloads, schema drift, PII masking, Iceberg manifest bloat, GCS HNS collisions, Snowflake type evolution, and BigQuery FinOps guards (`132/132` automated engine tests).

---

### Selected Upstream Open-Source Contributions

- **Lakehouse & Cloud Storage:**
  - [`apache/iceberg-python#4630`](https://github.com/apache/iceberg-python/pull/4630) & [`#4631`](https://github.com/apache/iceberg-python/pull/4631) — Safe `purge_table()` cleanup and eliminating deleted-only parent manifest-list bloat.
  - [`fsspec/gcsfs#1244`](https://github.com/fsspec/gcsfs/pull/1244) — GCS Hierarchical Namespace (HNS) `info()` and `mv()` cache consistency (`10/10` CI green).
  - [`fsspec/s3fs#1108`](https://github.com/fsspec/s3fs/pull/1108) — Least-privilege cross-account `makedirs(..., exist_ok=True)` writes.
  - [`fsspec/adlfs#566`](https://github.com/fsspec/adlfs/pull/566) — User-Assigned Managed Identity `client_id` routing on Azure ADLS.
  - [`boto/s3transfer#438`](https://github.com/boto/s3transfer/pull/438) — Retrying transient `FlexibleChecksumError` failures across `TransferManager` and `ProcessPoolDownloader`.
  - [`fsspec/universal_pathlib#619`](https://github.com/fsspec/universal_pathlib/pull/619) — Immutable `StorageOptions` and Rust `object_store` translation across S3/GCS/Azure.
  - [`dask/fastparquet#1004`](https://github.com/dask/fastparquet/pull/1004) — Preventing alphanumeric Hive partition codes from being misparsed as timestamps.
  - [`SQLMesh/sqlmesh#6326`](https://github.com/TobikoData/sqlmesh/pull/6326) — Snowflake integer alias and scale-alteration schema-diff compatibility.
- **Distributed Python & Scientific Computing:**
  - [`pydata/numexpr#590`](https://github.com/pydata/numexpr/pull/590) — Re-landing PEP 561 static typing with explicit `import numpy.typing` for NumPy 1.26 (`mypy` & `pyright` 0 errors, `pre-commit.ci` green).
  - [`dask/dask-image#449`](https://github.com/dask/dask-image/pull/449) — CuPy GPU dispatch & `HighLevelGraph` chunk materialization for `map_coordinates` (`22/22` CI green).
  - [`Unidata/cftime#447`](https://github.com/Unidata/cftime/pull/447) — PEP 561 Cython type stubs (`py.typed`, `_cftime.pyi`) verified by `mypy.stubtest` (`16/16` CI green).
  - [`xarray-contrib/flox#532`](https://github.com/xarray-contrib/flox/pull/532) — Vectorized all 13 Hyndman & Fan NumPy quantile methods and explicit `finalize_kwargs`.
  - [`cloudpipe/cloudpickle#632`](https://github.com/cloudpipe/cloudpickle/pull/632) — Cycle-safe preservation of `__cause__`, `__context__`, and `__suppress_context__` in exception pickling.
  - [`xpublish-community/xpublish#367`](https://github.com/xpublish-community/xpublish/pull/367) — RFC 8259 & Zarr-spec JSON serialization for non-finite dataset attributes (`RTD` & `pre-commit.ci` green).
  - [`zarr-developers/VirtualiZarr#1179`](https://github.com/zarr-developers/VirtualiZarr/pull/1179) & [`zarr-developers/numcodecs#927`](https://github.com/zarr-developers/numcodecs/pull/927) — Zarr V3 `dimension_names` axis propagation and Blosc v2 header re-exports.
  - [`dask/dask#12832`](https://github.com/dask/dask/pull/12832), [`dask/dask-kubernetes#982`](https://github.com/dask/dask-kubernetes/pull/982), [`dask/dask-gateway#954`](https://github.com/dask/dask-gateway/pull/954), [`dask/dask-cloudprovider#489–#492`](https://github.com/dask/dask-cloudprovider/pull/492) & [`dask/dask-ml#1032`](https://github.com/dask/dask-ml/pull/1032) — Distributed array fixes, operator CVE hardening, shutdown DNS fallback, AWS ECS reliability, and pytest 8+ CI compatibility.
  - [`Unidata/siphon#1105`](https://github.com/Unidata/siphon/pull/1105), [`intake/intake#903`](https://github.com/intake/intake/pull/903), [`intake/intake-xarray#151`](https://github.com/intake/intake-xarray/pull/151), [`fsspec/kerchunk#600`](https://github.com/fsspec/kerchunk/pull/600), [`dask/zict#115`](https://github.com/dask/zict/pull/115), [`dask/partd#88`](https://github.com/dask/partd/pull/88), [`dask/cachey#30`](https://github.com/dask/cachey/pull/30) & [`jborean93/smbprotocol#373`](https://github.com/jborean93/smbprotocol/pull/373).

---

### Core Stack

`Python` · `SQL` · `GCP BigQuery` · `Apache Iceberg` · `dbt` · `Dask` · `Xarray` · `Zarr` · `fsspec` · `Docker` · `Kubernetes` · `GitHub Actions`
