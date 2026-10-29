Measured 2026-10-29 on one machine. This is a runtime measurement. The closing runtime recommendation is for the PR author, and this work changed nothing in the PR.

## Verdict

**No image-read speedup is demonstrated for B or C over A in these measurements.**

- **Image reads.** These are single-thread, primary, 20 balanced rounds, on synthetic TIFFs.
  - On `tiles_1t` (256 tile reads) and `full_jpeg` (one 4096² JPEG read), every candidate's median paired ratio to A is within 1%.
  - Five of those six CIs sit inside the pre-registered ±2% margin.
  - Cl/A on `tiles_1t` is 0.991 [0.978, 1.001]. It reaches 2.2% on the faster side, so ±2% equivalence is not shown for that pair. Its verdict is "inconclusive vs margin".
  - The small `read_tiny` read is wider. B/A there is 0.991 [0.942, 1.001], inconclusive against ±5%.
  - The exploratory threaded, batch and GPU reads (10 rounds) can only resolve differences larger than about 5 to 12%.
- **Profile.** One whole-process profile of A's `tiles_1t` is dominated by libjpeg-turbo decode in the cuslide plugin. `_cucim.abi3.so` had 0.26% of samples.
  - That is context for this workload, not a bound on binding-related cost. CPython API work, allocation and runtime work done for the binding land in other shared objects.
- **Keyword-argument calls.** This is a separate micro result.
  - It is the only Holm-significant difference: `kwarg_size` B/A observed 0.915 [0.904, 0.946], Holm p 0.0087. That is 8.5% lower latency, 10.6 ns on a 124 ns call.
  - The sibling hyperthread (CPU 7) was busier during A's processes than B's. Robustness checks put the B/A reduction at about 5 to 9% (6 to 11 ns), not exactly 8.5%. The checks were per-process minimums 0.915 [0.889, 0.968], an adjustment to equal CPU 7 load 0.949, and the both-quiet rounds 0.920.
  - The direction is confirmed by instruction counts: A runs about 100 more instructions per keyword call than B.
  - C and Cl point the same way (C/A 0.938, Cl/A 0.929 observed), but are not Holm-significant (Holm p 1 and 0.16).
  - This is a measured association consistent with the Limited-API dispatcher mechanism. It is not an exact causal speedup.
- **Other micro workloads.** `metadata` is equivalent within ±5% for every pair. `attr_bits` and `read_tiny` show no established mode effect: B/A is inconclusive against ±5% on both.
- **Startup.** Exploratory, 10 rounds, one sample per process.
  - Loading the split-mode binding took about 0.2 to 0.4 ms longer than A: C/A +207 µs, Cl/A +399 µs.
  - Measured in the same processes, preloading `libcucim.so.26` took a median of 0.44 to 0.49 s, so the gap is about 0.1% of that.

**Runtime recommendation to the PR author.** Keep A, the PR's linked `NB_STATIC` + `STABLE_ABI` build. These measurements show no runtime reason to switch.

- **B** would trade the single `cp312-abi3` wheel for per-Python-version wheels. Its only demonstrated gain is about 6 to 11 ns per keyword-argument call. For scale, the smallest `read_region` measured here, 16×16 on a tiny file, took about 16 µs.
- **C** adds a runtime dependency on `nanobind-backend` and a coupling to the backend ABI version. It also costs about 0.2 to 0.4 ms more binding load, for a keyword-call direction similar to B's but not significant.

If packaging or ABI policy favors B or C, these measurements do not argue against them on speed either.

## Candidates and controls

All variants use the same source revision `67b37775b60d43b02a9b4b4c8391ab67a931bf0a`, the PR head resolved live at the start and unchanged at the end. Every native file is byte-identical across variants: `libcucim.so.26` and `cucim.kit.cuslide`, `cuslide2` and `cumed` came from one build. CPython 3.12.16 is the standard GIL build. nanobind is 3.1.0, with `PROTECT_STACK NOMINSIZE` and no LTO in every candidate.

