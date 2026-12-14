# MLB Free Agent Optimizer

Models how a hitter's performance would change with a different team and ballpark, as a way to judge free-agent fits. Built on [Statcast](https://baseballsavant.mlb.com/) quality-of-contact data and the [SABR Lahman Baseball Database](https://sabr.org/lahman-database/).

## Status

The data pipeline is done for hitters, 2020–2025. Projections, park adjustments and the free-agent tool are next.

## Setup

```bash
python3.11 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python -m ipykernel install --user --name mlb-fa
```

## Pipeline

Run the notebooks in `notebooks/` in order:

| Notebook | Does | Writes |
| --- | --- | --- |
| `01_lahman_sql_setup` | Loads Lahman CSVs into SQLite | `data/processed/db/lahman.db` |
| `02_statcast_hitting_ingest` | Downloads Statcast exit-velocity and barrel leaderboards (via pybaseball) | `data/processed/features/statcast_hitting_2020_2025.csv` |
| `03_lahman_hitter_seasons` | Builds one row per player-season with AVG/OBP/SLG/OPS and rates | `data/processed/features/lahman_hitting_2020_2025.csv` |
| `04_merge_hitting_stats` | Joins Statcast to Lahman by player and season, using the Chadwick register for IDs | `data/processed/features/merged_hitting_2020_2025.parquet`, `data/processed/db/merged.db` |
| `05_hitter_leaderboard` | Leaderboard exploration (in progress) | — |

Load the merged table from Python with:

```python
from front_office.data_access import load_hitting_table
hitting = load_hitting_table()
```

## Data notes

- Lahman data is the 2025 release (1871–2025). Byte-order marks were stripped from the CSVs.
- The Statcast leaderboard only includes hitters with enough batted balls, about 250 per season, so the merged table covers regulars, not every player.
- Lahman salary data ends in 2016, so contract data has to come from elsewhere.
