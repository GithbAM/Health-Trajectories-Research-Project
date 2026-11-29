# Health shocks after 50: employment trajectories, social inequalities and data-collection bias

**English** · [Français](README.fr.md)

What happens to people's jobs when a serious health problem strikes late in their working life? Who leaves work, how fast and by which route, and would an online survey get the answer right? P1 studies these questions with the Survey of Health, Ageing and Retirement in Europe (SHARE, release 9.0.0) in six countries: France, Germany, Sweden, Italy, Spain and the Netherlands.

This repository, for now, only holds short result notes, but the analysis plan and the code will be added. It contains **no data**: SHARE microdata are available free of charge to registered users for scientific purposes ([share-eric.eu](https://share-eric.eu)) and may not be redistributed. This is a personal project in applied statistics, independent of SHARE-ERIC.

## Questions

| | Question | Module |
|---|---|---|
| Q1 | Would an online survey on this topic be biased, and does weighting correct the bias? | M1 |
| Q2 | Which health profiles at the shock, and which employment trajectories after it? | M2A, M2B |
| Q3 | How fast, and by which route (sickness or disability, unemployment, retirement, death), do people leave work? | M3R, M3P |
| Q4 | What is the causal effect of the shock on employment, and for whom is it largest? | M4 |
| Q6 | Among people hit by a shock, does staying in work protect their later health? | M6 |

Q5 (pension-age reforms, or arduous work as a pathway of the social gradient; module M5) is kept as a fallback for M6.

Two designs, whose agreement is a result in itself:

- **Prospective (P).** Regular waves 1, 2, 4, 5, 6, 8 and 9, about two years apart. Shock: first new diagnosis of heart attack, stroke, cancer or chronic lung disease between two waves, among people aged 50 to 62 in work at the previous wave.
- **Retrospective (R).** SHARELIFE life histories (waves 3 and 7) and the Job Episodes Panel, one status per year. Shock: earliest period of ill health or disability lasting at least a year and starting between ages 40 and 60, among people in work the year before.

## Modules and status

As of November 2026.

| Module | Methods | Status |
|---|---|---|
| M0 | Pipeline (`targets`, `renv`, Quarto); structure inventory of release 9.0.0, names and labels only | done |
| M1 | Weighting a sample of internet users: raking, propensity pseudo-weights, doubly robust, MRP; simulation study (ADEMP); MUBP indices for non-ignorable selection | first pass (20 replications); final pass to come |
| M2A | Latent class analysis of health at the shock; two-step and BCH corrections | done |
| M2B | Sequence analysis: OMspell distance, weighted PAM, multichannel typology, bootstrap stability, discrepancy analysis, multinomial logit | done |
| M3R, M3P | Competing risks: cumulative incidence, cause-specific and subdistribution hazards; discrete time with interval censoring | to do |
| M4 | Staggered difference-in-differences (Callaway–Sant'Anna, Sun–Abraham, imputation), HonestDiD, E-values | to do |
| M6 | Time-varying confounding: marginal structural model (IPTW) and parametric g-formula, validated on simulated data first | to do |
| VR | Validation of retrospective recall: regular waves against SHARELIFE | to do |

## Results so far

Each note has two pages: results for a non-statistical reader, then a methodological appendix.

| Module | Note | French | English |
|---|---|---|---|
| M1 | Weighting an online survey of people aged 50 and over | [PDF](notes/note_m1.pdf) | [PDF](notes/note_m1_en.pdf) |
| M2A | The impact of a serious diagnosis on workers aged 50–62 | [PDF](notes/note_m2a.pdf) | [PDF](notes/note_m2a_en.pdf) |
| M2B | Employment trajectories after a lasting health problem | [PDF](notes/note_m2b.pdf) | [PDF](notes/note_m2b_en.pdf) |

- **M1.** Weighting internet users' answers by age, sex, education and country halves the error on the employment rate but barely corrects activity limitation; adding self-rated health brings the latter within 1.5 points. Employment remains overestimated by about 5 points whatever the method. First pass: the figures still to be updated are in red in the note.
- **M2A.** After a serious diagnosis, two profiles: limited impact (62%) and severe impact (38%). They separate severity, not diagnoses; people with higher education have odds of the severe profile about four times lower.
- **M2B.** Four trajectories: staying in salaried employment (32%), rapid retirement (26%), self-employed (10%) and exit to sickness or disability (32%, a mixed group partly made of short follow-ups). Age at onset sets them apart most.

<!--  ## Pre-registration

The analysis plan (PDF, in French) was written before any access to the data: [`plan/`](plan/).

| Version | Date | Main changes |
|---|---|---|
| 1.0 | 27 September 2026 | initial plan |
| 1.1 | 9 October 2026 | corrected stepwise approach for latent classes, decision rules grouped, statement of prior knowledge |
| Addendum A1 | 15 October 2026 | Q6 and module M6 (g-methods), validated by simulation |
| 1.2 | October 2026 | shock definitions after counts, M2A results, M2B specification completed; Zenodo instead of OSF |

- Version 1.2 is frozen by the Git tag `plan-v1.2`, set before any employment outcome was read, and archived on Zenodo (DOI: **[to add]**): unlike commit dates, the archive date cannot be changed.
- M1 (first two quantities), M2A and the shock counts were run before the freeze, as version 1.1 allowed. Every contact with the data before the freeze is listed in the access log attached to the tag.
- Outcome analyses are locked in the code: `m2b_sequences.qmd` stops before opening the Job Episodes Panel as long as `plan_gele` is `FALSE`.
- Any later deviation is declared and labelled exploratory, such as the censoring diagnostic in M2B.

## Repository structure

```text
.
├── README.md, README.fr.md
├── _targets.R                  pipeline (M0: structure inventory)
├── _quarto.yml                 reports run from the project root
├── cartographie_share.qmd      plan objects mapped to SHARE variables
├── m1_benchmark.qmd            M1
├── m2a_comptages.qmd           M2A: shock counts
├── m2a_classes.qmd             M2A: latent classes
├── m2b_comptages.qmd           M2B: retrospective shock counts
├── m2b_sequences.qmd           M2B: sequence analysis (locked until the plan freeze)
├── R/                          paths, inventory, mapping; only lecture_valeurs.R reads values
├── config/cartographie.csv     plan objects × SHARE modules × waves × search patterns
├── reports/00_inventaire.qmd   inventory report
├── plan/                       analysis plan and addendum (PDF, in French)
├── notes/                      two-page notes: LaTeX sources, PDFs (FR, EN), figure scripts
├── docs/
│   ├── securite_donnees.md         SHARE Conditions of Use turned into concrete rules
│   └── journal_acces_donnees.md    prior knowledge of the data
├── scripts/
│   ├── installer_dependances_systeme.sh
│   ├── initialiser_projet.R
│   ├── premiers_controles.R        first counts and coverage checks
│   └── git-hooks/pre-commit        blocks data, derived files, large files, identifiers
└── tests/test_inventaire.R     test on dummy files
```

Generated and ignored by Git: `renv/library/`, `_targets/`, `output/`, `reports/*.html`. Individual derived files (`Data/derives/`) never leave the encrypted storage.

## Reproducing the analyses

Requirements: Linux (developed on Ubuntu 26.04), R 4.5 or later, Quarto CLI, a SHARE user account.

1. **Data.** Download release 9.0.0 (waves 1 to 9 in Stata format, Job Episodes Panel, all-waves coverage, longitudinal weights) to encrypted storage. Keep the working copy of this repository there too, since individual derived files are written inside it. Set `P1_SHARE_DIR=/path/to/share-data` in `~/.Renviron`, outside the repository, then restart R.
2. **System and R.** Read, then run `bash scripts/installer_dependances_systeme.sh`; then `Rscript scripts/initialiser_projet.R` (`renv` library, binary packages where available).
3. **Git hook.** `git config core.hooksPath scripts/git-hooks`.
4. **Check.** `Rscript tests/test_inventaire.R` must print `OK`.
5. **Inventory (M0).** In R, at the project root: `targets::tar_make()`. It reads names, labels and value labels, never individual values. Then `Rscript scripts/premiers_controles.R` for the first counts.
6. **Modules.** From the project root, in this order: `cartographie_share.qmd`, `m1_benchmark.qmd`, `m2a_comptages.qmd`, `m2a_classes.qmd`, `m2b_comptages.qmd`, `m2b_sequences.qmd`, each with `quarto render <file>`. Seed and parameters sit at the top of each file; aggregated tables go to `output/`.
7. **Notes.** In `notes/`, for example `python fig_m1_restitution.py ../output fig_m1_restitution_en.pdf en`, then `pdflatex note_m1_en.tex` twice.

Binary R packages come from Posit Package Manager (`manylinux_2_28`); without it, `renv` compiles from source, which works but is slow on a small laptop. The Job Episodes Panel is the largest file: it is read with `col_select` and restricted to the six countries.

## Data protection

- SHARE files and individual derived files stay on encrypted storage: never in Git, never sent to a cloud service or an AI tool.
- Only aggregated tables leave it: counts of 1 to 9 suppressed, other counts rounded to 5, so that no small cell can be recovered by difference. The figures in the notes are drawn from these tables.
- Every contact with the data is logged in `output/journal_acces.csv`.
- No attempt at re-identification. No data row, and no `head()`, `str()` or `View()` output on real data, is ever shared.
- The pre-commit hook blocks data files, derived files, large files and SHARE identifiers. RStudio never saves the workspace to `.RData`, and cloud code completion is switched off.

**AI assistance.** Parts of the code and of the notes were drafted with an AI assistant (Claude, Anthropic). It only ever received code, error messages without individual values, variable names and labels, and aggregated tables without small cells.

## Data citation

This project uses data from SHARE Waves 1, 2, 3, 4, 5, 6, 7, 8 and 9 (DOIs: 10.6103/SHARE.w1.900, 10.6103/SHARE.w2.900, 10.6103/SHARE.w3.900, 10.6103/SHARE.w4.900, 10.6103/SHARE.w5.900, 10.6103/SHARE.w6.900, 10.6103/SHARE.w7.900, 10.6103/SHARE.w8.900, 10.6103/SHARE.w9.900) and from the generated Job Episodes Panel (DOI: 10.6103/SHARE.jep.900); see Börsch-Supan et al. (2013) for methodological details. All SHARE datasets used, with their DOIs: [`docs/securite_donnees.md`](docs/securite_donnees.md).

**[To paste: official SHARE funding acknowledgement, release 9.0.0, from share-eric.eu/data/data-access/citation-requirements.]**

Methodological references: Börsch-Supan et al. (2013), *International Journal of Epidemiology*, 42(4); Bergmann et al. (2025), SHARE Working Paper 104-2025; Brugiavini et al. (2019), SHARE Working Paper 36-2019 (Job Episodes Panel).

## Citing this repository

Alberi, M. (2026). *Health shocks after 50 (SHARE): analysis plan and code*, version `plan-v1.2`. Zenodo. DOI: **[to add]**.

## Licence

**[To choose: for example MIT for the code and CC BY 4.0 for the notes.]** SHARE data are not covered: their use is governed by the SHARE Conditions of Use.

Author: Markus Alberi.