| id | binding | file | size | dispatcher compiled under | backend |
|---|---|---|---|---|---|
| A | `NB_STATIC STABLE_ABI` (PR as is) | `_cucim.abi3.so` | 577,064 B | Limited API 3.12 | none |
| A2 | byte-identical copy of A at its own path (null control) | `_cucim.abi3.so` | 577,064 B | Limited API 3.12 | none |
| B | `NB_STATIC` | `_cucim.cpython-312-x86_64-linux-gnu.so` | 585,256 B | full API | none |
| C | `BACKEND_MODULE nanobind_backend STABLE_ABI_VERSION 3.12` | `_cucim.abi3.so` | 429,176 B | full API (in backend) | official PyPI `nanobind-backend` 1.0.0 cp312 wheel, 230,640 B |
| Cl | same C frontend (same sha256) | `_cucim.abi3.so` | 429,176 B | full API (in backend) | same package layout, built locally with A/B's flags, 237,536 B |

**Cl and the official backend.** Cl exists because the official backend differs from A/B's toolchain. The backend worker characterized it from the binary and from a replay of its CMake configure step:

- It was built from nanobind v3.0.0 with GCC 14.2.1.
- It has no stack protector, and `nb_backend.cpp` is built at `-Os`.
- It calls through a lazily bound PLT.

Cl uses conda GCC 14.4.0 with `-O3`, `-fstack-protector-strong`, `-fno-plt` and `BIND_NOW`.

**How the mode was proven.** The evidence is in `validation/build-mode.json` and is produced by `scripts/verify_build_mode.py`.

- Compile definitions: A has `Py_LIMITED_API=0x030C0000` on the module and on libnanobind, B has none, and C has `NB_BACKEND_MODULE=nanobind_backend` with `Py_LIMITED_API=0x30c0000`.
- Undefined Python symbols checked against CPython v3.12.16 `Misc/stable_abi.toml`: A and C have 0 outside the stable ABI, and B has 5. So B is genuinely version-specific and is not labeled abi3.
- The live internals key: A's is `..._v22_stable_`, and the others' are `..._v22_`.
- The backend path, which each split variant loads from its own tree.

Every timed record also checks the sha256 of each mapped binary against `env/variants-manifest.json`. There were 0 mismatches.

## Correctness gates, all passed before timing

| check | result |
|---|---|
| PR clara unit tests (`tests/unit/clara`, `test_init.py`, `test_cucim.py`) | 139 passed and 1 skipped on all five variants. The skip is the upstream `gh-626` marker. |
| cross-variant equivalence (`scripts/check_equivalence.py`) | identical results in every variant: shapes, metadata hash, properties, pixels at levels 0 to 2, batch reads, GPU read, and exception types and messages |
| pixels vs tifffile | max abs diff 0 on JPEG and deflate levels 0 to 2 and on the tiny file |
| per-run checksums | one checksum per workload across all 1,250 timed processes |

Two observations were identical in every variant, so they are not binding effects:

- The GPU (nvJPEG) decode differs from the CPU decode by up to 94 levels.
- Passing a `str` location raises `RuntimeError: std::bad_cast`.

## Design

The pre-registration is `PREREGISTRATION.md`, written before any primary data existed. Each design element below fixes an item from the pre-run review, `review/methodology-prerun.md`.

- **Processes.** Each measurement is a fresh process pinned with `taskset`: CPU 6, a P-core, for single-thread workloads, and one hyperthread per P-core (`0,2,…,14`) for threaded ones.
  - Every primary process ended with its pinned affinity intact.
  - The exception is all 50 exploratory `gpu_jpeg` processes. They ended with affinity 0 to 31, because CUDA or CuPy init reset the main thread's mask. Every variant was affected equally.
  - Each process takes 15 samples after 3 warmup batches, with GC off while timing. `startup_binding` is the exception: 1 sample, no warmup.
  - Micro batches last about 50 ms. End-to-end workloads take one operation per sample.
  - The per-process statistic is the median of its samples.
- **Order.** Variant order follows a Williams design over 5 variants, with 10 rows. Each variant takes each slot twice per cycle and follows each other variant twice.
  - The primary run is 20 rounds, two full cycles. The exploratory run is 10 rounds, one cycle.
  - One extra warm round runs first and is discarded.
  - Records carry a unique `run_id`, pairing is within `(run_id, round)`, and the driver refuses to overwrite output.
