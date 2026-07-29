# Hockey Team Performance & Betting Odds Analysis

**Jana Dolečková** · Data Analyst
- Completed this project as the final Python project for a Data Analyst/Data Scientist course, working through a set of pre-defined questions and tasks set by the course (scrape hockey league data, explore it, and design initial betting odds for a new online bookmaker)
- Directed the analysis and presentation through iterative prompt design, refining each round of output
- Reviewed, fact-checked, and interpreted every chart and finding before publishing

**Claude** (Anthropic AI assistant)
- Built the scraper and cleaning pipeline (Selenium, BeautifulSoup) and wrote the analysis code (pandas, matplotlib) through agentic coding, executing on prompted direction
- Designed and built the presentation deck, iterating across multiple rounds of feedback

## About the project

The final project of a Python data analysis course, built around a fixed set of course-defined questions rather than a self-chosen research topic. The assignment: scrape NHL team-season results (1990–2011) from [Scrape This Site](https://www.scrapethissite.com/pages/forms/) (a practice site for web-scraping exercises whose data mirrors real NHL history), explore it, and use the findings to propose baseline betting odds for a fictional new bookmaker — including a discussion of what a real business would still need before trusting these numbers. The four notebooks follow the course's assigned structure: scrape the raw HTML, parse it into clean tabular data, explore it, then answer the business-recommendation questions.

Several parts go beyond what was asked, though, following up on things the data raised — like the pre-2005 tie discovery and the Winnipeg Jets franchise mix-up — rather than stopping at the minimum. The presentation deck itself was also not a required deliverable — added on personal initiative.

➡️ **[Open the analysis notebooks](notebooks/)** (run in order, 00 → 04)
➡️ **[Open the presentation](presentation/PRESENTATION.md)** (readable on GitHub — [.pptx original](presentation/hockey_team_performance_analysis.pptx) also available)

## Key findings

1. **Detroit Red Wings were the era's most dominant team** — highest career win rate (~60%) across all 21 seasons in the dataset, and the most season titles (6).
2. **Goals ratio (goals scored ÷ goals conceded) is a meaningful predictor of win rate** — a clear positive relationship holds across the whole dataset (slope ≈ 0.48).
3. **That relationship shifted after the 2004/05 lockout.** Before 2005, NHL games could end in a tie — a result this dataset doesn't record as its own column — which pulled win rate down without hurting goals ratio the same way. Reconstructing implied ties from the data confirmed the pattern exactly: ties present at 6–13 per season through 2003, then exactly 0 from 2005 on, matching the real introduction of shootouts. For the same goals ratio, teams win about 5 points more often in the no-tie era.
4. **Win rate doesn't peak sharply — it plateaus across a broad 0.38–0.58 range**, suggesting overlapping "average" and "slightly above average" subgroups rather than one typical level of performance.
5. **A team's own season-to-season win rate is too erratic to extrapolate** — most teams swing 20+ points year to year, so a simple trend line would mostly fit noise. A related data-quality catch: "Winnipeg Jets" refers to two different real-world franchises 16 seasons apart in this dataset (the original Jets, relocated to become the Phoenix Coyotes in 1996, and the former Atlanta Thrashers, renamed the Winnipeg Jets in 2011) — a naive trend line would wrongly connect them.
6. **Teams were split into four betting "leagues" (A–D) by career win rate** (top 5% / next 25% / next 50% / bottom 20%), giving league-level fair odds from 1.56 (league A) to 3.33 (league D) — tightening to 1.54–2.70 when the pre-2005 tie era is excluded, since win rates cluster less once every team plays a full 82-game season.

## Data source

| Source | Used for |
|---|---|
| [Scrape This Site — Hockey Teams](https://www.scrapethissite.com/pages/forms/) | Team, season, wins, losses, OT losses, win %, goals for/against, 1990–2011 (35 teams, 582 team-season records; 2004 missing, consistent with the real lockout) |

## Note on methodology and limitations

This is season-level, team-aggregated data — not individual games. There's no matchup, venue, date, or score for any single game, so head-to-head records, home-ice advantage, and current form (e.g. a win streak) can't be computed, even though real bookmakers rely on them heavily. The bookmaker's margin is ignored by design — the odds here are "fair" odds, not what would actually be offered to customers. League assignment is based on a team's entire history, so a team can be labeled league A while currently playing like league D (see the notebook's "league performance over time" chart, where membership visibly shifts season to season). Pre-2005 tie clustering also means the quantile cutoffs used for league assignment don't land on the intended 5/25/50/20% split exactly (see notebook 04 for the full breakdown and the 2005-only comparison).

## Project structure

```
hockey-team-performance-analysis/
├── data/
│   ├── raw/               # scraped HTML pages (data/raw/*.html)
│   ├── interim/            # parsed, semi-structured data (hockey_teams.json)
│   └── processed/          # cleaned, analysis-ready data (hockey_teams.csv)
├── notebooks/
│   ├── 00_Intro.ipynb
│   ├── 01_DataDownload.ipynb
│   ├── 02_DataProcessing.ipynb
│   ├── 03_DataAnalysis.ipynb
│   └── 04_BusinessRecommendations.ipynb
├── presentation/
│   └── hockey_team_performance_analysis.pptx
├── drivers/                 # place a matching chromedriver.exe here to re-run 01_DataDownload
├── requirements.txt
└── README.md
```

## How to run

The data is already scraped and processed (`data/raw`, `data/interim`, `data/processed`), so notebooks 02–04 run directly against the files in this repo — no scraping needed to review the analysis.

**Setup:**

```bash
python -m venv venv
venv\Scripts\activate          # Windows — use "source venv/bin/activate" on macOS/Linux
pip install -r requirements.txt
```

Open the notebooks in Jupyter or VS Code, in order (00 → 04).

**Re-running the scraper (optional):** notebook `01_DataDownload` needs Selenium and a `chromedriver` binary matching your installed Chrome version, placed in `drivers/`. It's only needed to refresh the raw data — everything from `02_DataProcessing` onward works from the files already in `data/`.
