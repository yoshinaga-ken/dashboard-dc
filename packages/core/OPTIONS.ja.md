# DcChartDashBoardデータオプションリファレンス

`DcChartDashBoard` はチャートデータオプション`{baseUrl}/{data}.options.json` を読み込み、ダッシュボードの各チャートの表示をカスタマイズできます。

データは同じ名前の CSV（または `data.url`）を読んでボードを組みます。見本は [`apps/docs/public/data/test-drink.ja.options.json`](../../apps/docs/public/data/test-drink.ja.options.json) です。

## トップレベル

| 名前 | 説明                                                                                           | タイプ           | デフォルト |
| --- |------------------------------------------------------------------------------------------------|------------------| --- |
| `title` | チャートデータのタイトル。                                                                     | `string`         | データセット名 |
| `locale` | UIの表示言語。次の値を設定できます。<br>`en`（英語）、`ja`（日本語）<br>`zh`（中国語・簡体字）、`ko`（韓国語）<br>`es`（スペイン語）、`fr`（フランス語）、`de`（ドイツ語）、`it`（イタリア語）、`pt`（ポルトガル語）<br>`ru`（ロシア語）、`ar`（アラビア語）、`id`（インドネシア語）、`hi`（ヒンディー語）。未指定時はブラウザーの `navigator.language` から判定し、対応する言語がない場合は英語。 | `"en"` \| `"ja"` \| `"zh"` \| `"ko"` \| `"es"` \| `"fr"` \| `"de"` \| `"it"` \| `"pt"` \| `"ru"` \| `"ar"` \| `"id"` \| `"hi"` | `navigator.language` に対応する locale（未対応は `"en"`） |
| [`data`](#data) | チャートデータ(CSV)の場所。後述。                                                              | `object`         | `url` 省略時は `/data/{name}.csv` |
| [`layout`](#layout) | 各パネルのレイアウト。編集後は localStorage の配置が優先されるのでこれは初期レイアウト。後述。 | `object`         | なし |
| [`common`](#common) | 共通のオプション。単位、集計、スタック、フィルタ操作。後述。                                   | `object`         | なし |
| `chartDate` `chartYear` `chartMonth` `chartSeason` `chartWeek` | 日付系チャート(日付・年・月・季節・曜日）の設定。<BR>対応する CSV 列は 0 番目。                | `object`         | 各チャートの既定。後述 |
| [`chart1` … `chart23`](#各チャートのオプション) | 各チャートの設定。<BR>対応する CSV 列は 1 番目以降。                                           | `object`         | 各チャートの既定。後述 |
| [`chartTube`](#charttube) | YouTube パネル。パネル ID は `tube`。                                                          | `object`         | パネルはあり、初期状態は非表示 |
| [`chartMap`](#chartmap) | 地図パネル。パネル ID は `map`。都道府県や国の集計を色で塗るコロプレスマップ。                                | `object`         | 未指定ならパネルは作らない |

## data

CSV の取得先です。`url` を省略すると、同じサイトにある `/data/{name}.csv` を読みます。`url` を書くと、`Google スプレッドシート`か、`外部のCSV` からデータを取ります。`format.type` は現在 `csv` だけです。

- **Google スプレッドシート** 

共有用の編集 URL をそのまま指定できます。`{DOCUMENT_ID}` は、スプレッドシートの URL に含まれる ID です。シートは「リンクを知っている全員」が閲覧できる状態にしてください。

```json
"data": {
  "url": "https://docs.google.com/spreadsheets/d/{DOCUMENT_ID}/edit?usp=sharing",
  "format": { "type": "csv" }
}
```

- **外部のCSV**

外部 URL はブラウザが直接取りに行きます。配信側が `Access-Control-Allow-Origin` を返さないと、CORS エラーになりデータを読めません。そのときは、CSV を同じサイトに置いて `url` を省略するか、コンポーネントの `fetchCsv` で自前のサーバー経由にしてください。
`/` で始まるパスの場合は、同じサイトのファイルです。

```json
"data": {
  "url": "https://example.com/sales.csv",
  "format": { "type": "csv" }
}
```

## layout

| 名前 | 説明 | タイプ | デフォルト |
| --- | --- | --- | --- |
| `height` | ドック領域の高さ。画面高に対するパーセント。`200` も `"200%"` も 200。0 以下や解釈できない値は既定に戻る。 | `number` \| `string` | `100` |
| `saveStorageKey` | レイアウトを保存する localStorage のキー。`${d}` はデータセット名。`""` または `false` で保存しない。 | `string` \| `false` | `dashboard-dc/data=${d}` |
| [`panels`](#panels) | 画面上の全チャートパネル（日付系・chart1〜N・YouTube・地図など）を、どこに・どの大きさで並べるかの初期レイアウト。ドラッグで並べ替えた結果は localStorage に保存され、同じ配置の保存があるときはそちらが優先される。 | `array` | なし。未指定の表示パネルは末尾に全幅で追加 |

- **panels**

ダッシュボード全体のパネル配置です。どのチャートを横並び／縦並びにし、どこをタブにするかを、パネル ID と分割コンテナ（`row` / `column` / `tabs`）の入れ子で定義します。

| 要素 | 記述形式 | 説明 |
| --- | --- | --- |
| **単一パネル** | `"chart1"` または `{"panel": "chart1", "size": 20}` | パネルIDを指定します（`date`, `year`, `month`, `season`, `week`, `chart1`〜`chart23` など）。サイズ比を指定する場合はオブジェクト形式にします。 |
| **行分割 (横並び)** | `{"row": [ ... ], "size": 40}` | 子要素を**横方向（水平）**に並べます。 |
| **列分割 (縦並び)** | `{"column": [ ... ], "size": 60}` | 子要素を**縦方向（垂直）**に並べます。 |
| **タブグループ** | `{"tabs": ["month", "season"], "active": "month"}` | 複数パネルを同一枠内の**タブ切り替え**で配置します。`active` で初期表示タブを指定できます。 |
| **サイズ比率** | `"size": 数値` | 同じ階層（兄弟要素）内での大きさの比率（パーセントまたは相対比率）。省略時は `1`。 |

- **未定義パネルの配置**: 表示対象なのに `panels` に含まれていないパネルは、レイアウトの末尾に全幅で自動追加されます。
- **配置の省略記法**: 最上位の配列や入れ子の配列は、向き（行/列）を交互に分割します（先頭の配列は上から下へ縦分割）。

手書きで `panels` を組み立てるより、デモページでパネルを並べ替えたあと、JSON エディタの「レイアウトを保存」を使う方が簡単です。現在のドック配置が `layout.panels` に書き込まれ、`layout` がクリップボードにもコピーされます。それを options.json に貼れば初期レイアウトになります。

## common

| 名前 | 説明                                                                                                                                                                                                                                                                            | タイプ | デフォルト |
| --- |---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------| --- | --- |
| `cntColumn` | カウント列の位置。                                                                                                                                                                                                                                                              | `number` | 最終列 |
| `cntColumnValue` | 整数を指定すると CSV のカウント列を読まず、全行その値にする。                                                                                                                                                                                                                   | `number` | なし |
| `stackedBarChart.columns` | スタックバーチャートの、スタック対象カラム。                                                                                                                                                                                                                                    | `number` \| `number[]` | `[4, 5]` |
| `stackedBarChart.filterLinkedColumns` | スタックバーチャートの、スタック対象カラム(フィルタ選択項目のみ積み上げるタイプ)。                                                                                                                                                                                              | `number` \| `number[]` | `[1]` |
| `stackedBarChart.emptyFilterSeries` | スタックバーチャートの、filterLinkedColumnsのカラムのスタックの時、フィルタが0件の時のスタックバーの表示設定。<br>- total: 合計 1 系列（凡例は total）。都道府県のように項目数が多い列の描画コストを避ける<br>- all: 全ユニーク項目をスタック系列とする（columns と同じ積み方） | `"total"` \| `"all"` | `"total"` |
| `stackedBarChart.defaultColumn` | スタックバーチャートの、初期選択列。                                                                                                                                                                                                                                            | `number` | `5` |
| `showStackSelector` | <img src="/img/docs/showStackSelector.png" width="140" alt=""> <br>スタックバーチャートの時の、パネルのヘッダへのスタック選択UIを集計ボタンの横に表示。                                                                                                                         | `boolean` \| `number` | `false` |
| `valueName` | 集計値の表示名。方式別の `aggregation.labels` に name が無いときに使う。                                                                                                                                                                                                        | `string` | `""` |
| `valueUnit` | 集計値の単位。方式別の `aggregation.labels` に unit が無いときに使う。                                                                                                                                                                                                          | `string` | `""` |
| `aggregation.initial` | 初期の集計方式。`sum` / `count` / `avg`。ツールバーがあるとき URL の `value_reduce` が優先。`avg` は `modes` に含まれるときだけ。                                                                                                                                               | `string` | `sum` |
| `aggregation.modes` | <img src="/img/docs/aggregation.modes.png" width="140" alt=""> <br>ツールバーに出す集計方式。表示順がクリック順。2 未満なら UI を出さない。                                                                                                                                     | `("sum" \| "count" \| "avg")[]` | なし |
| `aggregation.syncOrder` | 真のとき、他のチャートの並びが valueDesc / valueAsc に変更されたら、集計方法を sum、それ以外は countに自動変更する。チャート側に `aggregation` があるパネルは切り替わらない。                                                                                                   | `boolean` \| `number` | `false` |
| `aggregation.labels` | <img src="/img/docs/ja/aggregation.labels.ja.png" width="240" alt=""> <br>集計方式ごとの表示ラベルを `{ name?, unit? }`で定義。<br>例："sum": { "name": "売上本数", "unit": "万本" }なら表示は　"売上本数 12,300万本" になる。                                                  | `object` | なし |
| `chartFilterSelectionSingle` | 真のときはクリックで単一選択、長押しで追加。偽のときはその逆。                                                                                                                                                                                                                  | `boolean` \| `number` \| `string` | `true` |
| `mouseLongClickDuration` | 長押しとみなすまでのミリ秒。0 以下や非数は既定に戻る。                                                                                                                                                                                                                          | `number` | `300` |
| `imageSize` | 行チャートの画像高さ。20〜256 に丸める。チャート側の指定が優先される。                                                                                                                                                                                                          | `number` | `27` |
| `showOptionsEditor` | <img src="/img/docs/showOptionsEditor.png" width="140" alt=""> <br>パネルの表示切替の左に、この options.json を編集するボタンを出す。<br> **JSONOptionsEditor** <img src="/img/docs/ja/OptionsEditor.ja.png" width="140" alt="">                                                | `boolean` \| `number` | `true` |


## 各チャートのオプション

共通のキー:

| 名前 | 説明                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | タイプ                                                     | デフォルト                                                                                            |
| --- |---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| `name` | チャートのパネルタイトル。空なら CSV ヘッダより決定する。                                                                                                                                                                                                                                                                                                                                                                                                                                                           | `string`                                                   | CSV ヘッダ                                                                                            |
| `i` | 参照する CSV 列。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | `number`                                                   | 日付系チャートは `0`固定。chart1〜N は `1`〜N                                                         |
| `exclude` | 真ならチャートの存在を除外する。CSVのこのカラムのデータも読み込まない、チャート作らない。                                                                                                                                                                                                                                                                                                                                                                                                                           | `boolean` \| `number`                                      | `false`                                                                                               |
| `defaultVisible` | チャートのパネルの初期表示状態。※パネル表示設定は localStorage に保存されるのでこれは初期表示状態。                                                                                                                                                                                                                                                                                                                                                                                                                 | `boolean` \| `number`                                      | 次元・日付・年・月・曜日は `true`。季節と chart8 以降は `false`                                       |
| [`chartType`](#charttype) | チャート種別。各種別の特色と見本は後述。<br>`barNS` はスタックのないバーチャート。日付パネルでこれ以外を指定したときは、そのパネルの既定種別のまま。                                                                                                                                                                                                                                                                                                                                                                | `"row"` \| `"bar"` \| `"barNS"` \| `"pie"` \| `"sunburst"` | 日付は `date`。年・月・曜日は `bar`。季節は `pie`。chart1・chart2 は `row`。chart3 以降は `bar`       |
| `aggregation` | <img src="/img/docs/chart.aggregation.png" width="100" alt=""> <br>このチャートだけの集計方式。`sum` / `count` / `avg`。指定したときは `common.aggregation.initial`、ツールバー、`aggregation.syncOrder` の切り替えより優先し、この方式で固定する。                                                                                                                                                                                                                                                                 | `"sum"` \| `"count"` \| `"avg"` | なし。ボード全体の集計方式に従う |
| `options` | チャート種別ごとのオプション。<BR>- `pie` : `width` / `height`。<BR>- `sunburst`: `width` / `height` / `keyIndex`（例"$9/$11"や "$season/$6"）/ `legend` (例 {x:10,y:30})。<BR>- `bar`: `barWidth`。                                                                                                                                                                                                                                                                                                                | `object`                                                   | pie と sunburst は、`width` / `height` を書いた辺はそのピクセル。書いていない辺はパネル内に合わせる。 |
| `display` | UI表示タイプ。<br>- "none": 全て非表示。チャートは生成しない（画像PATH・ID等、他チャートから参照する隠しデータを保持するカラムのチャートで使用）                                                                                                                                                                                                                                                                                                                                                                    | `"all"` \| `"none"`                                        | `"all"`                                                                                               |
| `showLegend` | <img src="/img/docs/showLegend.png" width="140" alt=""> <br>スタックバーチャートの時の、凡例の表示。真のときは凡例を横並びで左余白に収める。下にはみ出す件数のときは列を増やし、列の間隔は1文字分にして、`margin.left` をその幅にする。                                                                                                                                                                                                                                                                             | `boolean` \| `number`                                      | 日付・年・月と chart1〜chart7 は `true`。季節・曜日と chart8 以降は `false`                           |
| `showStackSelector` | <img src="/img/docs/chart.showStackSelector.png" width="140" alt=""> <br>スタックバーチャートの時の、パネルのヘッダへのスタック選択UIの表示。                                                                                                                                                                                                                                                                                                                                                                                                                                                | `boolean` \| `number`                                      | 日付・年・月・曜日・chart3・chart6・chart7 は `true`。それ以外は `false`。`pie` / `sunburst` / `barNS` / `row` は未指定で常に `false` |
| `showLabelFilter` | <img src="/img/docs/showLabelFilter.png" width="140" alt=""> <br>行・棒・円・サンバーストの、項目名で表示を絞り込む入力欄。真のときはパネルヘッダに漏斗ボタンを出す。キーワードに合わない項目だけを、そのチャート上で隠す。空白区切りは OR。正規表現も使える。他チャートの選択フィルタは変えない。日付チャートでは無視する。                                                                                                                                                                                        | `boolean` \| `number` | `false` |
| `margins` | チャートの余白。凡例表示などがある時に調整する。                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | `number` \| `{ top?, right?, bottom?, left? }`             | 棒は `16,12,72,48`。積み上げは `36,12,72,48`。日付は `16,16,64,48`。行は `0,4,10,4`                   |
| `elasticY` | 棒の Y 軸をフィルタに合わせて伸ばす。真のときは伸縮し、偽のときは固定する。                                                                                                                                                                                                                                                                                                                                                                                                                                         | `boolean` \| `number` \| `string`                          | `true`                                                                                                |
| [`order`](#order-と-ordercycle) | 初期の並び。未指定のときは、`orderCycle` が配列ならその先頭、そうでなければ既定サイクルの先頭。                                                                                                                                                                                                                                                                                                                                                                                                                     | `OrderKey`                                                 | 行は `valueDesc`。棒は `keyAsc`                                                                       |
| [`orderCycle`](#order-と-ordercycle) | <img src="/img/docs/orderCycle.png" width="140" alt=""> <br>並び替えボタンと、ボタンを押したときの切り替え順。行チャートと棒チャートだけ。真のときはボタンを出し、行は `["valueDesc", "dateAsc", "keyAsc"]`、棒は `["keyAsc", "valueDesc"]` で切り替える。偽のときはボタンを出さず並びを固定する。配列のときはその順。                                                                                                                                                                                              | `boolean` \| `number` \| `OrderKey[]`                      | 行は `false`。棒は `true`                                                                             |
| `scale` | x軸のラベルのスケール設定（グルーピング単位）。<br>年齢等ユニークなデータの項目が多い場合これで少なくする事ができる。<BR>例: scale:10なら、12,13-> 10, 20,25,28-> 20。<br>`chartDate` では、棒1本にまとめる期間。<br>`"year"` は年、`"month"` は月、`"day"` は日（既定）、`"week"` は週（月曜始まり）。<br>`"N months"` は何か月、`"N weeks"` は何週、`"N days"` は何日、`"N years"` は何年。<br>期間を大きくすると棒が減り、太くなって選びやすくなる。棒の値は、その期間の行をこのチャートの集計方式でまとめた値。 | `number` \| `string`。`chartDate` は `"year"` \| `"month"` \| `"day"` \| `"week"` \| `"N months"` \| `"N weeks"` \| `"N days"` \| `"N years"` | なし |
| `keyLabelTemplate` | x軸ラベルの表示をテンプレート書式で指定。<br>変数:`${scaleVal}`、`${val}`、`${d[n]}`、`d3` と `dateFormat` も使える。<br>例: "${scaleVal}代"` → "30代","40代","50代"<br>例: "${d[6]}:(…${d[5].substr(-2)})" → "学名C(…23)","学名B(…34)"<br>- 日付チャート: "${dateFormat(scaleVal, 'YYYY-MM')}年"。指定時は `keyLabelFormatDate` より優先する。                                                                                                                                                                     | `string`                                                   | なし                                                                                                  |
| `keyLabelFormatDate` | 日付チャートの x軸ラベルを日付書式で指定。<br>`YYYY` `YY` `MM` `DD` `M` `D` 等が使用可能。<br>例: "YYYY-MM"なら"2022-10-12"は"2022-10"。                                                                                                                                                                                                                                                                                                                                                                            | `string`                                                   | `YYYY-MM-DD`                                                                                          |
| `valueLabelTemplate` | y軸の集計値の表示をテンプレート書式で指定。バー上、行の数値、ツールチップ、Y 軸目盛り。変数:`${val}` と d3。<br>例: "${val}Kg" → "30Kg","40Kg","5Kg"<br>例: "${d3.format('.1f')(val)}Kg" → "30.2Kg","40.4Kg","5.5Kg"<br>`""`（空文字）は値ラベルを非表示。ツールチップと Y 軸目盛りは既定の数値のまま。                                                                                                                                                                                                             | `string`                                                   | なし                                                                                                  |
| `valueLabelType` | 日付棒・棒・積み上げ棒の、値ラベルの表示。<BR>`"none"` は非表示、`"all"` は全て、`"min"` は最小だけ、`"max"` は最大だけ、`"minMax"` は最小と最大だけ。                                                                                                                                                                                                                                                                                                                                                              | `"none"` \| `"all"` \| `"min"` \| `"max"` \| `"minMax"`    | 日付棒は `"minMax"`。棒と積み上げ棒は `"all"`                                                         |
| `unit` | チャートの参照するCSVのカラムのデータがindexの場合の参照する配列。<br>例: `["不明", "♂男", "♀女"]`なら、CSVが0なら"不明"、1なら"♂男"、2なら"♀女"の表示になる                                                                                                                                                                                                                                                                                                                                                    | `string[]` \| null                                         | なし                                                                                                  |
| [`imagePath`](#imagepath) | 行チャートのレコードに対応したサムネイル画像のパス。ディレクトリ、ファイル、`${...}` テンプレート、キーワード `"info"` のいずれかで指定。未指定・`null`・空文字は描画しない。                                                                                                                                                                                                                                                     | `string` \| null                                           | `null`                                                                                                |
| `imageExt` | ディレクトリ指定の `imagePath` に付ける拡張子。先頭の `.` は除く。行チャート以外では使わない。                                                                                                                                                                                                                                                                                                                                                                                                                      | `string`                                                   | `jpg`                                                                                                 |
| `imagePathColumn` | 行チャートのレコードに対応したサムネイル画像のURLが入った CSV 列。セルが `http://`、`https://`、`data:` で始まるとき、`imagePath` よりこちらを優先。                                                                                                                                                                                                                                                                                                                                                                | `number` \| `string` | なし                                                                                                  |
| `imageLink` | 行チャートのサムネイルをクリックしたときの URLテンプレート書式で指定します。<br>`${}` の中は JavaScript として展開されます。使える変数は`d[N]` でCSVのN番カラムに対応します。`d.key` は行のキーです。<br>例: `"http://www.inaturalist.org/observations/${d[10]}"`<br>例: `"https://ja.wikipedia.org/wiki/${d.key.replace(/(.+)_(.+)/, '$2')}"`                                                                                                                                                                      | `string` | `https://ja.wikipedia.org/wiki/{キー}`                                                                |
| `imageTooltip` | 行チャート画像ホバー時のツールチップ。未指定は非表示。`"img"` はアイテム名と画像のみ。`"all"` は詳細表も表示。行チャート以外では使わない。                                                                                                                                                                                                                                                                                                                                                                          | `"img"` \| `"all"` | なし（非表示） |
| `imageSize` | 行チャートの画像高さ。20〜256 に丸める。                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | `number` | `27`                                                                                                  |

日付チャートの範囲ブラシはオプションでは指定しない。パネルヘッダの「範囲」ボタンで ON/OFF する。

## chartType

チャートの描画種別です。日付パネルで `row` / `bar` / `barNS` / `pie` / `sunburst` 以外を指定したときは、そのパネルの既定種別のままです。

|                                           | 値 | 特色 | 既定で使うパネル |
|-------------------------------------------| --- | --- | --- |
| ![row](/img/docs/ja/row.ja.png)              | `row` | 横棒の行チャート。項目名と集計値を一覧し、サムネイル（`imagePath`）を付けられる。都道府県や商品名など、ラベルと画像付きの一覧向き。 | chart1・chart2 |
| ![bar](/img/docs/ja/bar.ja.png)              | `bar` | 縦棒チャート。`common.stackedBarChart` の対象列では積み上げ棒になり、凡例とスタック選択 UI で内訳を切り替えられる。 | 年・月・曜日、chart3 以降 |
| ![barNS](/img/docs/ja/barNS.ja.png)          | `barNS` | スタックのない縦棒チャート（Non-Stacked）。各項目を 1 本の棒で比較する。 | （明示指定時） |
| ![pie](/img/docs/ja/pie.ja.png)              | `pie` | 円／ドーナツチャート。少数カテゴリの割合比較向き。 | 季節 |
| ![sunburst](/img/docs/ja/sunburst.ja.png) | `sunburst` | 階層リングチャート。`options.keyIndex`（例 `"$9/$11"` や `"$season/$6"`）で親子の列を指定し、内側と外側で階層を表示する。 | （明示指定時） |

## imagePath

行チャート（`chartType` が `row`）のレコードに対応するサムネイル画像のパスです。行チャート以外では無視します。

未指定、`null`、空文字のときは画像を描画しません。

サムネイル画像をクリックすると `imageLink`

指定の形は次の4つです。`imagePathColumn` のセルが `http://`、`https://`、`data:` で始まるときは、`imagePath`の設定よりその URL が優先されます。

| 形               | 条件 | 画像 URL                                                                                                                                                                                                                                                               |
|------------------| --- |------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ディレクトリ     | `${` を含まず、末尾が拡張子でない | `{imagePath}/{キー}.{imageExt}`の書式の画像が表示されます。<br>ディフォルトの画像拡張子は`jpg` です。変更する場合は `imageExt` で指定します。<br>例:"imagePath": "/img/products"                                                                                       |
| ファイル         | `${` を含まず、末尾が `.拡張子` | そのパスの画像が表示されます。<br>例:"imagePath": "/img/product.jpg"                                                                                                                                                                                                   |
| テンプレート書式 | `${` を含む | `${...}` の中をJavaScript として展開したPATHの画像が表示されます。<br>使える変数は`d[N]` でCSVのN番カラムに対応します。<br>例:"imagePath": "https://upload.wikimedia.org/wikipedia/${d[16]}"<br>例:"imagePath": "/img/products/${d[1].replace(/(.+)_(.+)/, '$2')}.jpg" |
| キーワード        | `"info"` | Lucide の info アイコン（円＋i）を表示します。ツールチップにはこのアイコン画像は出しません。<br>例: `"imagePath": "info"` |


## order と orderCycle

指定できる並び順は次の6種類です。

| 値 | 並び順 |
| --- | --- |
| `keyAsc` | Key の昇順 |
| `keyDesc` | Key の降順 |
| `valueDesc` | 集計値の大きい順 |
| `valueAsc` | 集計値の小さい順 |
| `dateAsc` | 日付の古い順 |
| `dateDesc` | 日付の新しい順 |

`orderCycle` は並び替えボタンと、ボタンを押したときの切り替え順です。対象は行チャートと棒チャートです。未指定のときは、行チャートが `false`、棒チャートが `true` です。

| 値 | ボタン | サイクル |
| --- | --- | --- |
| 未指定 | 行は非表示。棒は表示 | 表示するときは、下の既定サイクル |
| 真 | 表示 | チャート種別の既定サイクル |
| 偽 | 非表示。並びは固定 | 使わない |
| `OrderKey[]` | 表示 | 指定した順。2個以上で、重複がないときだけ。それ以外はボタン非表示 |

真のときの既定サイクルは次のとおりです。

- 行チャート: `["valueDesc", "dateAsc", "keyAsc"]`
- 棒チャート: `["keyAsc", "valueDesc"]`

配列以外の文字列はボタンを出しません。

初期の並びは、次の順で決めます。偽のときや、不正な値のときも、この並びで固定します。

1. `order`
2. `orderCycle` が配列で、先頭が `OrderKey` のとき、その先頭
3. 既定サイクルの先頭

配列以外の文字列や、要素が1個、重複、`OrderKey` 以外を含む配列はボタンを出しません。配列の先頭が `OrderKey` なら、`order` が無いときの初期並びはその先頭です。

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

`chart4` は指定した順でボタンを切り替え、初期は `keyAsc` です。`chart5` はボタンを出さず、`dateAsc` で固定します。省略した行チャートはボタンを出さず `valueDesc` で固定します。省略した棒チャートは `keyAsc` → `valueDesc` でボタンを出します。真を指定した行チャートは `valueDesc` → `dateAsc` → `keyAsc`、真を指定した棒チャートは `keyAsc` → `valueDesc` です。

## chartTube

チャート連動の YouTube 再生パネルです。パネル ID は `tube` です。

![YouTube パネル](/img/docs/chartTube.png)

- **URL 入力**: YouTube の動画 URL をペーストすると、その動画を再生します。
- **検索結果の再生ボタン（▶ 1, ▶ 2, …）**: チャートで項目をフィルタすると、`searchPrefix` と選択項目で YouTube 検索し、ヒットした動画を番号ボタンで切り替え再生できます。
- **自動**: オンのとき、チャートのフィルタ変更に合わせて動画を自動で切り替えます。検索時は先頭結果を再生します。`filterPlayVideoColumn` があるときは、自動がオフでもその列の動画を再生します。
- **外部リンク**: 現在の検索クエリで YouTube の検索結果ページを別タブで開きます。

URL と自動のオンオフは、データセットごとに localStorage へ保存します。

| 名前 | 説明 | タイプ | デフォルト |
| --- | --- | --- | --- |
| `exclude` | 真なら YouTube パネルを作らない。`chartTube` 自体が未指定のときは 1。 | `boolean` \| `number` | 未指定の `chartTube` は `1`、あるときは `0` |
| `defaultVisible` | 初期表示。localStorage のドック配置があるときはそちらが優先される。 | `boolean` \| `number` | `0`（非表示） |
| `searchPrefix` | YouTube 検索の先頭に付ける語。この語と、チャートで選んだ項目をつないで検索する。 | `string` | `""` |
| `youtubeApiKey` | 検索に使う YouTube Data API のキー。未指定または空文字は検索しない。列指定の再生には使わない。 | `string` | `""`（検索しない） |
| `filterPlayVideoColumn` | フィルタ時に再生する YouTube 動画の CSV 列。セルが動画 ID または YouTube URL のとき再生する。未指定のときは `searchPrefix` と選択項目で検索し、自動再生がオンなら先頭を再生する。 | `number` | なし |
| `searchTriggerColumns` | どのカラムのチャートでフィルタしたときに YouTube 検索するか。日付系は 0、chart1 以降は 1 以降。空配列は検索しない。 | `number[]` | 日付系以外の全部 |

```json
"chartTube": {
  "defaultVisible": 1,
  "searchPrefix": "ゲーム機",
  "youtubeApiKey": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
```


## chartMap

地図パネルです。パネル ID は `map` なので、`layout.panels` に `"map"` を書けます。指定した CSV 列の領域名ごとに集計し、都道府県、国、米国の州、中国大陸の省級行政区、またはヨーロッパ・韓国・ロシア・中東・アフリカ・南アジア・東アジア・東南アジア・北中米・カリブ海・南米各国の地域を色の濃淡で塗ります。領域をクリックすると、同じ列のチャートを絞り込みます。既定ではその選択領域へ地図がズームしますが、`zoomOnSelect` を `false` にすると現在の表示範囲を保ちます。ほかのチャートのフィルタも色に反映されます。

ヨーロッパの例では、`mapType: ["DE", "FR", "GB", "IT", "ES", "PL", "NL", "BE", "PT", "CZ", "SE", "AT", "CH", "DK", "FI"]` を指定します。

| `mapType: "world"`（国） | `mapType: "US"`（州とワシントンD.C.） | `mapType: "JP"`（都道府県） | `mapType: "CN"`（中国大陸の地域） | ヨーロッパ各国 |
| --- | --- | --- | --- | --- |
| <img src="/img/docs/chartMap-world.png" width="140" alt="地図パネル（世界）"> | <img src="/img/docs/chartMap-us.png" width="140" alt="地図パネル（米国）"> | <img src="/img/docs/chartMap-japan.png" width="140" alt="地図パネル（日本）"> | <img src="/img/docs/chartMap-cn.png" width="140" alt="地図パネル（中国）"> | <img src="/img/docs/chartMap-europe.png" width="140" alt="地図パネル（ヨーロッパ）"> |

| 名前 | 説明 | タイプ | デフォルト |
| --- | --- | --- | --- |
| `i` | 領域名が入っている CSV 列。この列のチャートとフィルタを同期する。 | `number` | `1` |
| `exclude` | 真なら地図パネルを作らない。`chartMap` 自体が未指定のときは 1。 | `boolean` \| `number` | 未指定の `chartMap` は `1`、あるときは `0` |
| `defaultVisible` | 初期表示。localStorage のドック配置があるときはそちらが優先される。 | `boolean` \| `number` | `0`（非表示） |
| `mapType` | 地図に描画する国・地域コード（Region Code）を指定します。コードを1つ、または配列で指定できます。`world`: 世界の国、`US`: 米国、`JP`: 日本、`CN`: 中国、`DE`: ドイツ、`FR`: フランス、`GB`: 英国、`IT`: イタリア、`ES`: スペイン、`PL`: ポーランド、`NL`: オランダ、`BE`: ベルギー、`PT`: ポルトガル、`CZ`: チェコ、`SE`: スウェーデン、`AT`: オーストリア、`CH`: スイス、`DK`: デンマーク、`FI`: フィンランド、`KR`: 韓国、`RU`: ロシア、`SA`: サウジアラビア、`EG`: エジプト、`AE`: UAE（アラブ首長国連邦）、`DZ`: アルジェリア、`MA`: モロッコ、`IQ`: イラク、`QA`: カタール、`KW`: クウェート、`JO`: ヨルダン、`BH`: バーレーン、`ZA`: 南アフリカ、`NG`: ナイジェリア、`KE`: ケニア、`ET`: エチオピア、`GH`: ガーナ、`TZ`: タンザニア、`CI`: コートジボワール、`CD`: コンゴ民主共和国、`AO`: アンゴラ、`UG`: ウガンダ、`MZ`: モザンビーク、`CM`: カメルーン、`IN`: インド、`PK`: パキスタン、`BD`: バングラデシュ、`IR`: イラン、`MM`: ミャンマー、`AF`: アフガニスタン、`NP`: ネパール、`MX`: メキシコ、`CA`: カナダ、`GT`: グアテマラ、`HT`: ハイチ、`DO`: ドミニカ共和国、`HN`: ホンジュラス、`CU`: キューバ、`KP`: 北朝鮮、`TW`: 台湾、`SG`: シンガポール、`HK`: 香港（全域・1領域）、`ID`: インドネシア、`PH`: フィリピン、`VN`: ベトナム、`TH`: タイ、`MY`: マレーシア、`KH`: カンボジア、`BR`: ブラジル、`CO`: コロンビア、`AR`: アルゼンチン、`PE`: ペルー、`CL`: チリ、`VE`: ベネズエラ。 | `"JP"` \| `"world"` \| `"US"` \| `"CN"` \| `"DE"` \| `"FR"` \| `"GB"` \| `"IT"` \| `"ES"` \| `"PL"` \| `"NL"` \| `"BE"` \| `"PT"` \| `"CZ"` \| `"SE"` \| `"AT"` \| `"CH"` \| `"DK"` \| `"FI"` \| `"KR"` \| `"RU"` \| `"SA"` \| `"EG"` \| `"AE"` \| `"DZ"` \| `"MA"` \| `"IQ"` \| `"QA"` \| `"KW"` \| `"JO"` \| `"BH"` \| `"ZA"` \| `"NG"` \| `"KE"` \| `"ET"` \| `"GH"` \| `"TZ"` \| `"CI"` \| `"CD"` \| `"AO"` \| `"UG"` \| `"MZ"` \| `"CM"` \| `"IN"` \| `"PK"` \| `"BD"` \| `"IR"` \| `"MM"` \| `"AF"` \| `"NP"` \| `"MX"` \| `"CA"` \| `"GT"` \| `"HT"` \| `"DO"` \| `"HN"` \| `"CU"` \| `"KP"` \| `"TW"` \| `"SG"` \| `"HK"` \| `"ID"` \| `"PH"` \| `"VN"` \| `"TH"` \| `"MY"` \| `"KH"` \| `"BR"` \| `"CO"` \| `"AR"` \| `"PE"` \| `"CL"` \| `"VE"` \| それらの配列 | `"US"` |
| `zoomOnSelect` | 連動チャートで領域を選択したときに、地図をその領域へズームするか。 | `boolean` \| `number` | `true` |

```json
"chartMap": {
  "i": 1,
  "mapType": ["JP", "CN"],
  "defaultVisible": 1,
  "zoomOnSelect": false
}
```

## CSV

1 行目がヘッダです。0 列目は日付固定(YYYY-MM-DD)、1列目から各チャートのデータ(`chart1`,`chart2` …)、最後がカウント、という並びです。カウントセルが空や数値でないときは 1 として数えます。`common.cntColumnValue` があるときはカウント列を読みません。