- **Equal paths.** Every variant's `PYTHONPATH` is `[<root>/src, <root>/backend]`, with an empty `backend/` dir where there is no backend. Bytecode is precompiled and `PYTHONDONTWRITEBYTECODE=1`.
- **Statistics.** For each pair the report gives the median of per-round paired ratios with a percentile-bootstrap 95% CI (10,000 resamples) and the median paired absolute difference per op with its CI. The test is a two-sided Wilcoxon signed-rank on log ratios. Holm correction applies within the primary family: 6 workloads × {B/A, C/A, Cl/A}, 18 tests.
- **Margins.** Equivalence margins were set in advance: ±5% for micro workloads and ±2% for end-to-end ones.
- **Controls.** A2/A tests the null on every workload, and `noop` measures the harness loop.
- **Caches.**
  - The OS page cache was warm, since the data is 9.4 MB in total and was read repeatedly.
  - The cuCIM tile cache was off, asserted as `NoCache` in every process.
  - CPU and GPU clocks were left at their defaults: intel_pstate `powersave`, EPP `balance_performance`, turbo on.
  - No caches were dropped.

## Primary results

Values are the median of per-process medians over n = 20 rounds per variant. Ratios are time ratios X/A with 95% CIs, and a value below 1 means X has lower latency.

The run drifted 4 to 13% slower from its first half to its second. So compare variants through the paired ratios, and treat the absolute columns as context only.

| workload | A | B | C | Cl | B/A | C/A | Cl/A | A2/A (null) |
|---|---|---|---|---|---|---|---|---|
| noop (harness loop) | 14.26 ns | 14.06 ns | 14.66 ns | 14.47 ns | 0.983 [0.935, 0.996] | 1.008 [0.970, 1.054] | 0.994 [0.958, 1.020] | 0.994 [0.928, 1.034] |
| attr_bits (`def_ro` getter) | 26.44 ns | 27.16 ns | 26.20 ns | 26.68 ns | 1.017 [0.988, 1.065] | 0.984 [0.965, 0.996] | 1.005 [0.979, 1.046] | 1.008 [0.972, 1.027] |
| kwarg_size (`img.size(dim_order="XYC")`) | 123.8 ns | 115.2 ns | 114.9 ns | 115.6 ns | **0.915 [0.904, 0.946]** | 0.938 [0.913, 0.967] | 0.929 [0.904, 0.948] | 1.003 [0.973, 1.069] |
| metadata (dict conversion) | 6.47 µs | 6.52 µs | 6.50 µs | 6.55 µs | 1.003 [0.984, 1.025] | 1.001 [0.986, 1.022] | 1.011 [0.987, 1.022] | 1.008 [0.973, 1.018] |
| read_tiny (16×16 `read_region` + `np.asarray`) | 16.14 µs | 15.93 µs | 16.37 µs | 15.98 µs | 0.991 [0.942, 1.001] | 0.996 [0.987, 1.008] | 0.991 [0.958, 1.004] | 0.996 [0.976, 1.004] |
| tiles_1t (256 × 256² tile reads, one thread) | 36.82 ms | 36.90 ms | 36.77 ms | 36.45 ms | 1.003 [0.985, 1.018] | 0.993 [0.985, 1.001] | 0.991 [0.978, 1.001] | 0.998 [0.995, 1.012] |
| full_jpeg (4096² read, one thread) | 46.53 ms | 46.39 ms | 46.33 ms | 46.22 ms | 1.002 [0.993, 1.009] | 0.993 [0.982, 1.012] | 0.990 [0.983, 1.014] | 0.995 [0.988, 1.012] |

**Absolute deltas for `kwarg_size`.** B−A is −10.6 ns [−12.5, −6.8], C−A is −7.6 ns [−10.7, −3.9], and Cl−A is −9.4 ns [−11.6, −6.9].

**Holm-adjusted p on the primary family.**

- `kwarg_size`: B/A 0.0087, Cl/A 0.16, C/A 1.
- Every other primary test: Holm p of 0.93 or more.

C/A on `kwarg_size` has a bootstrap CI that excludes 1, but its Wilcoxon p is 0.15. That comes from a few high-variance rounds, so its direction is supported and its significance is not. Even A2, which is byte-identical to A, ran 1.36 to 1.60 times slower than A in 3 of 20 `kwarg_size` rounds.

**Keyword-call robustness.** The post-run review computed these in `review/scratch/robust.out` and `review/scratch/kwarg_c7.out`.

| pair | observed median ratio | per-process minimum ratio [95% CI] | adjusted to equal CPU 7 load (Theil-Sen) | rounds where both CPU 7s were quiet | instructions/op vs A |
|---|---|---|---|---|---|
| B/A | 0.915 | 0.915 [0.889, 0.968] | 0.949 | 0.920 (n = 7) | 0.962 |
| C/A | 0.938 | 0.931 [0.914, 0.949] | 0.944 | 0.923 (n = 5) | 0.977 |
| Cl/A | 0.929 | 0.957 [0.898, 0.978] | 0.934 | 0.926 (n = 5) | 0.974 |
| A2/A (null) | 1.003 | 1.016 [0.981, 1.071] | 1.015 | 1.016 (n = 5) | 1.006 |

