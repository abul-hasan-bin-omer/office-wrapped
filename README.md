# Tectoro Wrapped **[View the live story](https://abul-hasan-bin-omer.github.io/office-wrapped/)**

A "Spotify Wrapped" style year-in-review for an office, shown as a scrolling story with charts.

> All names and numbers are fictional. AI was used to help write the code.

## What it shows
- Busiest month
- Top project by tickets closed
- Top five people by tickets closed
- Team titles such as "Bug Slayers" and "Deadline Ninjas"

## How it works
1. Python creates 1,500 sample tickets in SQLite.
2. SQL queries summarise them by month, project, person and team.
3. pandas and matplotlib turn the results into charts.
4. The script builds a single HTML story page.

## Tools
Python, SQL (SQLite), pandas, matplotlib, HTML/CSS

## Run it
    pip install pandas matplotlib
    python tectoro_wrapped.py

Then open index.html in a browser.
