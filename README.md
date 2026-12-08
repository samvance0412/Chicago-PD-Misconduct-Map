# Chicago Police Data Map

An interactive map of Chicago police data, built with Python and [folium](https://python-visualization.github.io/folium/) as the final project for EECS 110: Introduction to Computer Programming at Northwestern (Winter 2019).

## How the project changed

The project started with **police misconduct allegations**: the Citizens Police Data Project database from the Invisible Institute, which the course used in class (the `data_allegation` table in `cpd.db`). The goal was a heatmap of where complaints against officers came from.

The allegation records had no coordinates, only partial addresses. The first draft tried to pull ZIP codes out of the address text and map by ZIP (see `drafts/draft_with_ta_feedback.py`). That didn't produce usable locations in the time available, so the submitted version maps the City of Chicago's **crime reports** instead, which come with latitude and longitude.

## What the final version does

`final_project.py`:

1. Downloads the City of Chicago "Crimes – One year prior to present" dataset from the city's open data portal.
2. Takes the first 100 reports that have coordinates (a cap suggested by the TA so the map stays readable and fast).
3. Draws a circle for each report, colored by offense type: narcotics, assault, battery, theft, burglary, robbery, criminal damage, or other.
4. Saves the map to `results/chicago_crime.html`, which opens in any browser.

## What's here

| File | What it is |
|---|---|
| `final_project.py` | The submitted map script |
| `get_file.py` | Small helper for building file paths |
| `drafts/draft_with_ta_feedback.py` | Earlier draft with the commented-out misconduct-allegation queries and the TA's written feedback |
| `Crimes_-_One_year_prior_to_present.csv.zip` | Snapshot of the crimes dataset downloaded in March 2019, kept because the live dataset only covers the past year |

## Running it

```bash
pip install folium
python final_project.py
```

Then open `results/chicago_crime.html`. The script pulls the live dataset, so today's map shows the past year, not 2019. The original map tiles (Stamen Toner) were retired in 2023, so the script now uses CartoDB Positron.
