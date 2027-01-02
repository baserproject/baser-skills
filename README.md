# baser-skills

baserCMS / CakePHP / PHP の開発・移行で使う **Agent Skills** を共有するリポジトリです。
スキルの実体は `skills/<name>/SKILL.md`。**1つの `SKILL.md` を Claude Code / GitHub Copilot / Codex などが共通で読みます**(変換・ツール別バリアントは不要)。

## 収録スキル

| スキル | 概要 |
| --- | --- |
| [`basercms4-development`](skills/basercms4-development/SKILL.md) | baserCMS 4系（CakePHP 2.10）＋ jQuery プロジェクトの開発ルール集（構成・命名・ログ・サーバ制約） |
| [`basercms5-development`](skills/basercms5-development/SKILL.md) | baserCMS 5系（CakePHP 5）＋ jQuery プロジェクトの開発ルール集（構成・命名・ログ・サーバ制約） |
| [`basercms5-plugin-development`](skills/basercms5-plugin-development/SKILL.md) | baserCMS 5系（CakePHP 5）プラグインの新規開発・改修の正本パターン集（bake／管理画面／Table・Entity／initialize 等） |
| [`basercms5-theme-development`](skills/basercms5-theme-development/SKILL.md) | baserCMS 5系（CakePHP 5）テーマの新規開発・改修の正本パターン集（テーマプラグイン構造／layout・element／固定ページテンプレート 等） |
| [`basercms5-custom-content-development`](skills/basercms5-custom-content-development/SKILL.md) | baserCMS 5系の標準プラグイン bc-custom-content（カスタムコンテンツ）でコンテンツ種別を新規構築・改修する際の正本パターン集（Service API／フィールド命名制約／display_front・custom_entries.name の罠／フィールドタイプ別エスケープ挙動 等） |
| [`basercms5-mcp-development`](skills/basercms5-mcp-development/SKILL.md) | baserCMS 5系の BcMcp（MCP サーバー）に AI から使うツールを追加・改修する際の設計と実装の手引き（任せる範囲の決め方／権限の対応づけ／省略した項目の扱い／stdio 接続／テスト） |
| [`basercms4-to-5-upgrade`](skills/basercms4-to-5-upgrade/SKILL.md) | baserCMS 4 → 5（CakePHP 2 → 5）サイト全体のアップグレード／移行手順とルール集 |
| [`basercms-plugin-4-to-5-upgrade`](skills/basercms-plugin-4-to-5-upgrade/SKILL.md) | プラグイン内部コードの 4 → 5 書き換えパターン集（Controller/Table/Entity/View/Helper/フォーム/Vue・JS） |
| [`basercms-theme-4-to-5-upgrade`](skills/basercms-theme-4-to-5-upgrade/SKILL.md) | baserCMS 4 のテーマ（layout・element・Blog/Pages/Mail テンプレート等）を 5 のテーマプラグインへ移行するパターン集 |
| [`basercms-plugin-5x-update`](skills/basercms-plugin-5x-update/SKILL.md) | baserCMS プラグインを 5.2系 → 5.3系 へ移行する際の固有の破壊的変更・非推奨・テスト基盤対応レシピ集 |
| [`basercms-unittest`](skills/basercms-unittest/SKILL.md) | baserCMS（CakePHP5 / PHPUnit）のユニットテストをローカル Docker で実行・調査する手順 |
| [`basercms-security-check`](skills/basercms-security-check/SKILL.md) | 開発・改修した自分の変更に弱点がないかを、PR 前に観点ごとに点検する手順（権限・公開範囲・出力・入力・一括代入・更新の保護・秘密情報） |
| [`basercms-playwright-check`](skills/basercms-playwright-check/SKILL.md) | 画面の動きが変わる開発を、使い捨ての Playwright シナリオで通して確かめる手順とコード例 |
| [`cakephp-migration`](skills/cakephp-migration/SKILL.md) | CakePHP バージョンアップ（5.0 → 5.1 → 5.2 〜）の非推奨・破壊的変更パターン集と修正レシピ |
| [`php-migration`](skills/php-migration/SKILL.md) | PHP バージョンアップ（8.2 / 8.4 / 8.5 〜）の非推奨・破壊的変更対応レシピ |

> これらのスキルは説明文の中で相互参照しているため、**まとめて導入する**ことを推奨します。

---

## 導入方法

### Claude Code

リポジトリ自体がプラグインのマーケットプレイスになっており、全スキルを1つのプラグインとしてまとめて導入します。

```bash
claude plugin marketplace add baserproject/baser-skills
claude plugin install basercms-dev@baser-skills
```

更新するとき:

```bash
claude plugin marketplace update baser-skills
claude plugin update basercms-dev@baser-skills
```