The B/A reduction is robust in direction. Its size is about 5 to 9%, or 6 to 11 ns, depending on how the uneven sibling-CPU contention is handled.

Full tables, including C/B, Cl/B and C/Cl, position effects and IQRs, are in `results/primary/report.md`. The CSVs are `summary.csv`, `ratios.csv` and `position.csv`.

## Exploratory results

These are 10 rounds with no multiplicity correction, so they are effect sizes only. Full tables are in `results/exploratory/report.md`.

| workload | A | B/A | C/A | Cl/A | A2/A |
|---|---|---|---|---|---|
| startup_binding (`_cucim` load, libcucim preloaded) | 827 µs | 0.966 [0.905, 1.036] | **1.236 [1.179, 1.484]**, +207 µs | **1.411 [1.188, 1.670]**, +399 µs | 0.993 [0.892, 1.111] |
| method_size (positional str arg) | 110.7 ns | 0.917 [0.794, 1.001] | 0.925 [0.820, 1.120] | 0.907 [0.789, 1.023] | 0.989 [0.894, 1.103] |
| prop_ndim (getter with GIL release) | 69.8 ns | 0.958 [0.826, 1.010] | 0.990 [0.797, 1.023] | 0.913 [0.823, 1.003] | 0.956 [0.843, 1.068] |
| prop_dtype (new object per call) | 87.2 ns | 1.075 [0.984, 1.263] | 1.038 [0.961, 1.105] | 1.053 [0.979, 1.135] | 0.980 [0.946, 1.029] |
| raise_level (C++ exception to `ValueError`) | 4.85 µs | 0.963 [0.895, 1.025] | 0.982 [0.912, 1.086] | 0.985 [0.941, 1.035] | 1.004 [0.933, 1.029] |
| props_bundle | 1.17 µs | 0.982 [0.966, 1.212] | 1.008 [0.978, 1.089] | 1.019 [0.993, 1.182] | 1.021 [0.985, 1.074] |
| open_tiny (`CuImage(path)`) | 10.6 µs | 1.004 [0.908, 1.051] | 1.000 [0.945, 1.056] | 1.010 [0.925, 1.033] | 1.031 [0.981, 1.101] |
| full_deflate | 62.0 ms | 1.001 [0.930, 1.064] | 1.000 [0.943, 1.087] | 1.018 [0.949, 1.121] | 0.984 [0.916, 1.000] |
| tiles_8t (8 threads) | 8.49 ms | 0.981 [0.895, 1.075] | 0.970 [0.898, 1.077] | 0.990 [0.883, 1.085] | 0.951 [0.862, 1.067] |
| batch_8w (`num_workers=8`) | 24.8 ms | 0.976 [0.924, 1.062] | 0.989 [0.952, 1.048] | 0.995 [0.963, 1.070] | 0.992 [0.928, 1.016] |
| gpu_jpeg (4096², `device="cuda"`) | 34.3 ms | 0.983 [0.966, 1.007] | 0.986 [0.961, 1.020] | 0.973 [0.952, 0.994] | 0.998 [0.969, 1.017] |

**Startup.** The timed region is the whole `_cucim` `exec_module`, with no phase split. Attributing the split-mode gap to the backend import (`nanobind_backend/__init__.py`, then `_nb_backend_v1`, then `fill()`) is an inference from what split mode adds, not a measurement.

- The C-versus-Cl difference is unresolved: C/Cl is 0.86 [0.73, 1.37]. Cl's `BIND_NOW` eager relocation is only a guess at why Cl's median is higher.
- In the same exploratory processes, preloading `libcucim.so.26` took a median of 0.44 to 0.49 s (n = 50 per variant). Against that, the 0.2 to 0.4 ms gap is about 0.1%, and about 0.12% at the upper end of the CI.

**`method_size`** (positional string argument). Times point the same way as `kwarg_size`, but instructions per op do not move beyond the A/A2 null. Under the pre-registered rule it is not counted as a binding-mode effect, and it is not evidence for the keyword mechanism.

