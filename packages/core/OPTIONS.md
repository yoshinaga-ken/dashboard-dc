# DcChartDashBoard data options reference

`DcChartDashBoard` reads the chart data options in `{baseUrl}/{data}.options.json` and uses them to customize each chart on the dashboard.

The board is built from the CSV with the same name, or from `data.url`. The sample is [`apps/docs/public/data/test-drink.en.options.json`](../../apps/docs/public/data/test-drink.en.options.json).

## Top level

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| `title` | Title of the chart data. | `string` | Dataset name |
| `locale` | UI language. Set one of the following values:<br>`en` (English), `ja` (Japanese)<br>`zh` (Simplified Chinese), `ko` (Korean)<br>`es` (Spanish), `fr` (French), `de` (German), `it` (Italian), `pt` (Portuguese)<br>`ru` (Russian), `ar` (Arabic), `id` (Indonesian), `hi` (Hindi). When omitted, it is selected from the browser's `navigator.language`; unsupported languages fall back to English. | `"en"` \| `"ja"` \| `"zh"` \| `"ko"` \| `"es"` \| `"fr"` \| `"de"` \| `"it"` \| `"pt"` \| `"ru"` \| `"ar"` \| `"id"` \| `"hi"` | `locale for navigator.language (English if unsupported)` |
| [`data`](#data) | Where the chart data (CSV) is. See below. | `object` | `/data/{name}.csv` when `url` is omitted |
| [`layout`](#layout) | Layout of each panel. After the layout is edited, the placement saved in localStorage takes priority, so this is the initial layout. See below. | `object` | none |
| [`common`](#common) | Shared options: units, aggregation, stacking, and filter behavior. See below. | `object` | none |
| `chartDate` `chartYear` `chartMonth` `chartSeason` `chartWeek` | Settings for the date-based charts (date, year, month, season, and weekday).<BR>The corresponding CSV column is column 0. | `object` | Each chart's default. See below |
| [`chart1` … `chart23`](#options-for-each-chart) | Settings for each chart.<BR>The corresponding CSV columns start at column 1. | `object` | Each chart's default. See below |
| [`chartTube`](#charttube) | YouTube panel. The panel id is `tube`. | `object` | Panel exists and starts hidden |
| [`chartMap`](#chartmap) | Map panel. The panel id is `map`. Choropleth map with regions color-coded based on an aggregate column. | `object` | Omitted means the panel is not created |

## data

Where the CSV is loaded from. When `url` is omitted, the board reads `/data/{name}.csv` on the same site. When `url` is set, the data comes from a Google Spreadsheet or an external CSV. `format.type` is currently only `csv`.

- **Google Spreadsheet**

The sharing edit URL can be used as it is. `{DOCUMENT_ID}` is the id in the spreadsheet URL. The sheet must be viewable by anyone who has the link.

```json
"data": {
  "url": "https://docs.google.com/spreadsheets/d/{DOCUMENT_ID}/edit?usp=sharing",
  "format": { "type": "csv" }
}
```

- **External CSV**

The browser fetches an external URL directly. If the server does not return `Access-Control-Allow-Origin`, the request fails with a CORS error and the data cannot be read. In that case, put the CSV on the same site and omit `url`, or pass it through your own server with the component's `fetchCsv`.
A path that starts with `/` is a file on the same site.

```json
"data": {
  "url": "https://example.com/sales.csv",
  "format": { "type": "csv" }
}
```

## layout

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| `height` | Height of the dock area, as a percentage of the viewport height. Both `200` and `"200%"` mean 200. Values of 0 or less, and values that cannot be parsed, fall back to the default. | `number` \| `string` | `100` |
| `saveStorageKey` | localStorage key used to save the layout. `${d}` is the dataset name. `""` or `false` disables saving. | `string` \| `false` | `dashboard-dc/data=${d}` |
| [`panels`](#panels) | Initial layout for every chart panel on the board (date charts, chart1–N, YouTube, map, and so on): where each panel sits and how large it is. A layout saved after dragging panels in the UI is stored in localStorage and takes priority when the same arrangement exists. | `array` | none. Visible panels that are not listed are appended at the end, at full width |

- **panels**

This is the panel layout for the whole dashboard. Nest panel ids and split containers (`row` / `column` / `tabs`) to choose which charts sit side by side, which stack vertically, and which share a tab group.

| Element | Form | Description |
| --- | --- | --- |
| **Single panel** | `"chart1"` or `{"panel": "chart1", "size": 20}` | A panel id (`date`, `year`, `month`, `season`, `week`, `chart1` through `chart23`, and so on). Use the object form to set a size ratio. |
| **Row split (side by side)** | `{"row": [ ... ], "size": 40}` | Arrange the children **horizontally**. |
| **Column split (stacked)** | `{"column": [ ... ], "size": 60}` | Arrange the children **vertically**. |
| **Tab group** | `{"tabs": ["month", "season"], "active": "month"}` | Place several panels in one frame and **switch them with tabs**. `active` is the tab shown first. |
| **Size ratio** | `"size": number` | Ratio of this node among its siblings (a percentage or a relative weight). Omitted means `1`. |

- **Panels that are not listed**: a visible panel that is missing from `panels` is appended at the end of the layout, at full width.
- **Short form**: a top-level array, and nested arrays, alternate direction (row / column). The first array splits from top to bottom.

Writing `panels` by hand is harder than rearranging panels on the demo page and pressing **Save layout** in the JSON editor. That writes the current dock layout into `layout.panels` and also copies `layout` to the clipboard. Paste it into options.json to set the initial layout.

## common

| Name | Description                                                                                                                                                                                                                                                                                                      | Type | Default |
| --- |------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------| --- | --- |
| `cntColumn` | Position of the count column.                                                                                                                                                                                                                                                                                    | `number` | Last column |
| `cntColumnValue` | When an integer is set, the CSV count column is not read and every row uses this value.                                                                                                                                                                                                                          | `number` | none |
| `stackedBarChart.columns` | Columns stacked by the stacked bar chart.                                                                                                                                                                                                                                                                        | `number` \| `number[]` | `[4, 5]` |
| `stackedBarChart.filterLinkedColumns` | Columns stacked by the stacked bar chart, using only the items selected by filters.                                                                                                                                                                                                                              | `number` \| `number[]` | `[1]` |
| `stackedBarChart.emptyFilterSeries` | How a stacked bar renders when a `filterLinkedColumns` column is stacked and the filter matches nothing.<br>- total: one total series (the legend label is total). This avoids the drawing cost of a column with many items, such as prefectures.<br>- all: stack every unique item, the same way `columns` does. | `"total"` \| `"all"` | `"total"` |
| `stackedBarChart.defaultColumn` | Initially selected column of the stacked bar chart.                                                                                                                                                                                                                                                              | `number` | `5` |
| `showStackSelector` | <img src="/img/docs/showStackSelector.png" width="140" alt=""> <br>On a stacked bar chart, show the stack selector in the panel header, next to the aggregation button.                                                                                                                                           | `boolean` \| `number` | `false` |
| `valueName` | Display name of the aggregated value. Used when the mode-specific `aggregation.labels` entry has no name.                                                                                                                                                                                                        | `string` | `""` |
| `valueUnit` | Unit of the aggregated value. Used when the mode-specific `aggregation.labels` entry has no unit.                                                                                                                                                                                                                | `string` | `""` |
| `aggregation.initial` | Initial aggregation mode: `sum`, `count`, or `avg`. When the toolbar is shown, the `value_reduce` URL parameter takes priority. `avg` is used only when it is included in `modes`.                                                                                                                               | `string` | `sum` |
| `aggregation.modes` | <img src="/img/docs/aggregation.modes.png" width="140" alt=""> <br>Aggregation modes shown on the toolbar. Display order is click order. Fewer than 2 entries hides the UI.                                                                                                                                       | `("sum" \| "count" \| "avg")[]` | none |
| `aggregation.syncOrder` | When true, switch aggregation to sum if another chart's sort becomes valueDesc or valueAsc, and to count for any other sort. A panel that sets its own `aggregation` does not switch.                                                                                                                            | `boolean` \| `number` | `false` |
| `aggregation.labels` | <img src="/img/docs/aggregation.labels.png" width="240" alt=""> <br>Display labels for each aggregation mode, shaped as `{ name?, unit? }`.<br>Example: `"sum": { "name": "Units sold", "unit": "bottles" }` renders "Units sold 12,300 bottles".                                                                | `object` | none |
| `chartFilterSelectionSingle` | When true, a click selects a single item and a long-press adds to the selection. When false, that is reversed.                                                                                                                                                                                                   | `boolean` \| `number` \| `string` | `true` |
| `mouseLongClickDuration` | Milliseconds before a press counts as a long-press. Values of 0 or less, and values that are not numbers, fall back to the default.                                                                                                                                                                              | `number` | `300` |
| `imageSize` | Image height of row charts, clamped to 20–256. A value set on the chart takes priority.                                                                                                                                                                                                                          | `number` | `27` |
| `showOptionsEditor` | <img src="/img/docs/showOptionsEditor.png" width="140" alt=""> <br>Show a button that edits this options.json, to the left of the panel visibility controls. <br> **JSONOptionsEditor** <img src="/img/docs/OptionsEditor.png" width="140" alt="">                                                                | `boolean` \| `number` | `true` |


## Options for each chart

Shared keys:

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| `name` | Panel title of the chart. An empty value is taken from the CSV header. | `string` | CSV header |
| `i` | CSV column to read. | `number` | Date-based charts are fixed at `0`. chart1 through chartN use `1` through N |
| `exclude` | When true, exclude this chart. The column is not loaded from the CSV, and no chart is created. | `boolean` \| `number` | `false` |
| `defaultVisible` | Initial visibility of the chart panel. Panel visibility is saved in localStorage, so this is only the initial state. | `boolean` \| `number` | Dimension, date, year, month, and weekday panels are `true`. Season and chart8 onward are `false` |
| [`chartType`](#charttype) | Chart type. See below for each type and a sample image.<br>`barNS` is a bar chart without stacking. On a date panel, any other value leaves that panel on its default type. | `"row"` \| `"bar"` \| `"barNS"` \| `"pie"` \| `"sunburst"` | Date is `date`. Year, month, and weekday are `bar`. Season is `pie`. chart1 and chart2 are `row`. chart3 onward are `bar` |
| `aggregation` | <img src="/img/docs/chart.aggregation.png" width="100" alt=""> <br>Aggregation mode for this chart only: `sum`, `count`, or `avg`. When set, it takes priority over `common.aggregation.initial`, the toolbar, and `aggregation.syncOrder`, and stays fixed at this mode. | `"sum"` \| `"count"` \| `"avg"` | none. The chart follows the board-wide aggregation mode |
| `options` | Options that depend on the chart type.<BR>- `pie`: `width` / `height`.<BR>- `sunburst`: `width` / `height` / `keyIndex` (for example `"$9/$11"` or `"$season/$6"`) / `legend` (for example `{x:10,y:30}`).<BR>- `bar`: `barWidth`. | `object` | For pie and sunburst, a side given as `width` or `height` uses that many pixels. A side that is omitted fits inside the panel. |
| `display` | How the column is shown in the UI.<br>- `"none"`: hide everything and do not create a chart. Use it for a column that holds hidden data referenced by other charts, such as an image path or an id. | `"all"` \| `"none"` | `"all"` |
| `showLegend` | <img src="/img/docs/showLegend.png" width="140" alt=""> <br>Legend on a stacked bar chart. When true, legend items are placed in a row inside the left margin. If they overflow downward, more columns are added, the gap between columns is one character, and `margin.left` becomes that width. | `boolean` \| `number` | Date, year, month, and chart1 through chart7 are `true`. Season, weekday, and chart8 onward are `false` |
| `showStackSelector` | <img src="/img/docs/chart.showStackSelector.png" width="140" alt=""> <br>Whether a stacked bar chart shows the stack selector in the panel header. | `boolean` \| `number` | Date, year, month, weekday, chart3, chart6, and chart7 are `true`. Every other panel is `false`. `pie`, `sunburst`, `barNS`, and `row` are always `false` when omitted |
| `showLabelFilter` | <img src="/img/docs/showLabelFilter.png" width="140" alt=""> <br>Keyword filter for the items on a row, bar, pie, or sunburst chart. When true, the panel header shows a funnel button. The keyword hides non-matching items on that chart only. Spaces mean OR, and regular expressions are allowed. It does not change filters on the other charts. Date charts ignore this option. | `boolean` \| `number` | `false` |
| `margins` | Chart margins. Adjust them when a legend or a similar element is shown. | `number` \| `{ top?, right?, bottom?, left? }` | Bars use `16,12,72,48`. Stacked bars use `36,12,72,48`. The date chart uses `16,16,64,48`. Rows use `0,4,10,4` |
| `elasticY` | Stretch the bar y-axis to fit the current filter. True rescales the axis. False keeps the range fixed. | `boolean` \| `number` \| `string` | `true` |
| [`order`](#order-and-ordercycle) | Initial sort. When omitted, an array `orderCycle` uses its first entry. Otherwise the first entry of the default cycle is used. | `OrderKey` | Rows use `valueDesc`. Bars use `keyAsc` |
| [`orderCycle`](#order-and-ordercycle) | <img src="/img/docs/orderCycle.png" width="140" alt=""> <br>Sort button, and the cycle used each time the button is pressed. Row charts and bar charts only. When true, the button is shown. Rows cycle through `["valueDesc", "dateAsc", "keyAsc"]`, and bars cycle through `["keyAsc", "valueDesc"]`. When false, the button is hidden and the sort stays fixed. An array uses that order. | `boolean` \| `number` \| `OrderKey[]` | Rows are `false`. Bars are `true` |
| `scale` | Scale of the x-axis labels, used as a grouping unit.<br>Use this when a column such as age has too many unique values.<BR>Example: `scale: 10` groups 12 and 13 as 10, and groups 20, 25, and 28 as 20.<br>On `chartDate`, this is the period covered by one bar.<br>`"year"` is a year, `"month"` is a month, `"day"` is a day (the default), and `"week"` is a week starting on Monday.<br>`"N months"`, `"N weeks"`, `"N days"`, and `"N years"` set the length.<br>A larger period draws fewer, wider bars that are easier to select. The bar value is this chart's aggregation of the rows in that period. | `number` \| `string`. For `chartDate`: `"year"` \| `"month"` \| `"day"` \| `"week"` \| `"N months"` \| `"N weeks"` \| `"N days"` \| `"N years"` | none |
| `keyLabelTemplate` | Template for x-axis labels.<br>Variables: `${scaleVal}`, `${val}`, `${d[n]}`. `d3` and `dateFormat` can also be used.<br>Example: `"${scaleVal}s"` → `"30s"`, `"40s"`, `"50s"`<br>Example: `"${d[6]}:(…${d[5].substr(-2)})"` → `"Name C(…23)"`, `"Name B(…34)"`<br>- Date chart: `"${dateFormat(scaleVal, 'YYYY-MM')}"`. When set, this takes priority over `keyLabelFormatDate`. | `string` | none |
| `keyLabelFormatDate` | Date format for x-axis labels on the date chart.<br>`YYYY`, `YY`, `MM`, `DD`, `M`, `D`, and similar tokens can be used.<br>Example: `"YYYY-MM"` renders `"2022-10-12"` as `"2022-10"`. | `string` | `YYYY-MM-DD` |
| `valueLabelTemplate` | Template for the aggregated value on the y-axis. Used on bars, row values, tooltips, and y-axis ticks. Variables: `${val}` and d3.<br>Example: `"${val}Kg"` → `"30Kg"`, `"40Kg"`, `"5Kg"`<br>Example: `"${d3.format('.1f')(val)}Kg"` → `"30.2Kg"`, `"40.4Kg"`, `"5.5Kg"`<br>`""` (empty string) hides value labels. Tooltips and y-axis ticks still use the default number format. | `string` | none |
| `valueLabelType` | Value labels on date bars, bars, and stacked bars.<BR>`"none"` hides them, `"all"` shows every label, `"min"` shows only the minimum, `"max"` shows only the maximum, and `"minMax"` shows the minimum and the maximum. | `"none"` \| `"all"` \| `"min"` \| `"max"` \| `"minMax"` | Date bars use `"minMax"`. Bars and stacked bars use `"all"` |
| `unit` | Lookup list used when the CSV column value is an index.<br>Example: `["Unknown", "♂ Male", "♀ Female"]` shows `"Unknown"` for 0, `"♂ Male"` for 1, and `"♀ Female"` for 2. | `string[]` \| null | none |
| [`imagePath`](#imagepath) | Path of the thumbnail for a row-chart record. A directory, a file, a `${...}` template, or the keyword `"info"`. Omitted, `null`, and an empty string draw nothing. | `string` \| null | `null` |
| `imageExt` | Extension appended to a directory `imagePath`. Do not include the leading dot. Ignored on charts other than row charts. | `string` | `jpg` |
| `imagePathColumn` | CSV column that contains the thumbnail URL for a row-chart record. When the cell starts with `http://`, `https://`, or `data:`, it takes priority over `imagePath`. | `number` \| `string` | none |
| `imageLink` | URL template opened when a row-chart thumbnail is clicked.<br>The contents of `${}` are evaluated as JavaScript. `d[N]` is CSV column N, and `d.key` is the row key.<br>Example: `"http://www.inaturalist.org/observations/${d[10]}"`<br>Example: `"https://ja.wikipedia.org/wiki/${d.key.replace(/(.+)_(.+)/, '$2')}"` | `string` | `https://ja.wikipedia.org/wiki/{key}` |
| `imageTooltip` | Tooltip shown when hovering a row-chart image. Omitted means hidden. `"img"` shows only the item name and image. `"all"` also shows the detail table. Ignored on charts other than row charts. | `"img"` \| `"all"` | none (hidden) |
| `imageSize` | Image height of the row chart, clamped to 20–256. | `number` | `27` |

The date-chart range brush is not an option. Turn it on or off with the Range button in the panel header.

## chartType

Chart rendering type. On a date panel, any value other than `row` / `bar` / `barNS` / `pie` / `sunburst` leaves that panel on its default type.

| | Value | Traits | Default panels |
| --- | --- | --- | --- |
| ![row](/img/docs/row.png) | `row` | Horizontal row chart. Lists labels and aggregated values, and can show thumbnails (`imagePath`). Suited to labeled lists with images, such as prefectures or product names. | chart1, chart2 |
| ![bar](/img/docs/bar.png) | `bar` | Vertical bar chart. Columns listed in `common.stackedBarChart` become stacked bars, with a legend and stack selector UI to switch the breakdown. | year, month, weekday, chart3 onward |
| ![barNS](/img/docs/barNS.png) | `barNS` | Non-stacked vertical bar chart. Compares each item as a single bar. | (when set explicitly) |
| ![pie](/img/docs/pie.png) | `pie` | Pie / donut chart. Suited to comparing shares among a few categories. | season |
| ![sunburst](/img/docs/sunburst.png) | `sunburst` | Hierarchical ring chart. Set parent/child columns with `options.keyIndex` (for example `"$9/$11"` or `"$season/$6"`) to show hierarchy on the inner and outer rings. | (when set explicitly) |

## imagePath

Path of the thumbnail for a record on a row chart (`chartType` of `row`). It is ignored on every other chart type.

Omitted, `null`, and an empty string draw no image.

Clicking the thumbnail opens `imageLink`.

There are four forms. When an `imagePathColumn` cell starts with `http://`, `https://`, or `data:`, that URL takes priority over `imagePath`.

| Form | Condition | Image URL |
| --- | --- | --- |
| Directory | Does not contain `${`, and does not end with an extension | The image is `{imagePath}/{key}.{imageExt}`.<br>The default extension is `jpg`. Set `imageExt` to change it.<br>Example: `"imagePath": "/img/products"` |
| File | Does not contain `${`, and ends with `.extension` | That path is shown.<br>Example: `"imagePath": "/img/product.jpg"` |
| Template | Contains `${` | The path inside `${...}` is evaluated as JavaScript and that image is shown.<br>`d[N]` is CSV column N.<br>Example: `"imagePath": "https://upload.wikimedia.org/wikipedia/${d[16]}"`<br>Example: `"imagePath": "/img/products/${d[1].replace(/(.+)_(.+)/, '$2')}.jpg"` |
| Keyword | `"info"` | Shows the Lucide info icon (circle + i). The tooltip does not include this icon image.<br>Example: `"imagePath": "info"` |


## order and orderCycle

These six sort orders can be set.

| Value | Order |
| --- | --- |
| `keyAsc` | Key, ascending |
| `keyDesc` | Key, descending |
| `valueDesc` | Aggregated value, largest first |
| `valueAsc` | Aggregated value, smallest first |
| `dateAsc` | Date, oldest first |
| `dateDesc` | Date, newest first |

`orderCycle` is the sort button and the cycle used each time the button is pressed. It applies to row charts and bar charts. When omitted, a row chart is `false` and a bar chart is `true`.

| Value | Button | Cycle |
| --- | --- | --- |
| omitted | Hidden on rows. Shown on bars | When shown, the default cycle below |
| true | Shown | The default cycle for that chart type |
| false | Hidden. The sort stays fixed | Unused |
| `OrderKey[]` | Shown | The given order. Only when there are 2 or more entries and none are repeated. Otherwise the button is hidden |

The default cycle when the value is true:

- Row chart: `["valueDesc", "dateAsc", "keyAsc"]`
- Bar chart: `["keyAsc", "valueDesc"]`

A string that is not an array does not show the button.

The initial sort is chosen in this order. The same sort is kept when the value is false or invalid.

1. `order`
2. The first entry of `orderCycle`, when `orderCycle` is an array and that entry is an `OrderKey`
3. The first entry of the default cycle

A string that is not an array, an array with one entry, an array with duplicates, or an array that contains a value other than `OrderKey` does not show the button. When the first array entry is an `OrderKey` and `order` is omitted, that entry is the initial sort.

```json
{
  "chart4": {
    "chartType": "row",
    "orderCycle": ["keyAsc", "keyDesc", "valueDesc", "valueAsc"]
  },
  "chart5": {
    "chartType": "bar",
    "order": "dateAsc",
    "orderCycle": false
  }
}
```

`chart4` cycles the button through the given order and starts at `keyAsc`. `chart5` hides the button and stays on `dateAsc`. An omitted row chart hides the button and stays on `valueDesc`. An omitted bar chart shows the button and cycles `keyAsc` → `valueDesc`. A row chart set to true cycles `valueDesc` → `dateAsc` → `keyAsc`. A bar chart set to true cycles `keyAsc` → `valueDesc`.

## chartTube

Chart-linked YouTube playback panel. The panel id is `tube`.

![YouTube panel](/img/docs/chartTube.png)

- **URL field**: Paste a YouTube video URL to play that video.
- **Search result play buttons (▶ 1, ▶ 2, …)**: When a chart item is filtered, YouTube is searched with `searchPrefix` plus the selected label, and the matching videos can be switched with the numbered buttons.
- **Auto**: When on, the video switches automatically as chart filters change. On search, the first result plays. When `filterPlayVideoColumn` is set, that column’s video plays even if Auto is off.
- **External link**: Opens the YouTube search results page for the current query in a new tab.

The URL and Auto on/off state are saved per dataset in localStorage.

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| `exclude` | When true, do not create the YouTube panel. When `chartTube` itself is omitted, this is 1. | `boolean` \| `number` | `1` when `chartTube` is omitted, otherwise `0` |
| `defaultVisible` | Initial visibility. A saved dock layout in localStorage takes priority. | `boolean` \| `number` | `0` (hidden) |
| `searchPrefix` | Text placed before the selected chart item when searching YouTube. The query is this prefix plus the selected label. | `string` | `""` |
| `youtubeApiKey` | YouTube Data API key used for search. Omitted or an empty string disables search. Column playback does not use it. | `string` | `""` (search disabled) |
| `filterPlayVideoColumn` | CSV column played when a chart is filtered, if the cell is a YouTube video id or URL. When omitted, `searchPrefix` plus the selection is searched, and Auto plays the first result. | `number` | none |
| `searchTriggerColumns` | CSV columns whose charts run a YouTube search when filtered. Date charts are column 0. chart1 onward starts at column 1. An empty array does not search. | `number[]` | all except date charts |

```json
"chartTube": {
  "defaultVisible": 1,
  "searchPrefix": "Game",
  "youtubeApiKey": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
```

## chartMap

Map panel. The panel id is `map`, so `layout.panels` can place `"map"`. Values are aggregated by the region names in one CSV column and painted on prefectures, countries, U.S. states, mainland China province-level divisions, or regions in the supported European, Middle Eastern, African, South Asian, East Asian, Southeast Asian, North/Central American, Caribbean, and South American countries, as well as South Korea and Russia. Clicking a region filters the chart for that column. By default, the map zooms to regions selected on that chart; set `zoomOnSelect` to `false` to keep the current view. Filters from the other charts change the colors.

The European example uses `mapType: ["DE", "FR", "GB", "IT", "ES", "PL", "NL", "BE", "PT", "CZ", "SE", "AT", "CH", "DK", "FI"]`.

| `mapType: "world"` (countries) | `mapType: "US"` (states and D.C.) | `mapType: "JP"` (prefectures) | `mapType: "CN"` (mainland regions) | European countries |
| --- | --- | --- | --- | --- |
| <img src="/img/docs/chartMap-world.png" width="140" alt="Map panel (world)"> | <img src="/img/docs/chartMap-us.png" width="140" alt="Map panel (U.S.)"> | <img src="/img/docs/chartMap-japan.png" width="140" alt="Map panel (Japan)"> | <img src="/img/docs/chartMap-cn.png" width="140" alt="Map panel (China)"> | <img src="/img/docs/chartMap-europe.png" width="140" alt="Map panel (Europe)"> |

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| `i` | CSV column that holds the region name. The chart for this column stays in sync with the map. | `number` | `1` |
| `exclude` | When true, do not create the map panel. When `chartMap` itself is omitted, this is 1. | `boolean` \| `number` | `1` when `chartMap` is omitted, otherwise `0` |
| `defaultVisible` | Initial visibility. A saved dock layout in localStorage takes priority. | `boolean` \| `number` | `0` (hidden) |
| `mapType` | Specifies the country/region code (Region Code) to draw on the map. Use one code or an array. `world`: countries; `US`: United States; `JP`: Japan; `CN`: China; `DE`: Germany; `FR`: France; `GB`: United Kingdom; `IT`: Italy; `ES`: Spain; `PL`: Poland; `NL`: Netherlands; `BE`: Belgium; `PT`: Portugal; `CZ`: Czechia; `SE`: Sweden; `AT`: Austria; `CH`: Switzerland; `DK`: Denmark; `FI`: Finland; `KR`: South Korea; `RU`: Russia; `SA`: Saudi Arabia; `EG`: Egypt; `AE`: United Arab Emirates; `DZ`: Algeria; `MA`: Morocco; `IQ`: Iraq; `QA`: Qatar; `KW`: Kuwait; `JO`: Jordan; `BH`: Bahrain; `ZA`: South Africa; `NG`: Nigeria; `KE`: Kenya; `ET`: Ethiopia; `GH`: Ghana; `TZ`: Tanzania; `CI`: Côte d'Ivoire; `CD`: Democratic Republic of the Congo; `AO`: Angola; `UG`: Uganda; `MZ`: Mozambique; `CM`: Cameroon; `IN`: India; `PK`: Pakistan; `BD`: Bangladesh; `IR`: Iran; `MM`: Myanmar; `AF`: Afghanistan; `NP`: Nepal; `MX`: Mexico; `CA`: Canada; `GT`: Guatemala; `HT`: Haiti; `DO`: Dominican Republic; `HN`: Honduras; `CU`: Cuba; `KP`: North Korea; `TW`: Taiwan; `SG`: Singapore; `HK`: Hong Kong (whole territory; single region); `ID`: Indonesia; `PH`: Philippines; `VN`: Vietnam; `TH`: Thailand; `MY`: Malaysia; `KH`: Cambodia; `BR`: Brazil; `CO`: Colombia; `AR`: Argentina; `PE`: Peru; `CL`: Chile; `VE`: Venezuela. | `"JP"` \| `"world"` \| `"US"` \| `"CN"` \| `"DE"` \| `"FR"` \| `"GB"` \| `"IT"` \| `"ES"` \| `"PL"` \| `"NL"` \| `"BE"` \| `"PT"` \| `"CZ"` \| `"SE"` \| `"AT"` \| `"CH"` \| `"DK"` \| `"FI"` \| `"KR"` \| `"RU"` \| `"SA"` \| `"EG"` \| `"AE"` \| `"DZ"` \| `"MA"` \| `"IQ"` \| `"QA"` \| `"KW"` \| `"JO"` \| `"BH"` \| `"ZA"` \| `"NG"` \| `"KE"` \| `"ET"` \| `"GH"` \| `"TZ"` \| `"CI"` \| `"CD"` \| `"AO"` \| `"UG"` \| `"MZ"` \| `"CM"` \| `"IN"` \| `"PK"` \| `"BD"` \| `"IR"` \| `"MM"` \| `"AF"` \| `"NP"` \| `"MX"` \| `"CA"` \| `"GT"` \| `"HT"` \| `"DO"` \| `"HN"` \| `"CU"` \| `"KP"` \| `"TW"` \| `"SG"` \| `"HK"` \| `"ID"` \| `"PH"` \| `"VN"` \| `"TH"` \| `"MY"` \| `"KH"` \| `"BR"` \| `"CO"` \| `"AR"` \| `"PE"` \| `"CL"` \| `"VE"` \| an array of those | `"US"` |
| `zoomOnSelect` | Whether the map zooms when a region is selected in its linked chart. | `boolean` \| `number` | `true` |

```json
"chartMap": {
  "i": 1,
  "mapType": ["JP", "CN"],
  "defaultVisible": 1,
  "zoomOnSelect": false
}
```


## CSV

The first row is the header. Column 0 is always a date (`YYYY-MM-DD`), the following columns are the chart data (`chart1`, `chart2`, …), and the last column is the count. An empty count cell, or a count cell that is not a number, counts as 1. When `common.cntColumnValue` is set, the count column is not read.
