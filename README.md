# Data Analysis Labo

記事原稿・図版・作業資料を、記事ごとに共通の名前で管理します。

```text
data_analysis_labo/
├── articles/
│   ├── kpi-01-revenue-structure.md
│   ├── kpi-02-causal-dag.md
│   ├── kpi-03-effect-estimation.md
│   ├── coe-01-effects_and_causes.md
│   ├── coe-02-identification_of_causation.md
│   └── coe-03-empirical_research_revised.md
├── images/
│   ├── kpi-01-revenue-structure/
│   ├── kpi-02-causal-dag/
│   └── kpi-03-effect-estimation/
├── projects/
│   ├── kpi-01-revenue-structure/
│   ├── kpi-02-causal-dag/
│   ├── kpi-03-effect-estimation/
│   └── zenn-sync-test.md
├── references/
├── templates/
├── books/
├── .gitignore
├── README.md
├── package.json
└── package-lock.json
```

| 配置先 | 内容 |
| --- | --- |
| `articles/` | Zenn向けの記事本文 |
| `images/<記事名>/` | 各記事の図版。本文から `/images/<記事名>/<ファイル名>` で参照 |
| `projects/<記事名>/` | 分析コード・作業メモ・図版ソース・旧稿 |
| `references/` | 論文要約・参考資料 |
| `templates/` | 記事や分析作業のテンプレート |
| `books/` | Zennの本 |

`projects/` の `old/` に旧稿を保存しています。第2記事の `figure_sources/` にMermaid・Graphvizソース、`notes/` にDAGの検討メモを配置しています。原因帰属に関する3本の記事は `articles/coe-01-effects_and_causes.md`、`articles/coe-02-identification_of_causation.md`、`articles/coe-03-empirical_research_revised.md` に配置しています。同期テスト原稿は `projects/zenn-sync-test.md` に保存しています。

第1記事は旧 `articles/revenue_charts_1/01_draft.md`、第2記事は旧 `articles/02_draft/02-revenue-kpi-mechanisms.md` を採用しました。第3記事は更新日時が新しい旧 `articles/03-causal-effect-and-policy-selection.md` を採用し、旧 `articles/03_draft/` の別版は `projects/kpi-03-effect-estimation/old/` に保存しています。

補足記事Aへの `revenue-dag-guide.md` リンクは、整理前から対応する原稿が存在しません。本文の参照は維持しているため、公開前に原稿の追加またはリンク先の設定が必要です。

## 記事を書く

初回は `npm install`、記事作成は `npx zenn new:article`、表示確認は `npx zenn preview` を実行します。

[Zennのデプロイ設定](https://zenn.dev/dashboard/deploys)でこのリポジトリのmainを連携します。記事をコミットしてmainにpushし、Zennのデプロイ履歴を確認します。Zenn CLI用の `package.json` と `package-lock.json` はルートに維持します。