**`gpu_jpeg` Cl/A.** Its unadjusted p is 0.014. That is one of 44 exploratory comparisons against A, the GPU decode path is identical across variants, and A2/A is 0.998. Treat it as chance.

## Mechanism check: instructions per operation (unreported counter pass)

`scripts/instr_per_op.py` runs `perf stat --no-inherit` on the main thread with the P-core PMU and no multiplexing. It compares runs at N and 2N ops, so process startup cancels. Each value is the median of 3. The raw data is `profiles/instr-per-op.{txt,json}`.

The script was written after the timed runs, so it postdates `env/harness-frozen.sha256`. The rule it checks ("instruction counts must move with a micro gap") was pre-registered. It is a mechanism check only.

| workload | A | A2 | B | C | Cl |
|---|---|---|---|---|---|
| noop | 452 | 447 | 452 | 453 | 440 |
| attr_bits | 817 | 817 | 814 | 809 | 805 |
| kwarg_size | 2670 | 2687 | **2569** | 2607 | 2600 |
| method_size | 2430 | 2387 | 2394 | 2395 | 2398 |
| prop_ndim | 1226 | 1244 | 1247 | 1246 | 1238 |
| prop_dtype | 1916 | 1949 | 1962 | 2027 | 1896 |
| metadata | 115,952 | 114,731 | 115,522 | 114,201 | 113,499 |
| read_tiny | 282,130 | 284,909 | 280,780 | 282,305 | 279,622 |

A versus A2, which are identical binaries, puts the resolution at about 1 to 3%.

- Only `kwarg_size` separates A (2,670, with repeats from 2,664 to 2,674) from B (2,569, with repeats from 2,568 to 2,574) by more than that floor. C and Cl fall in between.
- This supports the mechanism the pre-run reviewer found in nanobind's source (`nb_func.cpp`): under the Limited API, the dispatcher handles keyword names per call. In split mode the dispatcher lives in the full-API backend.
- The mechanism is inferred from source plus counts, not from a symbol-level profile.
- Cycle counts from this pass were too noisy to use. My guess is that process-startup variance dominates them, but that cause is not verified. They are not reported.

## Limiter, from benchmark-checklist question 1

The profile is a single `perf record` of variant A's whole `tiles_1t` process. It covers import, CUDA init, the timed scans and the harness's post-run sha256 hashing (libcrypto 1.3%, libudev 3.4%). All shares are of that whole process.

- 49% of samples are in `cucim.kit.cuslide`, which is libjpeg-turbo: `decode_mcu` 24.9%, IDCT 8.6% and YCbCr→RGB 5.4%.
- 28% are unresolved kernel time, because kernel symbols are hidden by `kptr_restrict`. What that kernel time is, for example page faults during import or during the reads, is not determined.
- libc is 8.1% in total, of which `__memmove_avx_unaligned_erms` is 2.5%. The Python interpreter is 6.8%.
- `_cucim.abi3.so` is 0.26% and `libcucim.so.26` 0.27%. Source: `profiles/tiles_1t-A.dso.txt` and `profiles/tiles_1t-A.symbols.txt`.

This profile only shows that decode dominates this synthetic-TIFF workload. The `_cucim` share is not a strict upper bound on binding-related cost, because CPython API calls, allocation and runtime work on the binding's behalf are attributed to `python3.12`, libc and the kernel.

As supporting context only, and not a bound: the observed `read_tiny` B/A gap, about 0.14 µs, times 256 calls per scan is about 36 µs, or 0.1% of 36.8 ms. Even at the CI end, 0.96 µs × 256, it is about 0.7%. `read_tiny` and a 256² tile read exercise different work, so this only agrees with the null timings. It does not limit them.

Only A was profiled. The other variants share every native file, and their median `tiles_1t` timings are within 1% of A's.

## Noise and contention

- **Desktop load.** The machine ran an unstoppable desktop load: agentsview, gnome-shell, Chrome and others, about 4 busy hardware threads. Load average rose from 5.5 at the start to 8.0 at the end (primary median 5.9, exploratory median 7.5). Chrome's GPU process held about 36 to 38% of the GPU's SM time.
- **Balanced across variants.** Median load at process start agreed within about 1%, and involuntary context switches within about 2 to 4%.
- **Not balanced: the sibling hyperthread (CPU 7).**
  - In the primary single-thread processes, median busy time on CPU 7 was 15 jiffies for B and 18 to 21.5 for the others. Pooled, that is a 43% spread.
  - In the exploratory run B had the busiest sibling, at 28, so the imbalance flips direction between runs. A Friedman test per workload gives p 0.08 to 0.35, so it is most likely chance.
  - It still moves micro medians. CPU 7 busy time predicts slowness in every single-thread primary workload (Spearman 0.33 to 0.49, p ≤ 7e-4).
  - That is why the keyword result is reported as a 5 to 9% range.
