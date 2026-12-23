---
x-title: "x-cmd/gpg — 概要"
x-desc: "x-cmd チームの GPG 公開鍵リングです。以下の詳細記事へのリンクをまとめた 1 ページの概要です。"
x-sidebar: "x-cmd/gpg の概要"
x-keywords: "x-cmd, gpg, 公開鍵, トラストアンカー, サプライチェーン, 署名検証, keyring"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "x-cmd/gpg — チームの keyring"
      inLanguage: 'ja'
      about: "x-cmd チームの GPG keyring"
---

# x-cmd/gpg — チームのキーリング

> x-cmd コアチームの GPG 公開鍵の正式な一覧であり、唯一の信頼できる情報源です。**このリポジトリから直接取得してください**。他のドメインから配信されるバイト列は一切信頼できません。プロキシによる再配布に関する条項とトラストアンカーの根拠は [`LICENSE`](../LICENSE) をご覧ください。

このページは 1 ページの概要です。以下の記事では、*なぜ*と*どのように*を詳しく解説します。GPG のトラストアンカーとは何か、キーリングがどう公開されるか、`index.tsv` の読み方、チームがコミュニティ鍵と年次エンタープライズ鍵の両方を公開する理由、フィンガープリントの検証方法、そしてバイト列を利用する 3 つの方法を扱います。

## 現在の鍵

| Handle | UID | フィンガープリント | 作成日 | 用途 |
| --- | --- | --- | --- | --- |
| _(まだ鍵は公開されていません。_ [`CONTRIBUTING.md`](../CONTRIBUTING.md) _を参照)_ | | | | |

最新の表は、リリースコミットのたびにチームが [`index.tsv`](../index.tsv) から再生成します。handle ではなく**フィンガープリント**に固定してください。handle はローテーションをまたいで再利用される可能性がありますが、フィンガープリントは再利用できません。

## チームごとに 2 つの公開鍵（FAQ Q4）— *設計案*

x-cmd チームが検討しているサプライチェーン向けの鍵設計では、運用上の役割が異なる 2 つの署名鍵を公開します。**本稿執筆時点で、そのような鍵は `index.tsv` に存在しません**。このセクションで説明するのは*設計案*であり、現状ではありません。

- **コミュニティ鍵** — 標準のコミュニティパッケージ（`x-cmd.rpm` / `x-cmd.deb`）に署名する想定です。一度インポートすれば、以降のすべてのアップグレードを検証できます。
- **年次鍵（`key-<year>`）** — 年ごとのコンプライアンスパッケージ（`x-cmd-annual-<year>.rpm`）に署名する想定です。金融・政府調達の監査向けに、年単位で厳格に分離します。

この設計案では、両方の鍵をこのリポジトリの [`keyring/`](../keyring/) 配下に置き、[`keyring/keyring.asc`](../keyring/keyring.asc) に集約します。この分割の理由、暗号上は「無期限」でありながら運用上は「年次ローテーション」とする理由、再パッケージ・再署名のライフサイクルなど、詳しい根拠は [4. 年次鍵戦略 — 設計の検討](./3-annual-key-strategy-explained.en.md) で説明しています。

## 利用方法（3 つの経路）

```sh
# 1. Direct fetch — pull keyring.asc straight from GitHub
curl -fsSL https://raw.githubusercontent.com/x-cmd/gpg/main/keyring/keyring.asc \
  | gpg --import

# 2. One key at a time
curl -fsSL https://raw.githubusercontent.com/x-cmd/gpg/main/keyring/<handle>.asc \
  | gpg --import

# 3. x gpg shell module (auto-caching + fingerprint cross-check)
x gpg import
x gpg info <handle>
x gpg verify <sig> <file>
```

**GitHub から直接取得してください。** CDN、リバースプロキシ、キャッシュサービスを**経由しないでください**。プロキシによる再配布に関する条項は [`LICENSE`](../LICENSE) をご覧ください。

## 次に読む

- [1. x-cmd/gpg が存在する理由](./1-what-is-gpg-and-how-do-i-use-it.en.md) — このリポジトリが解決するサプライチェーンの課題
- [2. キーリングの公開方法](./2-publishing-your-own-gpg-keyring.md) — 新しい `gpg --export` から `index.tsv` の 1 行になるまでのチーム内パイプライン
- [3. 鍵カタログの読み方](./1-what-is-gpg-and-how-do-i-use-it.en.md) — `index.tsv` の全列、フィンガープリントの計算、フィンガープリントに固定する理由
- [4. 年次鍵戦略の解説](./3-annual-key-strategy-explained.en.md) — FAQ Q4～Q8 の詳細版
- [5. 鍵の検証](./1-what-is-gpg-and-how-do-i-use-it.en.md) — 取得 → インポート → 照合の 3 ステップの手順
- [6. キーリングを利用する 3 つの方法](./1-what-is-gpg-and-how-do-i-use-it.en.md) — 生の curl、`x gpg`、x-cmd.com 経由の GitHub Pages リダイレクト

技術リファレンス（ファイル構成、スキーマ、CI）は [`CONTRIBUTING.md`](../CONTRIBUTING.md) をご覧ください。AI エージェント向けのレシピとクイックコマンドラインは [`SKILL.md`](../SKILL.md) をご覧ください。
