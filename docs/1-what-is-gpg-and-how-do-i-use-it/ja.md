---
x-title: "x-cmd/gpg がユーザーを守る仕組みと使い方"
x-desc: "x-cmd チームの GPG keyring がエンドユーザーをサプライチェーン攻撃から守る仕組みと、その鍵の実際の使い方を説明します。署名付きパッケージのインストール、リリースの検証、独立した参照元と照合したうえでのフィンガープリントの固定を扱います。"
x-sidebar: "x-cmd/gpg がユーザーを守る仕組み"
x-keywords: "gpg, gpg とは, gpg チュートリアル, 公開鍵, 秘密鍵, gpg 鍵, gpg 署名, gpg verify, gpg import, x gpg, エンドユーザー, サプライチェーン, トラストアンカー"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "x-cmd/gpg がユーザーを守る仕組みと使い方"
      inLanguage: 'ja'
      about: "x-cmd/gpg がエンドユーザーを守る仕組みと、keyring の使い方"
---

# x-cmd/gpg がユーザーを守る仕組みと使い方

x-cmd チームがこのキーリングリポジトリを提供する役割は、x-cmd をマシンにインストールするときに、そのバイト列がなりすましではなく私たちから届いたものだという暗号学的な証明を得られるようにすることです。この記事では、*私たちがどのようにユーザーを守るか*（信頼モデルとチームの約束）と、*実際の使い方*（署名付きパッケージのインストール、リリースの検証、独立した情報源によるフィンガープリントの固定）を順に説明します。

この記事は、`gpg`（または `gpg2`）がインストールされた Linux/macOS を前提としています。ほとんどのディストリビューションには標準で含まれています。含まれていない場合は `dnf install gnupg2` / `apt install gnupg2` を実行してください。

## ユーザーを守る仕組み

信頼モデルは、意図的に小さく明確にしています。次の 3 つが組み合わさって、システムの安全性を支えます。

1. **リポジトリが正式な情報源です。** このリポジトリは、チームがキーリングを管理する唯一の場所です。独自の鍵サーバーは運用せず、CDN 経由の配布も行いません。公開鍵のすべてのバイトは、このリポジトリから提供されます。
2. **利用者は、私たちが管理するドメインから HTTPS で取得します。** チームが推奨するチャネルは `https://raw.githubusercontent.com/x-cmd/gpg/...` と `https://x-cmd.com/gpg/...` の 2 つだけです。どちらも同じバイト列を指します。前者が配信元、後者はこのリポジトリからデプロイ時に構築されるプレゼンテーション層です。
3. **利用者は、独立した情報源と照合してフィンガープリントを固定します。** 鍵をインポートするだけでは不十分です。バイト列が間違っている可能性があります。フィンガープリントは*独立した*情報源（ご自身が帯域外で得た知識、`index.tsv` の参照、チームのサイト）と一致しなければなりません。ローカルのキーリング、`index.tsv`、チームのサイトの 3 者を比較することが、要となる手順です。

チームの約束は、実際には次のようになります。

- **`keyring/` と `index.tsv` を変更できるのはチームだけです。** 外部からのプルリクエストはマージせずにクローズします。これは礼儀の問題ではなく、サプライチェーンの原則です。本物のフィンガープリントをよく似たものにすり替える PR は、貢献ではなく攻撃です。
- **鍵のローテーションはチームの責任です。** 鍵が期限切れになったりローテーションしたりすると、チームは新しい鍵をこのリポジトリで公開し、`index.tsv` を更新します。古い鍵は `keyring/archive/` に残るため、過去の検証は引き続き成功します。
- **宣伝文句ではなく、平易な言葉で文書化します。** ドキュメントでは、何をしているのか、なぜそうするのかを説明します。不足や改善点を見つけた場合は、issue を作成してください。フィードバックを歓迎します。

私たちが*行わない*こと:

- **keys.openpgpg.org や keyserver.ubuntu.com には鍵を登録しません。** 鍵はこのリポジトリを通じて配布します。公開鍵サーバーで私たちの鍵を見つけた場合、それは私たち以外の誰かが登録したものです。
- **サードパーティのミラーや CDN プロキシは一切認めていません。** `raw.githubusercontent.com` または `x-cmd.com` から直接取得してください。プロキシによる再配布に関する条項は、LICENSE の末尾をご覧ください。
- **古い鍵をホストに残すべきかどうかについては、立場を示しません。** これはユーザー側で判断することです。考え方については [5. Sigstore、Cosign、二重署名](./5-sigstore-cosign-and-double-signing.en.md) をご覧ください。

