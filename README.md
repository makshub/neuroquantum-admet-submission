# NeuroQuantum: qBraid 2026 Quantum Applications Hackathon, Challenge 1 (Improving drug discovery)

Team NeuroQuantum: Milan Maksimovic (lead, GitHub `makshub`) and Yutaro Yamaguchi (GitHub `yuta-rooo`), students at Hiroshima University.

This repository holds the submission deck and the evidence of our qBraid runs. The full code is in our private repository `makshub/qbraid-qml-admet-tdc` and is available to the judges on request.

## Deck

- `deck/NeuroQuantum_deck.pdf` (8 slides)
- `deck/NeuroQuantum_deck.pptx` (editable)

## What we claim

A quantum kernel is allowed into ADMET prediction only where a strict rule, written before the run, says it beats the best classical-only arm by more than that arm's standard deviation. Controls: a twin without entanglement, random features, a parameter-matched network and shuffled labels.

- The test can see a quantum signal: with labels that carry a share alpha of quantum-readable structure, strict wins out of 20 cells at alpha 0, 0.1, 0.2, 0.3, 0.4, 0.5, 0.6 are 0, 1, 3, 8, 16, 20, 20. The twin without entanglement wins 0 of 140 cells. Minimum detectable share at 80% power: 0.4.
- It runs on a real quantum processor: IQM Garnet, 70 real molecules, 105 packed circuits. Quantum kernel AUC 0.814 against 0.587 for the best classical arm, shuffled labels 0.492, kernel Spearman against the exact kernel 0.895. Rule written before the run: PASS.
- Hardware matches the free qBraid simulator on the same 66 rows: exact 0.905, free simulator 0.844, IQM Garnet 0.835, best classical 0.610.
- On real ADMET labels we find no strict quantum win today (0 of 65 cells, 13 endpoints). We claim a test, a detection threshold and a hardware path, not an advantage on ADMET labels.

## Evidence

- `evidence/qbraid_jobs.csv`: 363 unique qBraid job IDs (IQM Garnet 250, qBraid free simulator 110, IonQ Forte-1 3) with route, status, timestamps and credits charged.
- `evidence/qbraid_summary.txt`: totals by route.
- `evidence/hardware_verdicts.txt`: verdict lines of the hardware runs.
- `evidence/detection_power_curve.csv`: strict wins per arm and alpha with Wilson intervals.