- **Drift.** The primary run slowed 4 to 13% from its first half to its second. Pairing within rounds cancels it.
- **Position effects.** In the primary run the median value relative to the round's geometric mean, by slot, is 0.976 to 1.029. In the exploratory run it is 0.89 to 1.09. The Williams design balances position exactly across variants.
- **Noise floor.**
  - `noop`, which does no binding work, shows B/A 0.983 (p 0.02) and C/B 1.046 (p 0.009), about 0.25 to 0.6 ns.
  - The B/A gap disappears in paired per-process minimums: 0.994 [0.974, 1.005], p 0.26. That points to sibling-CPU contention, not code differences.
  - The A2/A nulls contain 1 but are wide, for example `noop` [0.928, 1.034] and `kwarg_size` [0.973, 1.069].
  - Treat micro gaps of a few percent, or under about 1 ns, as contention noise unless instruction counts move with them.

## Limitations

- **One machine.** It is an i9-13900K hybrid CPU running a shared desktop, with an RTX A6000 driven by driver 610.43.02. Conda toolchains were used: GCC 14.4, CUDA 13.3. Results on manylinux-built wheels, other CPUs or an idle server may differ in the sub-percent and few-ns range.
- **Synthetic data only.** These are pyramidal TIFFs from the PR's own `tests/util/gen_image.py`: 4096² JPEG and deflate with 256-pixel tiles, plus a 32×24 tiny file. Real Aperio SVS or Philips slides were not available locally (`./run download_testdata` needs Docker), so vendor-format paths are a gap. The deflate file compresses so well that `full_deflate` is close to a memory copy.
- **Exploratory set.** It ran later under higher load (median 7.5), with 10 rounds, so its CIs are wide. Treat it as effect sizes, not tests.
- **The official backend differs from the PR's nanobind.** It is nanobind v3.0.0 code built with a different toolchain and flags, as described above. Cl controls for the flags and toolchain. The v3.0.0-versus-3.1.0 code difference in the official wheel is not separately measured.
- **Out of scope.** Free-threading, Python 3.13 and 3.14, LTO, and multi-process scaling were not measured. Build time and size are supplementary only. The binding builds took 26 s for A, 20 s for B and 23 s for C, each a single run.
- **Counter pass.** Instructions only, with cycles discarded. There is no per-symbol profile for the micro workloads.

## Reproduce

Work tree: `W=/home/gbae/.local/state/cucim-verify/work/abi-three-way-2026-10-29`. Evidence: `E=/home/gbae/.local/state/cucim-verify/evidence/abi-three-way-2026-10-29`.

```bash
# 1. Isolated clone at the frozen revision, plus candidate worktrees and patches
git init $W/src && cd $W/src && git fetch --depth 30 https://github.com/gigony/cucim.git 67b37775b60d43b02a9b4b4c8391ab67a931bf0a && git checkout --detach FETCH_HEAD
for c in A B C; do git -C $W/src worktree add --detach $W/cand-$c 67b37775b60d43b02a9b4b4c8391ab67a931bf0a; done
git -C $W/cand-B apply $E/patches/candidate-B.patch; git -C $W/cand-C apply $E/patches/candidate-C.patch   # A has no patch
# 2. Offline clone of the env (package list in $E/env/conda-explicit.txt)
conda create --offline -p $W/env-py312 --clone /home/gbae/mambaforge/envs/cucim-verify-py312
# 3. Builds
bash $E/scripts/build_native.sh; for c in A B C; do bash $E/scripts/build_binding.sh $c; done
# 4. Backends: the official wheel (sha256 in validation/backends.json) installed with pip --target $W/backends/official; Cl as follows
bash $E/scripts/build_backend_local_pkg.sh
# 5. Data, variant trees and gates
$W/env-py312/bin/python $W/src/python/cucim/tests/util/gen_image.py -d $W/data tiff:jpeg:stripe:4096x4096:256:jpeg tiff:deflate:stripe:4096x4096:256:deflate tiff:tiny:stripe:32x24:16:jpeg
P=$W/env-py312/bin/python
$P -s $E/scripts/assemble_variants.py && $P -s $E/scripts/verify_build_mode.py && bash $E/scripts/run_unit_tests.sh && $P -s $E/scripts/check_equivalence.py
# 6. Timed runs (serial, nothing else running), reports, unreported mechanism checks
$P -s $E/scripts/bench_driver.py $W/variants/variants.json NEW_primary.jsonl --set primary --rounds 20
$P -s $E/scripts/bench_driver.py $W/variants/variants.json NEW_exploratory.jsonl --set exploratory --rounds 10
$P -s $E/scripts/bench_report.py $W/variants/variants.json $E/env/variants-manifest.json OUT_DIR NEW_primary.jsonl
$P -s $E/scripts/instr_per_op.py OUT.json; OPS=1 bash $E/scripts/profile_limiters.sh tiles_1t
```

