# DevBuzz — Hacker News Tech Stack Barometer

[**Open the live dashboard →**](https://pavanharshavardhan-create.github.io/DevBuzz-Hacker-News-Hiring-Tech-Stack-Barometer/)

DevBuzz turns Hacker News’ monthly **“Who is Hiring?”** posts into an interactive view of the technologies companies mention in their job listings. Explore the published reports, compare technology trends over time, and inspect the posts behind the data.

The website is a static front end built with HTML, CSS, and JavaScript, with Chart.js for charts. GitHub Pages hosts the live dashboard.

## Explore the dashboard

- Choose a monthly report and compare technology demand across 1-, 3-, 6-, and 12-month views.
- Browse technology trends by category, including languages, frameworks, databases, infrastructure, and AI/ML.
- Search and filter the technology matrix, then add technologies to a custom stack comparison.
- Search and sort hiring posts, and follow links to the original Hacker News comments.
- View estimated remote, hybrid, and on-site signals from post text.
- Import compatible report files, export data to CSV, and share the dashboard.

## How to read the numbers

A technology’s monthly share is the percentage of valid posts in that month that mention it:

> posts mentioning a technology ÷ valid posts in the selected month × 100

A post can mention several technologies, so technology shares can add up to more than 100%. Month-over-month movement is shown in percentage points. Work-mode labels are estimates based on phrases in the post text; they are not verified employer classifications.

Hacker News posts are a community-sourced sample, not a complete measure of the job market. The latest month may be incomplete while its thread is still active, and the published data snapshot can change as reports are refreshed.

## Run the dashboard locally

You can use the live site without installing anything. To serve a local copy, clone the repository and start a simple web server from its root:

```bash
git clone https://github.com/PavanHarshavardhan-create/DevBuzz-Hacker-News-Hiring-Tech-Stack-Barometer.git
cd DevBuzz-Hacker-News-Hiring-Tech-Stack-Barometer
python -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000). The charts load Chart.js from jsDelivr, so an internet connection is needed for charts when running locally.

## Repository map

| Path | Purpose |
| --- | --- |
| `index.html` | Dashboard page and controls. |
| `styles.css` | Layout, responsive styling, and DevBuzz theme. |
| `app.js` | Dashboard behavior, data handling, charts, and interactions. |
| `data.js` | Bundled fallback/demo data. |
| `data/` | Published report data, including monthly shares, postings, and technology matches. |
| `data_collection/`, `data_cleaning/`, `visualisation/` | Python pipeline work for collecting, processing, and summarizing data. |
| `run_pipeline.py` | Pipeline orchestration entry point. |

### Pipeline status

The current `run_pipeline.py` references collection and cleaning scripts that are not present on the `main` branch, so it cannot currently recreate the published reports end to end. The live dashboard uses the committed website files and report data.

## License

This project is distributed under the [MIT License](LICENSE).
