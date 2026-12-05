[English](./README.md) | **日本語**

# 📊Dimensional chart Dashboard library

- **サポート**: <img src="https://github.com/yoshinaga-ken/dashboard-dc/raw/main/apps/docs/public/img/icon/react-icon.svg" alt="" width="16" height="16" valign="middle"> React | <img src="https://github.com/yoshinaga-ken/dashboard-dc/raw/main/apps/docs/public/img/icon/vue-icon.svg" alt="" width="16" height="16" valign="middle"> Vue

![IMG](https://github.com/yoshinaga-ken/dashboard-dc/raw/main/apps/docs/public/img/docs/ja/dashboard-dc-demo-1.ja.gif)

- <a href="https://yoshinaga-ken.github.io/dashboard-dc/demo" style="font-size:1.5em;font-weight: bold">ライブデモ</a>

## ✨ Features

`DcChartDashBoard` は、**複数のチャートを連動させ、多次元データをインタラクティブに探索できる、シンプルなダッシュボードライブラリ**です。

チャートをクリックしたり、条件を絞り込んだりすることで、関連するチャートもリアルタイムに変化します。利用者はさまざまな視点からデータを比較・分析しながら、[新たな発見や疑問を自ら見いだす](https://qiita.com/yottushy75/items/ed72e0fa488bffd88940)ことができます。
フレームワークに依存しないコアを中心に、Vue 3 / React のアダプタを提供する構成となっており、各種Webアプリケーションに組み込んで利用できます。機能の詳細は[Document](https://yoshinaga-ken.github.io/dashboard-dc/)をご確認ください。

| 機能 | 概要                                                                                                          |
|---|---------------------------------------------------------------------------------------------------------------|
| 📊 **Multi-dimensional Analysis** | dc.js による多次元データの分析・可視化                                                                        |
| ⚡ **Client-side Crossfiltering** | Crossfilter による高速なブラウザ内集計・絞り込み                                                              |
| 🔍 **Interactive Data Exploration** | チャート操作によるデータの絞り込み・比較                                                                      |
| ⚙️ **Flexible Chart Customization** | 集計方法・ソート順・フィルター条件のカスタマイズ                                                              |
| 🗺️ **Interactive Map (chartMap)** | 世界各国の地域の領域までデータを地図上に可視化                                                                |
| ▶️ **YouTube Integration (chartTube)** | フィルター条件に関連するYouTube動画の検索・再生                                                               |
| 🖥️ **Customizable Dashboard Layout** | [Dockview](https://dockview.dev/) によるパネル配置・分割・レイアウト保存                                      |
| 📝 **JSON Configuration & Editor** | JSONによるダッシュボードの設定と[Monaco Editor](https://github.com/microsoft/monaco-editor)でのブラウザ内編集 |
| 🌐 **Flexible Data Sources** | CSV・Googleスプレッドシートに対応                                                                             |
| 🧩 **Framework-independent Core** | 共通コアとVue 3 / Reactアダプタによる構成                                                                     |

## 🧩 Package

| Package                                                                                | Description                                                                                                                                                                 |
|----------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [`@dashboard-dc/react`](https://www.npmjs.com/package/@dashboard-dc/react) | <img src="https://github.com/yoshinaga-ken/dashboard-dc/raw/main/apps/docs/public/img/icon/react-icon.svg" alt="" width="16" height="16" valign="middle"> React bindings    |
| [`@dashboard-dc/vue`](https://www.npmjs.com/package/@dashboard-dc/vue)     | <img src="https://github.com/yoshinaga-ken/dashboard-dc/raw/main/apps/docs/public/img/icon/vue-icon.svg" alt="" width="16" height="16" valign="middle"> Vue 3 bindings |

## 📦 Installation


```bash
npm install @dashboard-dc/react # Reactの時
npm install @dashboard-dc/vue # Vueの時
```


DcChartDashBoard のチャートデータオプション（JSON）を編集する機能を使うときは、次もインストールします。

```bash
npm install monaco-editor
```

インストールしただけでは編集ボタンは出ません。ボードを置くファイルで、以下のようにエディタ登録用のエントリを読みこむ必要があります。ボタンを押すまで Monaco Editor は読み込みません。

```ts
import '@dashboard-dc/react/options-editor'; // Reactの時
import '@dashboard-dc/vue/options-editor'; // Vueの時
```

DcChartDashBoard のチャートデータオプション（JSON）説明は [`packages/core/OPTIONS.ja.md`](packages/core/OPTIONS.ja.md) にあり、またJSON Editor側でもポップアップ表示や入力補完されます。

編集して保存した JSON は、ブラウザの localStorage に保存され、次回からJSONファイル(`{data}.options.json`)より優先されます。

編集機能のON/OFFは、options.json の `common.showOptionsEditor` で設定します。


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

`data` に拡張子を除くパスを指定すると、`{data}.options.json` と同じパスの CSV を取得します。見本は `apps/docs/public/data/` にあります。利用側では公開ディレクトリ（`public/data/`）等へ置いてください。GitHub Pages などのサブパスで公開する場合は、`baseUrl` を指定して下さい。（例: data="data/test-drink.en"`、`baseUrl="/dashboard-dc/"`）。

## 🚀 Easy Installation

開発環境の構築やプログラミングは必要ありません。完成済みのアプリケーション（[デモページ](https://yoshinaga-ken.github.io/dashboard-dc/demo)）をダウンロードしてWebサーバーに配置するだけで、すぐに利用できます。デモアプリケーションは `gh-pages` ブランチに配置・公開されています。

1. [デモページ](https://yoshinaga-ken.github.io/dashboard-dc/demo)で動作を確認します。

2. [アプリケーション一式（ZIP）](https://github.com/yoshinaga-ken/dashboard-dc/archive/refs/heads/gh-pages.zip)をダウンロードして展開します。

3. 展開したファイルをWebサーバーの公開ディレクトリに配置します。

4. ブラウザから [index.html](https://localhost/dashboard-dc/index.html) にアクセスすると、ダッシュボードアプリケーションを利用できます。

独自のデータを使用する場合は、`data` ディレクトリ内の CSV ファイル（[{data}.csv](https://github.com/yoshinaga-ken/dashboard-dc/blob/main/apps/docs/public/data/test-drink.ja.csv)）や設定ファイル（[{data}.options.json](https://github.com/yoshinaga-ken/dashboard-dc/blob/main/apps/docs/public/data/test-drink.ja.options.json)）を編集するだけです。用途に合わせたデータやチャート設定に変更して、独自のダッシュボードを簡単に作成できます。

## 🚀 Quick Start (Development) 

```bash
npm install       # Install dependencies
npm run dev       # Run demo
```
ブラウザで <http://localhost:5174/> を開くと、[チャートデータオプション（JSON）説明](https://yoshinaga-ken.github.io/dashboard-dc/)、`/demo` で データのライブデモ（Vue / React）を確認できます。

## ⌨️ Development

```bash
npm install         # 依存関係のインストール
npm run dev         # デモ起動
npm run check       # 型 + Lint + Format の一括チェック
npm run typecheck   # 型チェック（Nx 経由で全パッケージ）
npm run lint        # ESLint（Nx 経由で全パッケージ）
npm run lint:fix    # ESLint の自動修正
npm run format      # Biome でフォーマット適用
npm run format:check # フォーマットチェックのみ（CI 向け）
npm test            # テスト
npm run build       # 全パッケージのビルド
```

## 📊 Demo List

DcChartDashBoard で表現できるデータの一例

- [飲料評価データ](https://yoshinaga-ken.github.io/dashboard-dc/demo)
- [新型コロナウイルス 日本国内 感染状況 @2020/4~](https://yoshinaga-ken.github.io/dashboard-dc/demo?data=covid19-japan.en)
- [新型コロナウイルス 世界 感染状況 @2020/4~](https://yoshinaga-ken.github.io/dashboard-dc/demo?data=covid19-world.en)
- [🌏世界各国の社会経済指標](https://yoshinaga-ken.github.io/dashboard-dc/demo?data=kaggle-countries-intermediate.ja)
- [🐟メダカ属観測記録@iNaturalist](https://yoshinaga-ken.github.io/dashboard-dc/demo?data=inature-90534.en)
- [📁ユーザー別ディレクトリ使用量](https://yoshinaga-ken.github.io/dashboard-dc/demo?data=test-user-directory.ja)
- [日本の12主要都市の気象データ(🌡️平均気温や☔降水量等)の変化 @1986~(40 Years)](https://yoshinaga-ken.github.io/dashboard-dc/demo?data=ja-weather-temperature.ja)
- [日本の都道府県別の平均気温推移 (期間:2005~2022:18年間)](https://yoshinaga-ken.github.io/dashboard-dc/demo?ssdse-b-weather-temperature.ja) 
- [🎮TVゲーム:ファミコン](https://yoshinaga-ken.github.io/dashboard-dc/demo?data=game-fc.ja)
- [🎮TVゲーム:プレイステーション3](https://yoshinaga-ken.github.io/dashboard-dc/demo?data=game-ps3.ja)
- [衆議院選挙 当選者一覧 2026年,2024年,2021年](https://yoshinaga-ken.github.io/dashboard-dc/demo?data=ja-election-shugiin-2024.ja)
- [🎬日本映画一覧（興行上位＋高評価選）](https://yoshinaga-ken.github.io/dashboard-dc/demo?data=ja-movie-list.ja)
- [🎬スタジオジブリ劇場公開作品一覧](https://yoshinaga-ken.github.io/dashboard-dc/demo?data=ja-movie-ghibli-films.ja)
- [🎵邦楽ヒット曲ランキング](https://yoshinaga-ken.github.io/dashboard-dc/demo?data=ja-song-hit.ja)
- [🎤日本の芸能人・タレント一覧](https://yoshinaga-ken.github.io/dashboard-dc/demo?data=ja-talent-list.ja)
- [Other...](https://sakanaclub.xsrv.jp/laravel-sports-hp/public/index.php/dashboard-dc-pub?data=test-drink&fopen=1)

## 🔗 Links

- [DC.js 多次元チャートデータ一覧](https://github.com/yoshinaga-ken/laravel-vue-dashboard-dc/blob/main/public/data/README.ja.md)
  - ここより、本プロジェクトのDcChartDashBoardで使える様々な分野のCSVデータがダウンロードできます。

- [laravel-vue-dashboard-dc](https://github.com/yoshinaga-ken/laravel-vue-dashboard-dc)
  - 本プロジェクトは、この`laravel-vue-dashboard-dc`プロジェクトで開発した DcChart コンポーネントをベースに、アーキテクチャを刷新し、独立したコンポーネントライブラリとして再構築したものです
