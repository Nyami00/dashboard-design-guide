# dashboard-design-guide

デジタル庁「ダッシュボードデザインの実践ガイドブック（2026年3月版）」の知見を体系化したスキル＆プロンプト集。

## 構成

```
dashboard-design-guide/
├── SKILL.md                              # Claude用スキル定義（メイン）
├── dashboard-design-knowledge-prompt.md  # Copilot/Gemini用 単一プロンプト
├── references/
│   ├── graph-selection.md                # グラフ種類の詳細仕様と選定マトリクス
│   ├── color-palette.md                  # 7系統カラーパレット（HEXコード＋CSS変数）
│   ├── design-principles.md              # Do's/Don'ts 詳細と具体例
│   ├── checklist.md                      # 実装チェックリスト全項目
│   └── layout-patterns.md               # レイアウトサンプル4パターン
└── README.md
```

## 使い方

### Claude（スキルとして）
`.skill` ファイルとしてパッケージし、Claude Desktopやclaude.aiにインストール。

### Copilot / Gemini
`dashboard-design-knowledge-prompt.md` の内容をカスタム指示やGemsの指示文に貼り付けて使用。

## カバー範囲

- 要件定義（5W1Hフレームワーク・制約条件チェック）
- プロトタイピング（情報整理4原則・設計4原則・レイアウト4パターン）
- グラフ選定（判断フロー・4種グラフ詳細・シナリオ別推奨表）
- グラフ設計原則（Do's/Don'ts全項目）
- カラーパレット（デジタル庁デザインシステム準拠7系統・セマンティックカラー）
- 実装チェックリスト（利用者体験・デザイン・テクニカル・データ設計・アクセシビリティ）
- アクセシビリティ対応

## 出典

デジタル庁「ダッシュボードデザインの実践ガイドブック」（2026年3月31日更新）
