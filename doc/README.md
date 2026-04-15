# doc — medical-bed-war

## ディレクトリ構成

```
medical-bed-war/
├── PROMPT.md               # プロジェクト要件定義
├── README.md               # 概要・使い方
├── CONVERSATION.md         # 設計判断ログ
├── Dockerfile              # nginx:alpine ベース
├── docker-compose.yml      # ポート 8888:80
├── nginx.conf              # 静的ファイル配信設定
├── .gitignore
├── doc/
│   └── README.md           # このファイル
└── src/
    ├── index.html          # メイン可視化
    ├── summary.html        # 動画冒頭用サマリーページ
    └── narration-script.json
```

## 使用ライブラリ

| ライブラリ | バージョン | 用途 |
|-----------|-----------|------|
| D3.js | v7 (CDN) | 地図プロジェクション・SVGパス生成 |
| TopoJSON Client | v3 (CDN) | 日本地図TopoJSONのデコード |
| japan.topojson | - | 都道府県ポリゴンデータ (`dataofjapan/land`) |

## コンテナレベルのデータフロー

```mermaid
graph TD
    Browser["ブラウザ"] --> Nginx["nginx:80\n(Docker)"]
    Nginx --> StaticFiles["静的ファイル\n/usr/share/nginx/html/"]
    StaticFiles --> IndexHTML["index.html\nメイン可視化"]
    StaticFiles --> SummaryHTML["summary.html\nサマリーページ"]
    IndexHTML --> D3CDN["D3.js v7\n(CDN)"]
    IndexHTML --> TopoJSON["TopoJSON Client\n(CDN)"]
    IndexHTML --> MapData["japan.topojson\n(GitHub CDN)"]
    User["ポート 8888"] --> Browser
```

## モジュールレベルのデータフロー

```mermaid
graph TD
    SimData["シミュレーションデータ\n(ハードコード統計値)"] --> SimFunctions["シミュレーション関数\ngetNationalBeds(year)\ngetElderlyRatio(year)\ngetNationalDemand(year)\ngetPrefOccupancy(pref,year)"]

    SimFunctions --> MapRenderer["地図レンダラー\nupdateMapColors(year)\n(SVG path fill色変更)"]
    SimFunctions --> HUDUpdater["HUDアップデーター\nupdateHUD(year)\n(DOM更新)"]
    SimFunctions --> ParticleSpawner["粒子スポーナー\nspawnOverflow(year)\n(過負荷都道府県から生成)"]

    TopoJSON["japan.topojson\n(非同期ロード)"] --> D3Map["D3地図\n(SVG描画)"]
    D3Map --> MapRenderer

    ParticleSpawner --> ParticleSystem["粒子システム\nupdateParticles(dt)\ndrawParticles(ctx)"]
    ParticleSystem --> Canvas["Canvas\n(行き場のない高齢者\nアニメーション)"]

    AnimLoop["requestAnimationFrame\nメインループ"] --> SimFunctions
    AnimLoop --> ParticleSystem
    AnimLoop --> CrisisBanner["クライシスバナー\n(占有率>100%で表示)"]
```

## シミュレーションデータ出典

| データ項目 | 出典 |
|-----------|------|
| 全国病床数 (2000-2020実績) | 厚生労働省「医療施設調査」 |
| 全国病床数 (2025-2040推計) | 同省将来推計・政策方針から推算 |
| 高齢化率 (2000-2020実績) | 総務省統計局「国勢調査」 |
| 高齢化率 (2025-2040推計) | 国立社会保障・人口問題研究所「日本の将来推計人口」 |
| 総人口推移 | 同上 |
