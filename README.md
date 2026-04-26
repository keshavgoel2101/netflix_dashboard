# Netflix Titles Dashboard (Tableau)

An interactive Tableau dashboard built on the Netflix titles dataset.

This project explores content distribution, release trends, ratings, and category patterns to provide insights into Netflix's catalog.

## Live Dashboard

View on Tableau Public: [Open Interactive Dashboard](https://public.tableau.com/app/profile/keshav.goyal6733/viz/netflix_dashboard_17771931678090/Netflix)

## Dashboard Preview

![Netflix Dashboard Overview](screenshots/overview.png)

## Project Structure

```text
netflix_dva_proj/
├── README.md
├── dashboard/
│   └── netflix_dashboard.twbx
├── dataset/
│   └── netflix_titles (1).csv
└── screenshots/
		└── overview.png
```

## Dataset

- **Source file:** `dataset/netflix_titles (1).csv`
- **Primary fields used:**
	- Type
	- Title
	- Country
	- Date added
	- Release year
	- Rating
	- Duration
	- Genres (`listed_in`)

## Key Analysis Areas

- Movies vs TV Shows distribution
- Release year trends
- Rating-wise content split
- Country and genre/category distribution
- Duration patterns across content types

## Tools Used

- Tableau (dashboard design and interactive visual analytics)
- CSV dataset as source data

## How to Open Locally

1. Install Tableau Desktop (or Tableau Public Desktop).
2. Open `dashboard/netflix_dashboard.twbx`.
3. If prompted, reconnect the data source to `dataset/netflix_titles (1).csv`.
4. Explore the dashboard using filters and tooltips.

## Dashboard Highlights

- Interactive overview of Netflix catalog composition
- Quick filtering by type, rating, and release trends
- Visual breakdowns for country and category insights
- Clean dashboard layout for easy exploration

## Author

Created by Keshav Goyal.