## Evidence index (under `E`)

- **Write-ups.** `REPORT.md` (this file) and `PREREGISTRATION.md`.
- **`raw/`.** `primary.jsonl` (735 records: 700 timed plus 35 warm) and `exploratory.jsonl` (605 records: 550 timed plus 55 warm). Also `run-chain.log`, and `pilot/`, which holds calibration data only and is not reported.
- **`results/primary/` and `results/exploratory/`.** Each has `report.md`, `summary.csv`, `ratios.csv`, `position.csv` and `validation.json`.
- **`validation/`.**
  - `build-mode.{json,txt}`, `unit-*.{log,xml}`, `unit-summary.txt` and `equivalence.{json,txt}`.
  - `backends.{md,json}` and `official-wheel-metadata/`.
- **`profiles/`.** `instr-per-op.{txt,json}` and `tiles_1t-A.{dso,symbols}.txt`.
- **`patches/`.** `candidate-{A,B,C}.patch`. A's is empty by design.
- **`scripts/`.** Every lever used, plus `backend-tools/`, the backend worker's characterization scripts. `env/harness-frozen.sha256` has the harness hashes taken before the timed runs.
- **`env/`.**
  - Machine and toolchain: `machine-prerun.txt` and `toolchain.txt`.
  - Packages: `conda-explicit.txt` and `conda-list.txt`.
  - Data and variants: `datasets.sha256`, `datasets-structure.txt`, `variants.json` and `variants-manifest.json`.
  - Preservation: `original-checkout-{before,after}.txt`, `original-checkout-diff.txt` (empty), `pr-head-{before,after}.txt` and `pr-outside-activity.txt`.
  - Workers: `worker-settings.jsonl`.
  - Also `cpython-v3.12.16/stable_abi.toml`, `assemble.log` and `harness-frozen.sha256`.
- **`review/`.**
  - `methodology-prerun.md`, the pre-run review whose 7 must-fix items were applied.
  - `draft-conclusions.md`, the coordinator draft.
  - `results-review.md`, the post-run review. Its verdict was "usable with corrections", and they are applied in this file.
  - `scratch/`, the reviewer's independent recomputation scripts and outputs.
- **`build-logs/`.** Native, binding and backend build logs, plus `binding-times.txt`.

## Preservation and delegation

- **Original checkout.** `/home/gbae/.herdr/worktrees/cucim/worktree-cucim-dev` is unchanged. The before and after snapshots match exactly: HEAD `328a9191`, branch, status, tracked-diff hash, refs, worktrees, stash and the `.claude/` file listing. All builds and edits happened in the separate work tree `W`.
- **PR #1188.**
  - The head is `67b37775b60d43b02a9b4b4c8391ab67a931bf0a` at both start and end. The title and the body sha256 are unchanged.
  - This work made no pushes, comments, reviews or edits on GitHub.
  - Concurrent outside activity: a `COMMENTED` review by `gigony` at 2026-10-29T18:28:01Z moved the PR's `updatedAt`.
- **Untouched.** No shared conda env, Herdr session or global pstack or Claude setting was modified. The shared `cucim-verify-py312` env was only cloned, offline.
- **Workers.** All three were `pstack:poteto-agent` delegates requested with model `opus` and effort `xhigh`: backend staging, the pre-run methodology review and the post-run results review.
  - Every assistant turn in their transcripts reports `claude-opus-5-5` (`env/worker-settings.jsonl`).
  - The effort value is the one recorded in each spawn's metadata. The workers cannot observe it from inside.
