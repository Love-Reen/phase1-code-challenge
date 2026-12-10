# FIFA 19 Player Data: pandas, Visualisation and Python Data Structures

![Top 5 nationalities](images/top5_countries.png)

A timed data-science assessment (Moringa School, Phase 1) using the [FIFA 19 player dataset](https://www.kaggle.com/karangadiya/fifa19) of 18,207 players.

## What it covers

| Part | Task | Result |
|---|---|---|
| pandas | Load data, convert release clauses from € to \$ (×1.2), drop missing values | 16,643 players with a release clause |
| pandas | Top 10 nationalities | England, Germany, Spain, France, Argentina, Brazil, Italy, Colombia, Japan, Netherlands |
| Visualisation | Bar chart of the top 5 nationalities (above) | England leads with 1,475 players |
| Visualisation | Scatter plot of standing vs sliding tackle ratings | Very strongly related (r ≈ 0.97) |
| Statistics | Mean and median player age | 25.2 and 25 |
| Statistics | Oldest Argentine player | C. Muñoz, 41 |
| Python | List and tuple comprehensions over a nested dict; `get_players_on_team()` function | e.g. Manchester United → Cristiano Ronaldo, De Gea |

![Tackles](images/tackles.png)

## Run it

```bash
pip install pandas matplotlib
jupyter notebook p1_code_challenge.ipynb
```
