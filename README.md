# saas-map — Claude Code Skill

企業が利用するSaaS・アプリ一覧から、公式ロゴ（favicon）付きの **SaaS利用マップ／カオスマップHTML** を生成する Claude Code スキルです。

![SaaS利用マップのサンプルイメージ](https://img.shields.io/badge/output-HTML%20%281%E6%9E%9A%E3%82%82%E3%81%AE%E3%83%BB%E5%8D%B0%E5%88%B7%E5%8F%AF%29-blue)

---

## できること

- CSV / Excel / スプレッドシート / テキストで渡したアプリ一覧を **自動分類**
- 4帯（バックオフィス／全社横断／フロントオフィス／プロダクト）× カテゴリ枠に整理
- 各サービスの **公式favicon** を自動取得してチップ表示（取得失敗時はイニシャルアイコンで代替）
- アカウント数の表示に対応（任意）
- **印刷・スクリーンショット対応** の1枚もの HTML を生成

### 出力イメージ

```
┌─────────────────────────────────────────────────────────────┐
│ 〇〇株式会社 SaaS利用マップ              全42サービス │
├────────────┬────────────────────────────────────────────────┤
│ バックオフィス │ [財務会計] freee  [経費] Concur  [勤怠] KING ...│
│ 全社横断    │ [グループウェア] Google Workspace  [IdP] Okta ...│
│ フロントオフィス│ [CRM] Salesforce  [MA] Marketo  ...           │
│ プロダクト   │ [コード管理] GitHub  [タスク] Jira  ...          │
└────────────┴────────────────────────────────────────────────┘
```

---

## インストール

### 方法 A：`.skill` ファイルから直接インストール（推奨）

1. [`saas-map.skill`](./saas-map.skill) をダウンロード
2. Claude Code のターミナルで実行：

```bash
claude skill install ~/Downloads/saas-map.skill
```

### 方法 B：ソースから手動配置

```bash
# ~/.claude/skills/ 以下に配置
mkdir -p ~/.claude/skills/saas-map/assets
cp SKILL.md ~/.claude/skills/saas-map/
cp assets/template.html ~/.claude/skills/saas-map/assets/
```

---

## 使い方

インストール後、Claude Code に以下のように話しかけるだけで自動起動します。

### トリガーフレーズ例

```
SaaSマップを作って
カオスマップにして
利用サービスを可視化して
SaaS利用状況を1枚にまとめて
システム構成図（SaaS一覧ベース）を作って
```

アプリ一覧（CSV等）を添付するだけで、マップと言わなくても「SaaS管理ツールのエクスポートCSVを整理して」のような依頼でも起動します。

### 必要な入力

| 項目 | 必須 | 説明 |
|------|------|------|
| アプリ名（サービス名）列 | ✅ | 列名は何でもOK |
| アカウント数列 | 任意 | あればチップ内に表示 |
| 担当部署列 | 任意 | 分類精度が上がる |
| 会社名・マップタイトル | 任意 | なければClaudeが確認 |

**対応フォーマット：** CSV / Excel / Googleスプレッドシート貼り付け / テキスト表  
**動作確認済みツール：** ジョーシス、BetterCloud、マネーフォワード Admina、Bundle のエクスポート

### 出力

- HTML ファイル 1枚（ローカルブラウザで開くとfaviconが表示される）
- Claude のプレビューではセキュリティ制限でロゴが表示されないため、**ダウンロードしてブラウザで開いてください**
- 印刷・スクリーンショットでそのまま資料化可能

---

## カスタマイズ

`assets/template.html` のCSS変数でカラーを変更できます。

```css
:root {
  --back-office: #4A7EBB;   /* バックオフィス帯の色 */
  --company-wide: #6E9297;  /* 全社横断帯の色 */
  --front-office: #F0940A;  /* フロントオフィス帯の色 */
  --product: #2E6B33;       /* プロダクト帯の色 */
}
```

---

## ファイル構成

```
saas-map-skill/
├── SKILL.md           # スキル定義（Claude Code が読み込む本体）
├── assets/
│   └── template.html  # HTMLマップのテンプレート
├── saas-map.skill     # パッケージ済みスキルファイル（インストール用）
└── README.md
```

---

## 動作要件

- Claude Code（CLI / Mac デスクトップアプリ / claude.ai/code）
- インターネット接続（Google favicon API へのアクセスに使用）

---

## ライセンス

MIT