- 新しい版は、`plugin.json` の `version` が上がったときに配布されます。
- スキル名は `basercms-dev:php-migration` のように名前空間付きになります。

### GitHub Copilot / Codex など

`skills/<name>/SKILL.md` は Agent Skills の共通の形式です。お使いのツールの手順に従って、`skills/` の中から必要なスキルを取り込んでください。

Claude Code では、プラグインと他の方法を併用しないでください。同じスキルが2つ見えます。

---

## 使う前の準備

次のツールは、使う作業のときだけ、利用者が内容を確かめて自分で導入してください。Claude は導入しません。

| 作業 | ツール | 導入方法 |
| --- | --- | --- |
| baserCMS 4 → 5 のデータ移行 | [BcDbMigrator](https://github.com/baserproject/BcDbMigrator) 5.2.0 | ダウンロードして、5系の `plugins/BcDbMigrator` に置く |
| baserCMS 4 → 5 のテーマ・プラグイン変換 | [BcAddonMigrator](https://github.com/baserproject/BcAddonMigrator) 5.2.0 | ダウンロードして、5系の `plugins/BcAddonMigrator` に置く |
| プラグインのテスト環境の雛形作成 | [BcBake](https://github.com/baserproject/BcBake) 1.2.1 | 開発用の依存として Composer で導入する |
| ブラウザでの動作確認 | [Playwright](https://playwright.dev/docs/intro) 1.66.1 | Git 管理外の作業フォルダに `@playwright/test` と Chromium を導入する（インストール済みの Chrome を使うなら Chromium は不要） |

上の3つは、baserCMS の開発元である baserproject が公開しているツールです。

## 使い方の例

Claude に次のように頼むと、対応するスキルが使われます。

- 「baserCMS 4 のこのサイトを 5 系に移行したい。棚卸しから始めて」（`basercms4-to-5-upgrade`）
- 「お知らせを管理する 5 系のプラグインを作って」（`basercms5-plugin-development`）
- 「PR を出す前に、この変更に弱点がないか点検して」（`basercms-security-check`）

## 困ったとき

- **スキルが使われない**: `/plugin` で `basercms-dev` が有効かを確かめ、Claude Code を再起動してください。`/basercms-dev:<スキル名>` で直接呼び出すこともできます。
- **内容が手元の版と合わない**: baserCMS・CakePHP・PHP の版を Claude に伝えてください。
- **不具合の報告・質問**: [Issues](https://github.com/baserproject/baser-skills/issues) へお寄せください。セキュリティに関わることは、詳細を書かずに、連絡方法の相談だけを書いてください。

## データの取り扱い

このプラグインは、利用者のデータを収集・保存しません。baserproject が運営するサーバーへの送信もありません。

---

## メンテナ向け: スキルの公開

スキルを追加・更新したら `gh skill publish` でリリースします。

```bash
# 検証のみ（公開しない）
gh skill publish --dry-run

# 検証 + agent-skills トピック付与 + リリース作成（v なしの semver タグ）
gh skill publish --tag 1.0.0
```

- 公開には `skills/<name>/SKILL.md` 構成、frontmatter の `name`/`description`、および repo の **`agent-skills` トピック**（`gh skill publish` が付与）が必要です。
- `description` に `: `（コロン+空白）を含む場合は frontmatter が不正な YAML になるため、**値全体をクォート**してください。

---

## 実行する処理と外部通信

収録スキルの大半は手順とルールを記述した文書で、それ自体は何も実行しません。コマンドやコード例を含むスキルでは、Claude がユーザーの指示に沿って実行します。

- **ローカルでの実行**: Docker コンテナ内で PHPUnit を実行します。
- **移行ツールとライブラリの取得**: 4 → 5 の移行で使う baserproject の公式ツール（BcDbMigrator・BcAddonMigrator）と、テストの雛形を作る BcBake は、利用者が自分で取得して配置します。Claude は取得しません。baserCMS とプロジェクトが使う PHP ライブラリは、Composer で取得します。
- **DB の接続情報とソルト**: 移行とインストールでは、利用者が自分で値を入力・転記します。外部へは送りません。
- **ブラウザの操作**: `basercms-playwright-check` は、利用者が導入した `@playwright/test` と Chromium で、ローカルまたはテスト環境の画面を操作します。テスト用アカウントの認証情報は、利用者が環境変数で渡したものだけを使います。
- **それ以外の送信はしません**: 上記以外の外部サービスへのデータ送信、上記以外の資格情報の読み取りや転送、Claude の権限設定の変更は行いません。フックや MCP サーバーも含みません。

---

## ライセンス

[MIT License](LICENSE) — Copyright (c) 2010-present, NPO baser foundation。各スキルの frontmatter にも `license: MIT` を記載しています。
