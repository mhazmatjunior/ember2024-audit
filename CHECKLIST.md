# Checklist: evaluating a malware detector on EMBER2024

1. **Deduplicate by SHA-256** before training and testing. Every released weekly file repeats each sample.
2. **Set thresholds on held-out training weeks**, never on test data. Report the FPR the threshold actually reaches on the test weeks.
3. **Split challenge results by time.** Report detection on challenge files first seen after your training cutoff (`data/ember2024_challenge_time_aware_split.csv`), with the number of files.
4. **Report FPR for clean EXEs and DLLs separately**, and detection within EXEs at a fixed FPR. The overall FPR is dominated by DLLs.
5. **Report detection at 0.1% FPR** and precision at realistic malware rates (for example 1%), not only at 50/50.
6. **Check false alarms on real clean software**, not only on benchmark files.
7. **For .NET models, test DLL-flag sensitivity** (set only IMAGE_FILE_DLL on detected malware EXEs).
8. **In deployment, recalibrate thresholds regularly** (for example monthly), and consider separate EXE/DLL thresholds.
9. **Report seeds** (mean ± SD) separately from sample-based confidence intervals.
