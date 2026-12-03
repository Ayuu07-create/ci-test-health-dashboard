# CI Test Health Metrics Dashboard

A self-contained HTML, CSS, and JavaScript web app that visualizes continuous integration (CI) testing metrics over 30+ days of simulated runs. Built for QA, DevOps, and developers, it turns raw execution data into clear quality and release signals.

* **Core Metrics:** Tracks pass rate, defect density, execution time, code coverage trends, and counts of run, passed, failed, skipped tests, and defects found.
* **Filters:** Filter by test suite, time period, and test type (**unit**, **integration**, and **system**).
* **Charts:** Interactive line, bar, and distribution charts via Chart.js with a built-in fallback.
* **Alerts:** Highlights key insights and flags anomalies like pass-rate drops or defect spikes.
* **Single File:** Everything lives in one `index.html` file for easy local use, VS Code Live Server, or GitHub Pages.