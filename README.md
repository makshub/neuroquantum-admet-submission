# NeuroQuantum: qBraid 2026 Quantum Applications Hackathon, Challenge 1 (Improving drug discovery)

Team NeuroQuantum: Milan Maksimovic (lead, GitHub `makshub`) and Yutaro Yamaguchi (GitHub `yuta-rooo`), students at Hiroshima University.

This repository holds the submission deck and the evidence of our qBraid runs. The full code is in our private repository `makshub/qbraid-qml-admet-tdc` and is available to the judges on request.

## Deck

- `deck/NeuroQuantum_deck.pdf` (8 slides)
- `deck/NeuroQuantum_deck.pptx` (editable)

## What we claim

A quantum kernel is allowed into ADMET prediction only where a strict rule, written before the run, says it beats the best classical-only arm by more than that arm's standard deviation. Controls: a twin without entanglement, random features, a parameter-matched network and shuffled labels.

- The test can see a quantum signal. With labels that carry a share alpha of quantum-readable structure, strict wins out of 20 cells at alpha 0.1, 0.2, 0.3, 0.35, 0.4, 0.45, 0.5, 0.6 are 1, 3, 8, 12, 16, 19, 20, 20. At alpha 0 (no signal) there are 0 wins in 100 cells (95% upper bound 3.7%). A twin of the generating circuit without entanglement wins 0 of 260 cells. Minimum detectable share at 80% power: 0.4.
- It runs on a real quantum processor. IQM Garnet, 70 real molecules, 105 packed circuits: quantum kernel AUC 0.814 against 0.587 for the best classical arm, shuffled labels 0.492, kernel Spearman against the exact kernel 0.895. Rule written before the run: PASS.
- Hardware matches the free qBraid simulator on the same 66 rows: exact kernel 0.905, free simulator 0.844, IQM Garnet 0.835, best classical 0.610.
- On real ADMET labels we find no strict quantum win today: 0 of 65 cells (13 endpoints, 5 data sizes), 0 of 50 with a 96-circuit search, and 0 of 60 with a 224-circuit search on six endpoints. We claim a test, a detection threshold and a hardware path, not an advantage on ADMET labels.

## Our two frameworks

### QBDR: Breadth, Depth, Refine (find what is worth keeping)

In simple words: a quantum model that looks good after trying many circuits may just be lucky. QBDR makes sure we look everywhere before we say yes or no.

- **Breadth.** A wide first look: many endpoints, data sizes and circuits, always judged by the same strict rule. We ran 13 real endpoints at 5 data sizes, and a positive control where we build labels with a known share of quantum signal (alpha 1.0 down to 0.05).
- **Depth.** Zoom in where something happens: signal share 0.25 to 0.45, very small data sizes (5% and 10% of the rows), and a signal made by a circuit outside the search grid.
- **Refine.** Harder tests of what survived: larger searches (96 and 224 circuits), stronger classical opponents (stacks, parameter-matched networks), more seeds.

Why it matters: in drug discovery a false "quantum wins" costs real money, because a molecule is chosen for synthesis on the strength of it. QBDR gives a result we can defend, including the result "no win here".

### QCAL: Quantum Calibration (can we trust the result?)

QCAL runs after QBDR and has three steps.

**Step 1, validate: are the results really quantum?** Four tests. Not all are needed every time.

| Test | Question | What we measured |
|---|---|---|
| a | Does the gain disappear when entanglement is removed? | A twin of the generating circuit without entanglement wins 0 of 260 cells while the entangled search wins up to 20 of 20 |
| b | Does it beat the strongest classical arm on the same inputs? | Strict wins 20 of 20 at alpha 0.5, 0 of 100 at alpha 0 |
| c | Does the kernel geometry predict the gain? | Geometry test above its null on 5 of 5 endpoints with built signal (alpha 0.5 and 1.0), and on 0 of 13 real endpoints (idea from Huang et al. 2021) |
| d | Does the hardware reproduce the simulator? | Garnet AUC 0.835 against 0.844 on the free simulator, same 66 rows |

**Step 2, measure confidence: are the results correct, and does the model know how sure it is?** After one probability step fitted on validation data only, we score each model with ECE (stated confidence against how often it is right), Brier score and log loss. With built signal at alpha 0.5 the quantum arm beats the best classical arm on the Brier score in 20 of 20 cells and on log loss in 19 of 20, but wins ECE in 0 of 20. A model can win on accuracy and still be no better at knowing when it is wrong. That is the gap step 2 exists to catch. At alpha 0.3 the Brier wins fall to 9 of 20, and on real labels there are 0 wins in 80 cells.

