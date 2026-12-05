# Haoyu Wang — Data Science Portfolio

Hi, I'm Haoyu Wang, a data-science student at the University of Macau (CISC7204 Data Science and Data Visualization). I enjoy turning a messy dataset into a clear, honest argument — where every claim maps to a number that a second person can regenerate.

## Technical skills
- **Languages & tools:** Python, pandas, NumPy, SciPy, statsmodels, Matplotlib, Seaborn, Jupyter, Git & GitHub.
- **Analysis:** data cleaning and provenance (checksums, sample-flow audits), descriptive statistics, ANOVA with effect sizes (η²), OLS regression with heteroskedasticity-robust (HC3) inference, interaction testing, residual diagnostics.
- **Visualization:** principled chart design following Alberto Cairo's truthful / functional / beautiful / insightful criteria — zero baselines, colour-blind-safe palettes, labelled sample sizes, and matching chart type to question type.
- **Reproducibility:** pinned dependencies, executed notebooks with outputs, evidence exports (CSV/JSON), and a script that regenerates every figure and number from raw data.

## Project showcase

### Movie runtime, genre and worldwide box office (1980–2020)

**Research question:** How do runtime and genre relate to worldwide box-office revenue, and does the runtime pattern depend on genre? (Association, not causation — 7,668 films.)

**What the visuals say:** Mean log10(gross) rises with runtime up to about 120–150 minutes, then flattens — 6.91 → 7.14 → 7.61 → 7.63. Both runtime (η² = 5.0%) and genre (η² = 10.5%) are statistically significant but modest; the large F values come from the large sample, not a large effect. After adjusting for budget the runtime effect shrinks but survives (R² = 0.452, n = 5,352). Two empty runtime×genre cells keep the interaction test exploratory.

![Mean box office by runtime bin](assets/runtime_means.png)
*Mean log10(worldwide gross) by runtime bin (n = 7,369). Bars start at zero; per-group n is labelled.*

![Sample counts by runtime × genre](assets/cell_counts.png)
*Heatmap of runtime×genre sample counts. Zero cells are shown as zero and never imputed — this is why the interaction test is exploratory.*

- **Repository:** [github.com/Wang725haoyu/data-science-project](https://github.com/Wang725haoyu/data-science-project)
- **Demo video (notebook run, ≤5 min):** [Google Drive](https://drive.google.com/file/d/1Kyr3VDPys--HZj6fsMpMrXvetNMhmqes/view?usp=drive_link)
- **Digital story video (≈13 min):** [Google Drive](https://drive.google.com/file/d/1wNdU5uz5W5X6FqbWkcNnX1iX7SUVbmzd/view?usp=sharing)
- **Project status:** Completed
- **My role (team project, Class E — Team 02):** Developer & Visual Analyst — I built and maintained the reproducible notebook, produced all four figures with honest visual design, and exported the evidence tables so every number is traceable.

## About this portfolio
Built with GitHub Pages for CISC7204. No passwords, API keys, personal data, or restricted datasets are exposed.
