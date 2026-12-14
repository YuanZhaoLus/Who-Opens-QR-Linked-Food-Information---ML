# Who Opens QR-Linked Food Information? (version 2)

This CRISP-DM assignment asks three questions about the JRC online food-choice experiment: who tries a QR link at least once (reach), who opens links again after their first few exposures (return use), and whether the information behind a link changes how often it is opened (content). None of the outcomes measures physical scanning, reading, comprehension or purchasing.

## What to open

- **Colab:** upload `JRC_menu_analysis.ipynb` to Google Colab (File → Upload notebook), keep a CPU runtime and select Runtime → Run all (about 3–5 minutes). It is self-contained: it downloads the authors' original CSV and verifies its SHA-256 hash.
- **Notebook order (headings name the CRISP-DM phase):** §1–3 load, prepare and describe; §4 question 1 (who tries); §5 question 2 (who returns); §6 question 3 (content) and timing; §7 per-task check; §8 deployment. This is the same order as the talk.
- **Explained notebook:** `JRC_menu_analysis_explained.ipynb` runs the identical code, with a plain-language explanation before every code cell and a glossary.
- **Paper:** `JRC_IEEE_paper.pdf`. In Overleaf choose New Project → Upload Project and select `JRC_Overleaf_paper.zip`. The entry point is `main.tex`; compile with pdfLaTeX and BibTeX.
- **Talk:** `JRC_Assignment_Presentation.pptx`. Slides 1–11 form the ten-minute talk (title; experiment; preparation; reach vs use; question 1 set-up, answer and risk; question 2; question 3; takeaways; pilot). Every slide after the title shows a CRISP-DM tracker with the current phase highlighted. Hidden slides 12–19 are backups: a code map, three code slides, cleaning rules, the original single split, test diagnostics and the per-task model. Speaker notes contain timing, narration, transitions, code explanations with notebook sections, and Chinese rehearsal cues; `JRC_Presentation_Script.md` holds the same script as a standalone file.

## Data and reproducibility

The [JRC dataset](https://data.europa.eu/doi/10.2905/JRC.QRZ981R), [technical report](https://publications.jrc.ec.europa.eu/repository/handle/JRC134602) and [authors' processing code](https://osf.io/2pykm/) document the experiment and exclusions. The notebook needs only the [original semicolon CSV](https://osf.io/download/enw7a/) (`Dataset_DFI_n3835_long.csv`). If the download fails, upload that file in Colab as `/content/jrc_original.csv` and rerun. The date-corrected comma export (`..._date_correct.csv`) has shifted columns and damaged decimals and is rejected by the hash check.

## Main results

- 3,420 people after the consistency and duration checks; 41,040 eligible tasks; 63.01% of people tried a link, but only 23.67% of tasks had a click.
- First use: across 50 repeated cross-validation splits, age, gender and country reach a mean ROC-AUC of 0.515–0.524; adding pre-task product familiarity gives 0.539. On the original single split the random forest's test AUC is 0.564 (95% CI 0.52–0.61), a favourable split. A demographic targeting rule flags 100% of Spanish and 0% of German participants.
- Return use: openings in the first 4 eligible tasks predict any opening in tasks 5–12 with a mean AUC of 0.827 (demographics: 0.533).
- Content: within the same product, nutrition links have 1.61 times the odds of being opened compared with storage information (95% CI 1.42–1.83); the odds fall by about 4% per round.

## Changes from version 1

Repeated cross-validation and bootstrap intervals replace reliance on one split; a development-chosen threshold and a group error audit were added; product familiarity (asked before the tasks) was added as a feature; a return-use model and a within-product GEE analysis of information type were added; K-means segmentation and the randomization timing test were replaced by the return-use model and the per-round odds ratio. Version 1's held-out results are reproduced exactly inside the notebook.

## Output files

The final cell writes aggregate CSVs and PNGs to `/content/jrc_final_results/` and packages them in `JRC_assignment_results.zip` (a copy is supplied). No respondent-level records are included.