**Step 3, adjust and improve (built, first results):** adjustments are fitted on one half of the held-out rows of each unit and every number is measured on the other half; the official test sets are never used. We compared a Platt step on validation data, a Platt step on the adjustment half, one temperature, isotonic regression, a blend with the best classical arm, and one adjuster picked by cross-fitting; the rule and six predictions were written before the run. At share 0.5 the Brier wins stay (9 and 8 of 10 cells in two seed sets) but the calibration gap to the best classical arm is not closed: the ECE gap ranges from +0.018 (isotonic) to +0.075 (temperature) against our 0.02 line, isotonic closes 4 of 10 cells in each seed set and the adjuster picked by the rule closes 1 and 0. No cell closes on real labels (0 of 20) or on shuffled labels (0 of 20). So far step 3 does not repair the gap. That is a useful result: it rules out four standard fixes with controls and shows the gap is not simply a fitting problem of these adjusters. Of the six predictions, three were met (P3, P5, P6) and three missed (P1, P2, P4); the misses are all on calibration.

**Roadmap, stage 2: a better adjuster. How we will do it.** (1) Cross-fit on all held-out rows instead of one fixed half, so every row is used for fitting and for scoring and the adjusters, isotonic in particular, get more data. (2) Rank the adjusters by one rule fixed before the run, with predictions written first, as in this run. Isotonic is the lead we saw, so it is re-tested on fresh seeds and not claimed. (3) Report ECE with intervals and give every classical arm exactly the same adjustment, so the reference is not the lowest of nine arms, which is biased low. (4) Keep the controls: real labels and shuffled labels must still close 0 cells. (5) Use the sealed test once, at the end, after the adjuster is fixed.

#### Why QCAL matters for drug discovery

1. **A prediction is a bet with a price.** Most candidates that enter clinical trials fail (about 90%, Sun et al. 2022), and the capitalised cost of one new approved drug is about $2.56 billion (DiMasi et al. 2016). An ADMET model decides which molecules are made and tested. A model that is wrong and sure of itself spends that budget on the wrong molecules.
2. **Accurate is not the same as well calibrated.** Guo et al. (2017) showed that modern neural networks can be accurate and still poorly calibrated: their stated confidence does not match how often they are right. QCAL step 2 checks this for quantum models before anyone relies on the confidence number.
3. **"Quantum" has to be shown, not stated.** Huang et al. (2021) show that whether a quantum kernel can help depends on the data, and recommend comparing against a suite of optimised classical models. QCAL step 1 turns that advice into four tests with numbers, so a lab learns per endpoint whether a quantum kernel adds anything before any quantum budget is spent.
4. **It makes a negative result useful.** On real TDC ADMET labels (Huang et al. 2021, Therapeutics Data Commons) tests b and c say "not yet", and the detection curve says how much quantum-readable signal would be needed to see a win (share 0.4).

Limits we state: the unentangled twin is the generating circuit without entanglement, not an ablation of the circuit the search chose. The 5% false-alarm and 80% power conventions are ours and are not yet sourced. Step 3 uses held-out rows that steps 1 and 2 scored but did not fit, so it is not a sealed test, and its reference is the lowest ECE among 9 classical arms, which is biased low.

## References (certified by both team members; DOI links in the list)

- Sun, D., Gao, W., Hu, H., & Zhou, S. (2022). Why 90% of clinical drug development fails and how to improve it? Acta Pharmaceutica Sinica B, 12(7), 3049-3062. https://doi.org/10.1016/j.apsb.2022.02.002
- DiMasi, J. A., Grabowski, H. G., & Hansen, R. W. (2016). Innovation in the pharmaceutical industry: New estimates of R&D costs. Journal of Health Economics, 47, 20-33. https://doi.org/10.1016/j.jhealeco.2016.01.012
- Guo, C., Pleiss, G., Sun, Y., & Weinberger, K. Q. (2017). On calibration of modern neural networks. Proceedings of the 34th International Conference on Machine Learning, PMLR 70, 1321-1330. arXiv:1706.04599
- Havlíček, V., Córcoles, A. D., Temme, K., Harrow, A. W., Kandala, A., Chow, J. M., & Gambetta, J. M. (2019). Supervised learning with quantum-enhanced feature spaces. Nature, 567(7747), 209-212. https://doi.org/10.1038/s41586-019-0980-2
- Huang, H.-Y., Broughton, M., Mohseni, M., Babbush, R., Boixo, S., Neven, H., & McClean, J. R. (2021). Power of data in quantum machine learning. Nature Communications, 12(1), 2631. https://doi.org/10.1038/s41467-021-22539-9
- Huang, K., Fu, T., Gao, W., Zhao, Y., Roohani, Y., Leskovec, J., Coley, C. W., Xiao, C., Sun, J., & Zitnik, M. (2021). Therapeutics Data Commons: Machine learning datasets and tasks for drug discovery and development. arXiv:2102.09548

## Evidence

- `evidence/qbraid_jobs.csv`: 363 unique qBraid job IDs (IQM Garnet 250, qBraid free simulator 110, IonQ Forte-1 3) with route, status, timestamps and credits charged.
- `evidence/qbraid_summary.txt`: totals by route.
- `evidence/hardware_verdicts.txt`: verdict lines of the hardware runs.
- `evidence/detection_power_curve.csv`: strict wins per arm and signal share, with Wilson intervals.
