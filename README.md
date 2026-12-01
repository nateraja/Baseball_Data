# Hall of Fame Predictor

**Can a player's career statistics predict whether they'll make the Baseball Hall of Fame?** This project builds and tests machine learning models on 150 years of MLB data to find out, then uses them to rank the active players most likely to reach Cooperstown.

**[View the interactive dashboard →](https://nateraja.github.io/Baseball_Data/)** · [Decision map](https://nateraja.github.io/Baseball_Data/Hall_of_Fame_Decision_Tree.html) · [Notebook](Hall_of_Fame.ipynb)

[![Hall of Fame Predictor dashboard](images/dashboard.png)](https://nateraja.github.io/Baseball_Data/)

## Key results

- **53 of 54 Hall of Famers identified** among players who retired 1986–2010, none of whom the models saw during training (35 of 35 hitters, 18 of 19 pitchers).
- **Every recent inductee ranked as likely.** All 14 players who retired after 2010 and have since been inducted (Jeter, Rivera, Ichiro, Ortiz, Beltré, and others) scored 94% or higher.
- **What gets players in:** long, productive careers plus recognition. RBI, All-Star selections and wins carry the most weight. Reaching 300 wins or 3,000 hits is close to a guaranteed ticket in.
- **Simple matched complex.** Gradient boosting was not meaningfully more accurate than logistic regression (ranking quality of 0.91–0.92 for both), so the more explainable model was kept.
- **24 strong future candidates,** led by Albert Pujols, Miguel Cabrera, Mike Trout, Clayton Kershaw, Justin Verlander and Max Scherzer.

## Approach

| Step | What it does |
|---|---|
| 1. Setup | Isolated Python environment with pinned packages |
| 2. Career table | Combines season-by-season batting, pitching, awards and All-Star data into one row per player |
| 3. Eligible players | Keeps only players who could have been voted in (10+ seasons, retired 5+ years): 3,666 players, 278 inducted |
| 4. Exploration | Compares Hall of Famers with everyone else: medians, correlations, career milestones, charts |
| 5–6. Models | Separate logistic regression models for hitters and pitchers, trained on players who retired by 1985 and tested on 1986–2010 |
| 7. Comparison | Gradient boosting vs. logistic regression on the same test players |
| 8. Predictions | Scores active and not-yet-eligible players |

Key decisions behind the model:
- **Removed outcomes not decided by stats.** Negro League players (incomplete records) and players kept out for PEDs or banned from baseball were excluded, so the model doesn't learn that great numbers lead to "not inducted."
- **Tested on a later generation.** A time-based split (train on older players, test on newer ones) mirrors real use better than a random split. Players who retired after 2010 were held out because their outcomes aren't final.
- **Measured for a rare outcome.** Only about 8% of eligible players are inducted, so models were judged on recall, precision and PR-AUC, not accuracy.
- **Tuned the cutoff.** Raising the "yes" threshold from 50% to 80% cut false alarms from 64 to 28 for hitters and from 23 to 13 for pitchers, without missing any extra Hall of Famers.

The [decision map](https://nateraja.github.io/Baseball_Data/Hall_of_Fame_Decision_Tree.html) shows every decision, the alternatives rejected, and rules of thumb for similar projects.

## Limitations

- The models can't see off-field factors such as PEDs, gambling, scandals or reputation.
- Closers, defense-first players and two-way players like Shohei Ohtani are poorly captured by career-total stats.
- Active players are scored on their careers so far, as if they retired today.
- Committees still elect players decades after retirement, so "not inducted" isn't always final.

## Run it yourself

Requires Python 3.11.

```bash
git clone https://github.com/nateraja/Baseball_Data.git
cd Baseball_Data
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Open `Hall_of_Fame.ipynb` in Jupyter or VS Code, select the `venv` kernel, and run all cells. The data is included in the `data/` folder.

## Repository contents

| Path | Description |
|---|---|
| `Hall_of_Fame.ipynb` | Full analysis, with a plain-language explanation after every step |
| `Hall_of_Fame_Dashboard.html` | Interactive results dashboard (published with GitHub Pages) |
| `Hall_of_Fame_Decision_Tree.html` | Visual map of the project's decisions, reusable as a guide |
| `index.html` | Site home page; redirects to the dashboard |
| `data/` | The seven Lahman Baseball Database tables the notebook uses |
| `images/` | Screenshots and the link-preview image |

## Data and license

Data comes from the [Lahman Baseball Database](https://sabr.org/lahman-database/) (1871–2025), copyright 1996–2025 by SABR via generous donation from Sean Lahman, and licensed under [CC BY-SA 3.0](http://creativecommons.org/licenses/by-sa/3.0/). See [`data/README.md`](data/README.md).

The project's code is released under the [MIT License](LICENSE).

**Tools:** Python, pandas, scikit-learn, matplotlib, Jupyter, GitHub Pages