## GPG とは

**GPG**（GNU Privacy Guard）は、**OpenPGP** 標準を実装したオープンソースの暗号化プログラムです。暗号化、復号、署名の生成、署名の検証といった暗号操作を実行します。つまり、プログラムそのものです。

**GPG 鍵**は、このプログラムが扱うデータとしての資格情報です。**公開鍵**（共有して安全）と**秘密鍵**（秘密にしなければならない）からなる鍵ペアです。公開鍵は対応する秘密鍵で作られた署名を検証し、秘密鍵は署名を行います。

この記事で 1 つだけ覚えるとすれば、**フィンガープリントは鍵の暗号学的な識別子である**ということです。`gpg --list-keys --fingerprint` を実行すると表示される 40 文字の 16 進文字列（例: `4E1C1B9E5C5F0A2D7B3C...`）です。同じフィンガープリントを持つ 2 つの鍵は、定義上同じ鍵であり、ほかに識別の根拠はありません。正しいフィンガープリントに固定すれば、正しい鍵に固定したことになります。

## エンドユーザーのよくあるシナリオ

### シナリオ 1: 署名付きパッケージをインストールする

ほとんどの Linux パッケージマネージャー（`dnf`、`apt`、`zypper`、`pacman`）は、GPG 署名を自動的に検証します。一般的な流れは次のとおりです。

```sh
# RHEL / Fedora / Rocky: import the team's signing key, then install
sudo rpm --import https://raw.githubusercontent.com/x-cmd/gpg/main/keyring/keyring.asc
sudo dnf install x-cmd

# Debian / Ubuntu: import the team's signing key, then install
curl -fsSL https://raw.githubusercontent.com/x-cmd/gpg/main/keyring/keyring.asc \
  | sudo gpg --dearmor \
  | sudo tee /etc/apt/keyrings/x-cmd.gpg > /dev/null
sudo apt update && sudo apt install x-cmd
```

インポートを省略すると、パッケージマネージャーはインストールを拒否するか、信頼されていない署名についての警告を表示します。これは仕様どおりです。署名のないパッケージはサプライチェーン上のリスクになります。

### シナリオ 2: ダウンロードした成果物を手動で検証する

tarball、ソースリリースなど、パッケージマネージャーで管理されない成果物は、手動で検証します。

```sh
# Pull the team's keyring and import it
curl -fsSL https://raw.githubusercontent.com/x-cmd/gpg/main/keyring/keyring.asc \
  | gpg --import

# Verify the signature
gpg --verify x-cmd-1.2.3.tar.gz.asc x-cmd-1.2.3.tar.gz

# Output should end with "Good signature from ..."
```

出力に `BAD signature` と表示された場合は、**ファイルを信頼せず、作業を中止して調査してください**。バイト列がチームの署名した内容と一致していません。

### シナリオ 3: フィンガープリントが独立した情報源と一致するか確認する

鍵をインポートするだけでは不十分です。フィンガープリントが独立した情報源の示す値と一致することも確認する必要があります。x-cmd リポジトリはチームのフィンガープリントを [`index.tsv`](../index.tsv) で公開しています。インポート後に照合してください。

```sh
# After `gpg --import`, list the fingerprint
gpg --list-keys --with-colons x-cmd \
  | awk -F: '/^fpr:/{print $10}'
# Compare to the fingerprint in index.tsv
curl -fsSL https://raw.githubusercontent.com/x-cmd/gpg/main/index.tsv \
  | awk -F'\t' 'NR > 1 {print $3}'
```

一致すれば、取得したバイト列はチームが公開したものです。一致しない場合は、**作業を中止してください**。想定とは別の配信元からダウンロードした可能性があります。

### シナリオ 4: `x gpg` シェルモジュールを使う

`x`（x-cmd シェルフレームワーク）がインストールされていれば、`x gpg` モジュールが手動の手順をまとめ、キャッシュとフィンガープリントの照合も行います。

