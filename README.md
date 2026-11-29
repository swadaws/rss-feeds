# rss-feeds

RSS の無いサイトの新着一覧を RSS 2.0 に変換し、GitHub Pages で公開する個人的な仕組みです。

- 美術手帖、The Fashion Post、ニュースイッチ、MonoQue の4件は、1時間ごとに GitHub Actions が一覧ページを取得し、`feeds/` の XML を更新します。
- UOMO と ABeamインサイト の2件は、サイト側のボット対策でサーバー回線から直接取得できないため、Muse 側の日次ジョブ（深夜）がブラウザ読み取り／検索索引経由で取得し、`feeds/` の XML を更新します。
- 取得に失敗したサイトは前回の XML をそのまま残すので、フィードが空になることはありません。
- GitHub Actions 側のサイト追加は `sites.json` に定義を足し、必要なら `generate.py` に対応パーサーを追加します。

## フィード

GitHub Actions（毎時）:

- 美術手帖 ニュース: `feeds/bijutsutecho.xml`
- The Fashion Post ニュース: `feeds/fashionpost.xml`
- ニュースイッチ 新着記事: `feeds/newswitch.xml`（一覧に日付が無いため、pubDate は初回検出時刻。状態は `feeds/state.json` に保持）
- MonoQue ニュース: `feeds/monoque.xml`

Muse 側の日次ジョブ（深夜）:

- UOMO 新着記事: `feeds/uomo.xml`
- ABeamインサイト: `feeds/abeam.xml`
