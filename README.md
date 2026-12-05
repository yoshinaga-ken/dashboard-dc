**English** | [日本語](./README.ja.md)

# 📊 Dimensional chart Dashboard library

- **Support**: <img src="https://github.com/yoshinaga-ken/dashboard-dc/raw/main/apps/docs/public/img/icon/react-icon.svg" alt="" width="16" height="16" valign="middle"> React | <img src="https://github.com/yoshinaga-ken/dashboard-dc/raw/main/apps/docs/public/img/icon/vue-icon.svg" alt="" width="16" height="16" valign="middle"> Vue

![IMG](https://github.com/yoshinaga-ken/dashboard-dc/raw/main/apps/docs/public/img/docs/dashboard-dc-demo-1.gif)

- <a href="https://yoshinaga-ken.github.io/dashboard-dc/demo" style="font-size:1.5em;font-weight: bold">Live Demo</a>

## ✨ Features

`DcChartDashBoard` is a **simple dashboard library for exploring multi-dimensional data interactively with coordinated charts**.

Clicking charts or refining filters updates related charts in real time. Users can compare and analyze data from many angles and [discover new insights and questions on their own](https://dev.to/yottushy/data-visualization-beyond-analysis-learning-by-exploring-data-3phb).
Built around a framework-independent core with Vue 3 / React adapters, it can be embedded in a wide range of web applications. For details on the features, please refer to the [Document](https://yoshinaga-ken.github.io/dashboard-dc/?lang=en).

| Feature | Description                                                                                                               |
|---|---------------------------------------------------------------------------------------------------------------------------|
| 📊 **Multi-dimensional Analysis** | Analyze and visualize multidimensional data with dc.js                                                                    |
| ⚡ **Client-side Crossfiltering** | Fast client-side filtering and aggregation with Crossfilter                                                               |
| 🔍 **Interactive Data Exploration** | Filter and compare data through interactive chart operations                                                              |
| ⚙️ **Flexible Chart Customization** | Customize aggregation methods, sorting, and filter conditions                                                             |
| 🗺️ **Interactive Map (chartMap)** | Visualize data on a map, down to the level of individual regions and territories worldwide.                                                          |
| ▶️ **YouTube Integration (chartTube)** | Search and play YouTube videos related to selected filter conditions                                                      |
| 🖥️ **Customizable Dashboard Layout** | Arrange, split, and save panel layouts with [Dockview](https://dockview.dev/)                                             |
| 📝 **JSON Configuration & Editor** | Dashboard configuration via JSON and in-browser editing using [Monaco Editor](https://github.com/microsoft/monaco-editor) |
| 🌐 **Flexible Data Sources** | Supports CSV files and Google Sheets                                                                                      |
| 🧩 **Framework-independent Core** | A shared core with Vue 3 and React adapters                                                                               |

## 🧩 Package

| Package                                                                               | Description                                                                                                                                                                |
|---------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [`@dashboard-dc/react`](https://www.npmjs.com/package/@dashboard-dc/react) | <img src="https://github.com/yoshinaga-ken/dashboard-dc/raw/main/apps/docs/public/img/icon/react-icon.svg" alt="" width="16" height="16" valign="middle"> React bindings   |
| [`@dashboard-dc/vue`](https://www.npmjs.com/package/@dashboard-dc/vue)    | <img src="https://github.com/yoshinaga-ken/dashboard-dc/raw/main/apps/docs/public/img/icon/vue-icon.svg" alt="" width="16" height="16" valign="middle"> Vue 3 bindings |

## 📦 Installation


```bash
npm install @dashboard-dc/react # for React
npm install @dashboard-dc/vue # for Vue
```


To edit DcChartDashBoard chart data options (JSON), also install:

```bash
npm install monaco-editor
```

Installing alone does not show the edit button. In the file where you mount the board, import the editor registration entry as below. Monaco Editor is not loaded until the button is pressed.

```ts
import '@dashboard-dc/react/options-editor'; // for React
import '@dashboard-dc/vue/options-editor'; // for Vue
```

Chart data options (JSON) for DcChartDashBoard are documented in [`packages/core/OPTIONS.md`](packages/core/OPTIONS.md). The JSON Editor also shows popups and autocomplete.

Edited and saved JSON is stored in the browser's localStorage and takes priority over the JSON file (`{data}.options.json`) on subsequent loads.

Turn the editor on or off with `common.showOptionsEditor` in options.json.


## 🔨 Usage

- <img src="https://github.com/yoshinaga-ken/dashboard-dc/raw/main/apps/docs/public/img/icon/react-icon.svg" alt="" width="16" height="16" valign="middle"> React

```ts
import { DcChartDashBoard } from '@dashboard-dc/react';
import '@dashboard-dc/react/options-editor'; // required when using chart data options (`{data}.options.json`) editing
```

```tsx
<DcChartDashBoard data="data/test-drink.en" />
```

- <img src="https://github.com/yoshinaga-ken/dashboard-dc/raw/main/apps/docs/public/img/icon/vue-icon.svg" alt="" width="16" height="16" valign="middle"> Vue

```ts
import { DcChartDashBoard } from '@dashboard-dc/vue';
import '@dashboard-dc/vue/options-editor'; // required when using chart data options (`{data}.options.json`) editing
```

```tsx
<DcChartDashBoard data="data/test-drink.en" />
```

Specify the path without an extension in `data` to load `{data}.options.json` and the CSV at the same path. Samples are in `apps/docs/public/data/`. Place them in your app's public directory (`public/data/`) or a similar location. For subpath deployments such as GitHub Pages, specify `baseUrl` (for example, `data="data/test-drink.en"` and `baseUrl="/dashboard-dc/"`).

## 🚀 Easy Installation

No development environment or programming knowledge is required. Simply download the ready-to-use application ([Demo Page](https://yoshinaga-ken.github.io/dashboard-dc/demo)) and deploy it to your web server to get started. The demo application is hosted in the `gh-pages` branch.

1. Visit the [Demo Page](https://yoshinaga-ken.github.io/dashboard-dc/demo) to see the application in action.

2. [Download the complete application (ZIP)](https://github.com/yoshinaga-ken/dashboard-dc/archive/refs/heads/gh-pages.zip) and extract the archive.

3. Place the extracted files in your web server's document root or another publicly accessible directory.

4. Open [index.html](https://localhost/dashboard-dc/index.html) in your browser to use the dashboard application.

To use your own data, simply edit the CSV files ([{data}.csv](https://github.com/yoshinaga-ken/dashboard-dc/blob/main/apps/docs/public/data/test-drink.en.csv)) and configuration files ([{data}.options.json](https://github.com/yoshinaga-ken/dashboard-dc/blob/main/apps/docs/public/data/test-drink.en.options.json)) in the `data` directory. You can easily create your own dashboards by customizing the data and chart settings to suit your needs.

## 🚀 Quick Start (Development)

```bash
npm install       # Install dependencies
npm run dev       # Run demo
```

Open <http://localhost:5174/> in a browser for [chart data options (JSON) docs](https://yoshinaga-ken.github.io/dashboard-dc/), and `/demo` for live data demos (Vue / React).

## ⌨️ Development

```bash
npm install          # Install dependencies
npm run dev          # Run demo
npm run check        # Type + Lint + Format (all-in-one)
npm run typecheck    # Type check all packages via Nx
npm run lint         # ESLint all packages via Nx
npm run lint:fix     # Auto-fix ESLint issues
npm run format       # Apply Biome formatting
npm run format:check # Format check only (for CI)
npm test             # Run tests
npm run build        # Build all packages
```

## 📊 Demo List

Examples of data that can be visualized with DcChartDashBoard

- [Beverage Evaluation Data](https://yoshinaga-ken.github.io/dashboard-dc/demo)
- [COVID-19 infection status in Japan @2020/4~](https://yoshinaga-ken.github.io/dashboard-dc/demo?data=covid19-japan.en)
- [COVID-19 infection status worldwide @2020/4~](https://yoshinaga-ken.github.io/dashboard-dc/demo?data=covid19-world.en)
- [🌏Socio-Economic Indicators of Countries Worldwide](https://yoshinaga-ken.github.io/dashboard-dc/demo?data=kaggle-countries-intermediate.en)
- [🐟Oryzias Observations@iNaturalist](https://yoshinaga-ken.github.io/dashboard-dc/demo?data=inature-90534.en)
- [📁 Directory Usage by User](https://yoshinaga-ken.github.io/dashboard-dc/demo?data=test-user-directory.ja)
- [Changes in weather data (average 🌡️temperatures,☔precipitation, etc.) for 12 major Japanese cities (1986–present; 40 years)](https://yoshinaga-ken.github.io/dashboard-dc/demo?data=ja-weather-temperature.ja)
- [Trends in average 🌡️temperatures by prefecture in Japan (2005–2022; 18-year period)](https://yoshinaga-ken.github.io/dashboard-dc/demo?ssdse-b-weather-temperature.ja)
- [🎮 Nintendo Entertainment System (NES) Games](https://yoshinaga-ken.github.io/dashboard-dc/demo?data=game-fc.ja)
- [🎮 PlayStation 3 Games](https://yoshinaga-ken.github.io/dashboard-dc/demo?data=game-ps3.ja)
- [Japanese House of Representatives Election Winners (2026, 2024, 2021)](https://yoshinaga-ken.github.io/dashboard-dc/demo?data=ja-election-shugiin-2024.ja)
- [🎬 Japanese Films (Top-Grossing and Highly Rated)](https://yoshinaga-ken.github.io/dashboard-dc/demo?data=ja-movie-list.ja)
- [🎬 Studio Ghibli Theatrical Films](https://yoshinaga-ken.github.io/dashboard-dc/demo?data=ja-movie-ghibli-films.ja)
- [🎵 Japanese Hit Song Rankings](https://yoshinaga-ken.github.io/dashboard-dc/demo?data=ja-song-hit.ja)
- [🎤 Japanese Celebrities and Talents](https://yoshinaga-ken.github.io/dashboard-dc/demo?data=ja-talent-list.ja)
- [Other...](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=test-drink&fopen=1)

## 🔗 Links

- [DC.js multi-dimensional chart data catalog](https://github.com/yoshinaga-ken/laravel-vue-dashboard-dc/blob/main/public/data/README.md)
  - Download CSV datasets from many domains that work with DcChartDashBoard in this project.

- [laravel-vue-dashboard-dc](https://github.com/yoshinaga-ken/laravel-vue-dashboard-dc)
  - This project rebuilds the DcChart component developed in `laravel-vue-dashboard-dc` with a refreshed architecture as a standalone component library.