```sh
# One-shot import of the full keyring (with caching)
x gpg import

# Look up a specific key without importing
x gpg info official

# Verify a signature
x gpg verify x-cmd-1.2.3.tar.gz.asc x-cmd-1.2.3.tar.gz

# List keys already in your local keyring
x gpg ls
```

`x gpg` は `x-cmd/x-cmd` の `mod/gpg/` にあります。ツール自体を検証したい場合、全体を監査できる小さな規模です。

## キーリングを取得する 3 つの方法

チームのキーリングを取得する公式の経路は 3 つあります。いずれも同じバイト列を配信します。

**経路 1 — GitHub から curl で直接取得。** 最速で、依存関係がなく、どこでも動作します。

```sh
curl -fsSL https://raw.githubusercontent.com/x-cmd/gpg/main/keyring/keyring.asc \
  | gpg --import
```

**経路 2 — `x gpg` シェルモジュール。** キャッシュとフィンガープリントの照合が加わります。

```sh
x gpg import
```

**経路 3 — `https://x-cmd.com/gpg/`。** この GitHub リポジトリからデプロイ時に構築される、短い URL のプレゼンテーション層です。`rpm --import https://x-cmd.com` のように短い URL を使いたい場合に便利です。

```sh
sudo rpm --import https://x-cmd.com
```

サードパーティの CDN、リバースプロキシ、キャッシュサービス（jsdelivr、gcore、statically など）を**経由しないでください**。プロキシは数分前のバイト列（鍵のローテーション前のものを含みます）を返すことがあり、その古いバイト列に対してもフィンガープリントの確認は成功してしまいます。トラストアンカーの根拠は LICENSE の末尾をご覧ください。

## よくある落とし穴

### インストール時に "Public key not found" と表示される

システムの rpm データベースにチームの公開鍵がありません。インポートしてください（上記のシナリオ 1）。

### CDN キャッシュ

気づかないうちに古い鍵をインポートする、最もよくある原因です。毎回、中継を挟まず GitHub から直接取得してください。

### よく似た鍵

攻撃者は、チームと一致する UID（同じ名前、同じメール）を持ちながら、フィンガープリントが異なる鍵を作成します。公開鍵サーバーで `gpg --search-keys <email>` を実行し、一致する UID を見つけて、フィンガープリントを確認せずにインポートしてしまう、というものです。**既知のチームの鍵を鍵サーバーで検索しないでください。** このリポジトリから直接取得し、フィンガープリントに固定してください。

### handle の再利用

ローテーション後、新しい鍵が同じ handle を引き継ぎます。ツールは「公式の鍵」に固定しているつもりでも、バイト列は変わっています。**常に handle ではなくフィンガープリントに固定してください。**

### 短い鍵 ID

32 ビットの短い鍵 ID（`0xDEADBEEF`）に固定する手順もあります。160 ビットを 32 ビットに切り詰めると、実際には逆算が可能です。攻撃者は、切り詰めた短い ID が標的と一致する鍵を作成できます。固定に短い鍵 ID を使わないでください。**常に 40 文字の完全なフィンガープリントを使ってください。**

## 初回利用時の信頼（Trust on first use）

正しさの基準となる独立した情報源にアクセスできない場合（たとえば `x-cmd.com` にアクセスできない、`index.tsv` と比較できない）は、「GitHub が配信するバイト列を信頼する」しかありません。ほとんどの利用者の用途ではこれで十分です。GitHub の証明書は `https://your.tld` を、OS のトラストストアにある GitHub の認証局に固定しています。

脅威モデルに「GitHub が誤ったバイト列を配信する」ことが含まれる場合は、帯域外の検証が必要です。一般的には、チームの別のチャネルから、新しいフィンガープリントを確認する署名付きメッセージを受け取ります。チームは鍵の移行時にそのようなメッセージを公開します。

## 次に読む

- [3. 年次鍵戦略](./3-annual-key-strategy-explained.en.md) — チームの長期的な GPG 鍵ローテーション戦略（コミュニティマスター鍵 + 年次分離鍵）。
- [4. GPG UID の命名規則](./4-gpg-uid-naming-conventions.en.md) — UID 内の ™/®、アンカーとしてのフィンガープリント。
- [5. Sigstore、Cosign、二重署名](./5-sigstore-cosign-and-double-signing.en.md) — クラウドネイティブなサプライチェーン向けの現代的な代替手段と、両方で二重署名する理由。
