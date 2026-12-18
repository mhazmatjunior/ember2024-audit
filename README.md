# Beyond the Headline Number: auditing the EMBER2024 malware benchmark

Code and data for the paper *"Beyond the Headline Number: Temporal Overlap and Hidden False Alarms in the EMBER2024 Malware Benchmark"* ([arXiv link]).

All experiments run on free Google Colab CPUs. Each notebook is self-contained: open it in Colab and choose **Runtime → Run all**.

## Main findings

1. **Challenge scores mix in the training period.** 85% of EMBER2024 challenge files were first seen before the test period. On challenge files first seen after training, the official Win32 model detects 22% instead of 74%. On .NET, a same-file design with four training cutoffs attributes about 11 points of such gaps to temporal overlap.
2. **The 1% FPR hides a false-alarm subgroup.** Clean EXE programs are 12% of clean .NET test files but cause 79% of false alarms. A LightGBM model and an MLP flag largely the same clean EXEs, seven times more often than chance. On real open-source software, the official models flag 0 of 3,685 DLLs but 16% of 179 EXEs. EMBER2018 shows the same DLL/EXE imbalance.
3. **"1% FPR" thresholds do not hold as models age.** The same "1%" thresholds give 0.6–5.4% FPR on later weeks. Separate EXE/DLL thresholds hold EXE false alarms near 1%.
4. **Data note:** every released weekly EMBER2024 data file contains each sample twice. Deduplicate by SHA-256.

## Data files

| File | What it is |
|---|---|
| `data/ember2024_challenge_time_aware_split.csv` | All 6,315 challenge files labelled `inside_training`, `validation` or `after_cutoff` (first seen in week ≥ 52). Report challenge results on `after_cutoff` separately. |
| `data/real_world_clean_software_scores.csv` | 3,864 PE files from 1,053 legitimate packages (NuGet, npm, PyPI, official releases; versions on or before 14 Dec 2024). Includes official-model scores and flags at the independent thresholds. Hashes and metadata only; no binaries. |

## Notebooks (run order)

| Notebook | Paper section |
|---|---|
| `01_data_check` | Duplication audit, DLL/EXE composition |
| `02_main_model_v3` | Main LightGBM model, weekly drift, challenge set by first-seen date |
| `03_rolling_and_attacks_v4` | Rolling-origin models (same-file analysis), random perturbations, model capacity |
| `04_official_models_fixes_thresholds_v5` | Official models, seeds, DLL fixes, threshold strategies |
| `05_win32_win64_v6` | Win32/Win64 generalisation |
| `06_independent_thresholds_hash_audit_vt_v7` | Independent calibration, SHA-256 audit, VirusTotal recheck (needs your own key; optional) |
| `07_mlp_and_dll_flag_v8` | Neural baseline, DLL-flag test with independent thresholds |
| `08_real_world_nuget_ember2018_v9`, `09_real_world_tools_v10` | Real-software test, EMBER2018 composition |

**Independent thresholds** for the official models (1% FPR on clean files from test weeks 52–55):

| File type | Type-specific model | PE model | All-files model |
|---|---|---|---|
| .NET | 0.8899 | 0.8178 | 0.8389 |
| Win32 | 0.4738 | 0.4999 | 0.4954 |
| Win64 | 0.5183 | 0.6325 | 0.6219 |

## Ethics

Only public feature files and released models were used. No malware was downloaded or executed. VirusTotal lookups were by hash only.

## Citation

```
[BibTeX after arXiv]
```

See `CHECKLIST.md` for a one-page evaluation checklist.
