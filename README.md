# Where does Bowling Green agree? Pol.is deliberation analysis

**Interactive dashboard:** https://talha-fakhar.github.io/bowling-green-polis-consensus/ (needs GitHub Pages enabled: Settings > Pages > Deploy from branch `main`, folder `/ (root)`).

**Course:** Term project, MIAGE 2IS, Université Toulouse Capitole
**Authors:** Talha Fakhar, QuynhAnh Hoang, Ayesha Muzammil

## What this project does

In February 2018, residents of Bowling Green and Warren County (Kentucky) took part in an online deliberation on Pol.is. They wrote short statements and voted agree, disagree or pass on each other's statements. The question asked was: *What do you believe should change in Bowling Green / Warren County in order to make it a better place to live, work and spend time?*

We analyse the votes to answer three questions:

1. Do residents split into clear camps, or do opinions form a spectrum?
2. Which statements unite the two opinion groups, and which divide them?
3. Which topics divide the groups most, and does similar wording mean similar votes?

## Main results

| Item | Value |
|---|---|
| Participants / statements / votes | 2,031 / 896 (607 approved) / 225,524 unique votes |
| Vote split | 49% agree, 17% disagree, 34% pass |
| People used for the opinion map | 1,385 (at least 20 votes): group 0 = 678, group 1 = 707 |
| Opinion map | One continuous spectrum with two sides, not two isolated clusters (first axis explains 11.5% of variation) |
| Consensus statements (both groups at least 60% agree) | 43 of 607 |
| Polarizing statements (groups differ by at least 50 points) | 34 of 607 |
| Example | "Bowling Green needs a fairness ordinance": 86% agree in group 0, 11% in group 1 |
| Topics | Widest gap: Fairness & diversity (34 points). Narrowest: Internet & utilities (10 points) |
| Text vs votes | Similar wording only weakly predicts similar votes (Spearman about 0.05) |

## Files

| Path | What it is |
|---|---|
| `notebook/01_bowling_green_first_look.ipynb` | The final notebook (13 sections, already executed): loading, cleaning, EDA, vote matrix, opinion map (PCA), groups, consensus and polarization, text vs votes, key findings, limitations |
| `dashboard/dashboard.html` | Standalone interactive dashboard (5 tabs). Download it and open it in any browser, no internet or Python needed. The notebook also regenerates it (section 11) |
| `poster/poster_v3_light.pdf` and `.png` | Final poster, A2 portrait |
| `docs/process_diagram.png` | Diagram of how the data was generated (organizer, participants, moderators) |

The 5 CSV files are not included: download them from the Pol.is open data repository (link below) and put them in a folder named `bowling-green-2018` next to the notebook, or let the notebook download them.

## How to run the notebook

**In Google Colab (recommended)**

1. Put the 5 CSV files (`comments.csv`, `votes.csv`, `participants-votes.csv`, `summary.csv`, `stats-history.csv`) in the same Drive folder as the notebook (`Colab Notebooks`), or do nothing: the notebook downloads them from the shared Drive links if it cannot find them.
2. Open the notebook and choose *Runtime > Run all*. Accept the Google Drive access prompt.

**Locally**

1. Python 3.10 or newer, then: `pip install pandas numpy scipy scikit-learn matplotlib plotly jupyter`
2. Put the 5 CSV files in a folder named `bowling-green-2018` next to the notebook (inside `notebook/`).
3. `jupyter notebook 01_bowling_green_first_look.ipynb` and run all cells. The notebook writes `dashboard.html` and a `clean/` folder with the cleaned tables.

## Method in short

- **Standardising:** snake_case column names, one name per concept (`participant_id`, `statement_id`), UTC datetimes.
- **Cleaning:** keep each person's latest vote per statement (226,148 rows become 225,524), keep approved statements only, keep people with at least 20 votes for the map.
- **Opinion map:** centre every statement, fill blanks with 0, then PCA. Centring matters: without it the first axis just measures how many votes a person cast. k-means is used only as a check against the Pol.is groups (adjusted Rand index 0.65).
- **Groups:** the two Pol.is groups come from the dataset; we compare their agree, disagree and pass rates (rates, not counts, because older statements collected more votes).
- **Consensus and polarization:** agree rate is agree divided by all votes, passes included. Consensus: both groups at least 60%. Polarizing: gap of at least 50 points. These thresholds are our choice.
- **Themes:** 12 themes from hand-made keyword lists (about 80% of statements tagged).
- **Text vs votes:** TF-IDF cosine similarity of statement pairs compared with the similarity of their centred votes.

## Limitations

- We only worked on the dataset provided to us, and we have limited data: about 2,000 participants, one conversation, no outside data. Results describe these participants.
- The data is anonymous and has no demographics, so we cannot say who the groups are.
- Pol.is gives two groups here; a different number of groups would change some results.
- Themes come from keyword lists and are approximate. Consensus and polarization thresholds are our choice.

## Data source and licence

Pol.is open data, conversation `american-assembly.bowling-green`, The Computational Democracy Project, licence CC BY 4.0.

## References

1. Pol.is conversation (link given by the team): https://pol.is/9wtchdmmun
2. The Computational Democracy Project. *openData*, Pol.is open datasets (CC BY 4.0). https://github.com/compdemocracy/openData
3. The Computational Democracy Project. *Case study: Bowling Green / Warren County, Kentucky, 2018*. https://compdemocracy.org/Case-studies/2018-kentucky
4. Small, C., Bjorkegren, M., Erkkilä, T., Shaw, L., Megill, C. (2021). *Polis: Scaling Deliberation by Mapping High Dimensional Opinion Spaces*. Recerca, Revista de Pensament i Anàlisi, 26(2). https://www.e-revistes.uji.es/index.php/recerca/article/view/5516
5. Bowling Green Daily News. *Civic Assembly reveals consensus on many issues*. https://bgdailynews.com/?p=488516
6. Tow Center for Digital Journalism, Columbia Journalism Review. *Polarization and the public sphere: lessons from Bowling Green, Ohio County, Kentucky*. https://www.cjr.org/tow_center_reports/polarization-public-sphere-lessons-from-bowling-green-ohio-county-kentucky.php
7. Pol.is open-source software: https://github.com/compdemocracy/polis
8. Pedregosa, F. et al. (2011). *Scikit-learn: Machine Learning in Python*. Journal of Machine Learning Research, 12, 2825-2830 (PCA, k-means, TF-IDF).
