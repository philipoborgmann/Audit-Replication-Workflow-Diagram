# Raster audit and replication workflow

[Editable draw.io file](Replication-workflow.drawio) · [Four linked maps (PDF)](Replication-workflow.pdf) · [Outputs and model calls (CSV)](Output-register.csv)

[![Overview of the Raster audit, manual review and four replication tests](.github/overview.png)](Replication-workflow.pdf)

**00** opens the three detailed maps. **A** traces the implemented Raster audit. **B** proposes how to confirm one replication target and verify data access. **C** connects the existing case preparation and reporting scripts to four proposed replication tests. The audit itself does not run the study code.

## How to read the grid

Each table or figure panel gets one row. A key numerical result reported only in the text can also get a row. In Map A’s illustrative example, `N01.method` means the estimator for Table 2, Panel A. Raster checks the paper’s quotation on the cited page, then compares the stated OLS rule with the corresponding code lines. Unstated rules and rejected quotations remain in `raster.csv` without a verdict. The independent search can add findings outside the grid to `claims.csv`.

Run the audit from the source project with `python3 start.py raster`. For case preparation, pass the recorded Raster run folder to `--von` or use `--von raster` for the latest run. The [register](Output-register.csv) distinguishes the project’s files from proposed review and test records.

## Method and sources

- **Grid.** Cummins, J. (2026). [*CodeBot: LLM-based comparison of statistical analyses in papers and their code*](https://github.com/JamieCummins/codebot/blob/main/CITATION.cff). The project adapts CodeBot’s analysis-by-dimension structure and defines six finance dimensions.
- **Evidence review.** Huber, C., Seidel, P. F. A., Seyfi, S., & Vihriälä, E. (2026). [*Code-Paper Consistency in Economics and Finance*](https://doi.org/10.2139/ssrn.7681378). Raster adapts the independent code description, challenge and adjudication procedure.
- **Implementation.** [FloJel/huber-claude](https://github.com/FloJel/huber-claude), supplied snapshot `9956c40`. See [`skripte/huber_raster.py`](https://github.com/FloJel/huber-claude/blob/9956c40edcfc09744152c79ee007cc5d99a36ad2/skripte/huber_raster.py#L2-L183), lines 2–19 for provenance, 29–41 for the dimensions and 82–183 for the audit. The `JFE_V172_11` case uses `RPostgres` for WRDS and `lmtest` with `sandwich` for inference. These packages are specific to that example.
- **Sample windows.** Muravyev, D. (2026). [*Does Empirical Finance Replicate?*](https://doi.org/10.2139/ssrn.7439099), Table 2. The proposed design crosses the original and later periods with original and corrected code.
