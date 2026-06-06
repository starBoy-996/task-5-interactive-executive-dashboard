# Interactive Executive Dashboard

An executive-style analytics dashboard built with React.js and Chart.js. Includes KPI cards, interactive charts, department filters, analytics insights, and responsive styling.

Quick start:

1. Install dependencies

```bash
npm install
```

2. Start the development server

```bash
npm start
```

The app will open at `http://localhost:3000` by default.

Files of interest:
- `src/App.js` - main app, data aggregation, and component wiring
- `src/components/*` - reusable components: `Header`, `Sidebar`, `KPICard`, `TrendChart`, `RegionChart`, `DepartmentChart`
- `src/data/sampleData.json` - sample business dataset used for KPIs and charts

Notes:
- Department buttons filter the KPI Revenue, Trend chart, and Department chart highlights the selected department.
- Charts use `chart.js` and `react-chartjs-2`.

Next steps:
- Customize sample data in `src/data/sampleData.json` to reflect real business data.
- Replace the simple profit estimate logic in `src/App.js` with actual margins from your finance system.

