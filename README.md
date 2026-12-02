# SalesPulse — Sales Trend Visualization Website

## Run
Open `index.html` in a modern browser. Internet is needed for CDN-hosted Plotly, PapaParse and Google Fonts.

## Input methods
1. **Manual entry:** Enter date, product, category, region, quantity and unit price. The page calculates sales as quantity × unit price and updates the dashboard immediately.
2. **CSV upload:** Upload a CSV with required `Date` and `Sales` columns. Optional columns: `Order ID`, `Product`, `Category`, `Region`, `Quantity`.

## Important
This is a frontend demo. Manually entered and uploaded records stay in the browser session only; refreshing the page resets manual entries to the sample dataset. A backend and database (for example Flask + MySQL) are needed for permanent multi-user storage.
