# Chess Analytics  

A Python application for analyzing Lichess game metadata, written as part of a course assignment for the F21SC - Industrial Programming course. The application processes PGN files and provides command line tools and graphical tools to explore openings, player progress, and player similarities.  

## Features

- Import one or more `.pgn` or `.pgn.zst` files, or a folder containing them, into a SQLite database.
- Keep bullet, blitz, and rapid games and prepare the ratings, opening names, and timestamps used by the analyses.
- Show opening popularity as a chart, with optional time-control and rating filters.
- List the ten most improved players for a selected time control.
- Find similar players by time-format preferences or favourite openings played as Black.
- Use the graphical interface to import data and run analyses in one session.

## Requirements

- Python 3.10 or newer.
- The Python packages listed in `requirements.txt`.
- Tk support in the Python installation to use the graphical interface.

Install the packages from the project folder, where `requirements.txt` is located:

```bash
python -m pip install -r requirements.txt
```  

## Start the graphical interface

Run the program without command-line options:

```bash
python cw2.py
```  

Use the **Import** tab to select PGN data and an output database, or open an existing SQLite database. Then use the analysis tabs to explore openings, player progress, or similar players.

## Command-line examples

### Import PGN data

```bash
python cw2.py --raw-data datasets/synthetic_demo.pgn.zst --outfile games.sqlite
```

You can provide multiple PGN files or folders after `--raw-data`.

### Opening popularity

```bash
python cw2.py --datafile datasets/synthetic_demo.sqlite --popular-openings
```

Limit the analysis to a time control and rating range:

```bash
python cw2.py --datafile datasets/synthetic_demo.sqlite --popular-openings --time-control blitz --min-rating 1500 --max-rating 2200
```

Save the chart to a PNG instead of opening a chart window:

```bash
python cw2.py --datafile datasets/synthetic_demo.sqlite --popular-openings --save-chart openings.png
```

### Most improved players

```bash
python cw2.py --datafile datasets/synthetic_demo.sqlite --top10 --time-control blitz
```

### Similar players

Compare time-format preferences:

```bash
python cw2.py --datafile datasets/synthetic_demo.sqlite --players-similar-to "Ada" --time-formats
```

Compare favourite openings played as Black:

```bash
python cw2.py --datafile datasets/synthetic_demo.sqlite --players-similar-to "Ada" --black-openings
```

## Notes

- Time controls are classified as bullet, blitz, or rapid. Other time controls are excluded from the imported analysis database.
- Opening popularity includes openings used in at least 1% of the games matching the selected filters.
- The `--help` option lists the available command-line options:

```bash
python cw2.py --help
```