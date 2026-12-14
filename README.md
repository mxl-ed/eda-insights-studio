# EDA Insights Studio

![EDA Insights Studio banner](assets/eda-insights-banner.svg)

An interactive, browser-based Exploratory Data Analysis workspace. Import a CSV and quickly inspect its structure, data quality, distributions, and relationships.

## Live application

Once GitHub Pages deployment completes, the application will be available at:

https://mxl-ed.github.io/eda-insights-studio/

## Features

- **CSV import:** choose a file or drag and drop it into the workspace (25 MB maximum).
- **Sample dataset:** load a built-in marketing performance dataset to explore the app immediately.
- **Dataset overview:** row and column counts, detected numeric/categorical columns, missing cells, and exact duplicate rows.
- **Data quality checks:** missing values, constant columns, potential numeric outliers using the 1.5×IQR rule, and duplicate records.
- **Column profiling:** inferred type, completeness, unique values, and numeric descriptive statistics.
- **Distribution explorer:** interactive histograms for numeric columns and frequency charts for categorical/date-like columns.
- **Relationship explorer:** scatter plots, box plots, and Pearson correlation for complete numeric pairs.
- **Data preview:** search records and page through the dataset.
- **Report export:** download a text report with dataset summary and column-level statistics.

## Run locally

No build step is required. Open `index.html` in a modern browser, or serve this directory with any static web server.

The app loads Papa Parse and Plotly.js from public CDNs, so an internet connection is needed for CSV parsing and interactive charts.

## Privacy

Dataset processing happens in the browser. The application does not upload your CSV to a backend or store it on a server. The selected data remains in the current browser session.

## Technical notes and limitations

- Static HTML, CSS, and vanilla JavaScript.
- Papa Parse handles CSV parsing; Plotly.js renders charts.
- Numeric columns are inferred when more than 85% of non-empty values parse as numbers.
- The current correlation calculation uses complete numeric pairs only.
- Outlier flags are exploratory IQR fences, not proof of erroneous data.
- This is an EDA tool, not a predictive modeling or causal-inference system.
- No database, user accounts, persistent uploads, or server-side processing are required.

## Deploy with GitHub Pages

The included workflow deploys the repository root to GitHub Pages on pushes to `main`. In repository settings, set **Pages → Build and deployment → Source** to **GitHub Actions** if it is not already configured.

## License

MIT
