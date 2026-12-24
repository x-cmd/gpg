---
x-title: "Sigstore、Cosign、二重署名"
x-desc: "Sigstore を 1 本で網羅的に解説する記事です。Sigstore とは何か、Cosign とは何か、Fulcio と Rekor がどう連携するかを説明し、Sigstore で署名された成果物をエンドユーザーが検証するシナリオ、GPG との比較、制度化以前の信頼という区別、二重署名の戦略とそれに見合う価値がある場面を扱います。**特定のプロジェクトに依存しない、検討段階の内容です。**"
x-sidebar: "Sigstore、Cosign、二重署名"
x-keywords: "sigstore, cosign, fulcio, rekor, 透明性ログ, キーレス署名, oci, コンテナ, slsa, サプライチェーン, gpg と sigstore の比較, 二重署名, デュアル署名, cncf, cosign verify, エンドユーザー"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Sigstore、Cosign、二重署名"
      inLanguage: 'ja'
      about: "Sigstore / Cosign エコシステム、GPG との比較、二重署名"
---

# Sigstore、Cosign、そして二重署名

2026年現在、ソフトウェアサプライチェーンセキュリティでは、2つの異なる署名パラダイムが主流です。**GPG** は1990年代からソフトウェア署名の事実上の標準です。一方の **Sigstore** はより新しい（2021年以降の）エコシステムで、OIDC アイデンティティプロバイダーと公開透明性ログに支えられた*キーレス*署名を中核としています。本稿は Sigstore に関する統合版の記事で、エコシステムの解説（Cosign / Fulcio / Rekor）、エンドユーザー向けの検証シナリオ、GPG との比較、「制度以前」の信頼という違い、二重署名戦略を扱います。

> **ステータス: 調査段階。** 本稿執筆時点で、x-cmd チームは実際のリリース署名にどちらの方式も採用していません。

## エンドユーザー向けシナリオ: Sigstore で署名された成果物を検証する

エンドユーザーとして Sigstore で署名された成果物（OCI コンテナイメージや、`cosign sign-blob` の出力が添付された blob など）を検証する場合、一般的な流れは次のとおりです。

### シナリオ A: コンテナイメージを検証する

```sh
# Install cosign (https://docs.sigstore.dev/cosign/installation/)
# Then:
cosign verify --keyless \
  ghcr.io/example/app:v1.2.3 \
  --certificate-identity-regexp '^https://github.com/example/.*$' \
  --certificate-oidc-issuer 'https://token.actions.githubusercontent.com'
```

このコマンドは次の点を確認します。

1. 期待される OIDC issuer（ここでは GitHub Actions）を持つ、Fulcio 発行の証明書によって署名が生成されたこと。
2. 証明書のアイデンティティが、期待されるパターン（ここでは `github.com/example/` 配下のすべて）に一致すること。
3. 署名が、有効な包含証明（inclusion proof）とともに Rekor に記録されていること。
4. イメージのダイジェストが、署名されたダイジェストと一致すること。

期待される出力は `Verified OK` で終わります。それ以外（`FAILED to verify` や想定外の OIDC アイデンティティなど）の場合は、作業を止めて調査してください。

### シナリオ B: 分離署名 + 証明書 + バンドルで blob を検証する

コンテナイメージではない成果物（RPM、リリース tarball、バイナリなど）の場合、公開者は通常、署名を3つの別ファイルとして成果物と一緒に配布します。

```text
package.rpm        ← the artifact
package.rpm.sig    ← the signature (binary or base64)
package.rpm.cert   ← the Fulcio certificate
package.rpm.bundle ← the Rekor inclusion proof
```

検証方法:

```sh
cosign verify-blob \
  --signature package.rpm.sig \
  --certificate package.rpm.cert \
  --bundle package.rpm.bundle \
  --certificate-identity your-identity \
  --certificate-oidc-issuer https://your-idp/ \
  package.rpm
```

期待される出力は `Verified OK` で終わります。

### シナリオ C: OIDC アイデンティティを突き合わせる

検証すべき最も重要な項目は OIDC アイデンティティです。Sigstore において、これは暗号学的に公開者の「署名」に相当するものです。典型的な CI の署名アイデンティティは次のとおりです。

```text
https://github.com/example/app/.github/workflows/release.yml@refs/tags/v1.2.3
```

何を期待すべきかは公開者が示すので、それを `cosign verify` にそのまま固定（ピン留め）します。証明書のアイデンティティ欄が一致しなければ、その署名は別の何者かが生成したものです。その時点で OIDC アカウントをたまたま掌握していた攻撃者かもしれません。

### よくある落とし穴（エンドユーザー）

- **誤った OIDC アイデンティティの正規表現。** 緩すぎるパターン（`.*example.*`）は、意図した以上のものを受け入れてしまいます。信頼するワークフローやリポジトリに限定して固定してください。
- **古くなった `--certificate-identity-regexp`。** 公開者がワークフローファイルのパスを変更すると、正規表現は一致しなくなります。新しいリリースのたびに更新してください。
- **バンドルの欠落。** `--bundle` がない場合、cosign は公開 Rekor からの取得にフォールバックします。エンドユーザーには問題ありませんが、速度は落ちます。オフライン向けの成果物を配布する公開者は、包含証明をバンドルに含めるべきです。
- **Cosign と Docker Content Trust の混同。** 両者は別のエコシステムです。`cosign verify` は `DOCKER_CONTENT_TRUST` の署名を確認せず、その逆も同様です。

## 一段落でまとめると

**Sigstore** は、*キーレス*のソフトウェア署名を提供するプロジェクトです（もとは Google 発で、現在は Linux Foundation 傘下の CNCF の Graduated プロジェクトです）。OIDC アイデンティティに紐づく短命の証明書、追記専用の公開ログへの記録、検証ツールから成ります。**Cosign** は、コンテナイメージ、blob、アテステーションなどの成果物に署名し検証するための Sigstore の CLI ツールです。**Fulcio** は、短命の署名用証明書を発行する認証局です。**Rekor** は、すべての署名イベントを公開記録する透明性ログです。これらを組み合わせると、チームは*長期の秘密鍵を一切管理せずに*署名付き成果物を公開できます。その代償として、署名アイデンティティの拠り所はチームが保持する鍵ではなく、OIDC アイデンティティプロバイダー（通常は GitHub や Google）になります。

## 3つの構成要素

![cosign](https://repo.x-cmd.io/cosign.svg)

### Cosign — CLI

Cosign はユーザーが直接触れるツールです。役割は2つあり、**署名**（署名、証明書、透明性ログのエントリを生成する）と、**検証**（署名が特定のアイデンティティによって生成され、Rekor に記録されていることを確認する）です。

代表的なコマンド:

```sh
# Sign a container image (most common use case)
cosign sign --keyless ghcr.io/example/app:v1.2.3

# Sign an arbitrary blob (e.g. an RPM)
cosign sign-blob --output-signature sig \
  --output-certificate cert \
  package.rpm

# Verify a container image
cosign verify --keyless ghcr.io/example/app:v1.2.3

# Verify a blob
cosign verify-blob --signature sig \
  --certificate cert \
  --certificate-identity github \
  --certificate-oidc-issuer https://github.com/login/oauth \
  package.rpm
```

2026年現在、`--keyless` がデフォルトです。長期の秘密鍵を必要としないことこそが、Sigstore の眼目だからです。

### Fulcio — 認証局

Fulcio は、短命の署名用証明書を発行する CA です。`cosign sign --keyless` を実行すると、次のように処理されます。

1. Cosign は OIDC アイデンティティプロバイダー（通常は GitHub Actions や `gh auth login`）に OIDC ID トークンを要求します。これは「私は組織 Y のユーザー X である」と主張する署名付き JWT です。
2. Cosign はそのトークンを Fulcio に送ります。
3. Fulcio は OIDC トークンを検証したうえで、OIDC アイデンティティ（例: `https://github.com/example/.github/workflows/release.yml@refs/tags/v1.2.3`）を、この署名イベント用に新しく生成した公開鍵に紐づける X.509 署名用証明書を発行します。
4. 証明書の有効期限は約10分です（Fulcio はデフォルトで証明書の有効期間が短く設定されています）。
5. Cosign は対応する秘密鍵で成果物に署名し、その後、秘密鍵を破棄します。

署名済みの成果物、署名、証明書は、透明性ログに記録するために Rekor へ送られます。

### Rekor — 透明性ログ

Rekor は、Sigstore ネットワークが処理したすべての署名イベントを収める、追記専用でハッシュ連結された Merkle tree です。Cosign の署名イベントごとに、署名、証明書、成果物のハッシュがまとめられ、Rekor のエントリとして送信されます。Rekor は、そのエントリを Merkle ルートに結び付ける包含証明を返します。

実務上の帰結は次のとおりです。

- すべての署名イベントは**公開**され、**改ざんを検知できます**。
- Rekor は際限なく増え続け、フルノードはツリー全体を保持します。
- Rekor は Sigstore プロジェクトが運用しています。クライアントは `rekor.sigstore.dev` の公開インスタンスと通信しますが、独自のインスタンスを運用することもできます。

### 補助ツール

このほかにも、エコシステムを補完するツールがいくつかあります。

- **gitsign** — GPG の代わりに Sigstore（Cosign + Fulcio + Rekor）を使って Git コミットに署名します。`git commit -S` のドロップイン代替です。
- **policy-controller / kyverno 連携** — Cosign で署名されたイメージのうち、設定されたアイデンティティに対して署名が検証できないものをすべて拒否する、Kubernetes の admission webhook です。
- **SLSA provenance** — Sigstore のツールは、成果物の署名と併せて、SLSA provenance アテステーション（in-toto）の署名と検証にもよく使われます。
- **The Update Framework（TUF）連携** — TUF の署名付きメタデータは、Cosign で署名できます。

## 署名と検証の典型的な流れ

### 署名（公開者側）

```
1. CI build runs `cosign sign-blob package.rpm`
2. Cosign obtains an OIDC token from the IdP (e.g. GitHub
   Actions exposes `$ACTIONS_ID_TOKEN_REQUEST_TOKEN`)
3. Cosign sends the token to Fulcio
4. Fulcio returns a short-lived X.509 certificate bound to
   the OIDC identity
5. Cosign generates a fresh keypair, signs the artifact
   with the private half, throws the private half away
6. Cosign submits {signature, certificate, artifact-hash}
   to Rekor
7. Rekor returns an inclusion proof
8. Cosign writes the signature, certificate, and Rekor
   bundle alongside the artifact (or attaches them in the
   container registry, in the case of OCI images)
```

### 検証（利用者側）

```
1. Consumer pulls the artifact + signature + certificate +
   bundle
2. Consumer runs `cosign verify-blob` (or `cosign verify`
   for OCI)
3. Cosign checks the certificate chain: signed by Fulcio,
   within the ~10 minute validity window
4. Cosign checks the OIDC identity in the certificate:
   matches the expected identity
5. Cosign checks the Rekor inclusion proof: the signature
   was logged, and the bundle's Merkle root matches the
   signed checkpoint
6. Cosign verifies the artifact signature against the
   certificate's public key
```

どのステップも個別に確認できます。

## Sigstore と GPG の比較

| 観点                      | GPG（従来型）                                                  | Sigstore（キーレス）                                                |
| ---                       | ---                                                            | ---                                                                  |
| **中核となる仕組み**      | 長期の秘密鍵で署名し、対応する公開鍵で検証します。 | OIDC アイデンティティに紐づく短命の証明書（約10分）で署名し、証明書チェーンと透明性ログのエントリで検証します。 |
| **認証情報の負担**        | 長期の秘密鍵を生成、配布、ローテーション、保護する必要があります。漏洩すると、鍵の全有効期間にわたって過去にさかのぼる偽造のリスクが生じます。 | 長期鍵はありません。署名イベントごとに署名プロセス内で新しい鍵ペアを生成し、秘密鍵は直後に破棄します。 |
| **信頼の起点**            | 信頼できるチャネル（チームが管理するドメインからの HTTPS）で配布される公開鍵と、利用者が自分の keyring にインポートするものです。 | 署名アイデンティティを保証する OIDC アイデンティティプロバイダー（GitHub、Google など）と、すべての署名イベントを公開記録する Sigstore の透明性ログ（Rekor）です。 |
| **監査 / 否認防止** | 弱い: 署名は「この鍵がこの成果物に署名した」ことを示しますが、どこで、いつ署名したかを公開の検証可能な形では示しません。 | 強い: すべての署名が、OIDC アイデンティティ、成果物のハッシュ、タイムスタンプとともに Rekor に反映されます。誰が、何に、いつ、どのアイデンティティで署名したかを誰でも監査できます。 |
| **エコシステムへの適合**  | RPM / DEB / Apt / Pacman にネイティブに対応します。検証機能は OS レベルのパッケージマネージャーに組み込まれています。 | OCI コンテナイメージ、Kubernetes の admission controller、npm パッケージ、GitHub Actions のアテステーションにネイティブに対応します。2026年時点で、OS レベルのパッケージマネージャーの対応は限定的です。 |
| **失効**                  | OpenPGP の失効証明書で可能ですが、失効情報そのものの配布は手作業で解決すべき問題です。 | 暗黙的: 証明書はもともと短命に設計されているため、失効は自動です（新しい証明書がなければ、新しい署名もできません）。 |
| **信頼の基盤**           | ピアツーピア型: 誰でも署名でき、誰でもピン留めできます。個人や、組織化される前のプロジェクトでも機能します。 | 制度型: OIDC アイデンティティプロバイダー（GitHub、Google など）を拠り所とするため、既知の主体であることが必要です。 |

### 信頼の起点の分析

**GPG の信頼チェーン**は、3つの層から成ります。

1. 数学: 署名の有効性（鍵ペアが改ざんされていない限り、常に成り立ちます）。
2. 鍵: 利用者がインポートする公開鍵の*具体的なバイト列*。フィンガープリントは160ビットのコミットメントです。正しいバイト列を持っていれば、それを作った相手に暗号学的に固定されます。
3. チャネル: 利用者がそのバイト列を入手した経路。実際の信頼はここに置かれます（`https://x-cmd.com/gpg/`、署名付きリリース tarball、検証済み USB 経由の curl など）。防御策は、チャネルを信頼すること
+ フィンガープリントのピン留めです。

**Sigstore の信頼チェーン**は、次の要素を経由します。

1. 数学: 短命の証明書に対する署名の有効性。
2. 証明書: Fulcio が発行する x.509 証明書。この1回の署名イベント用に生成された公開鍵に、OIDC アイデンティティを紐づけます。
3. ログエントリ: 証明書、成果物のハッシュ、OIDC アイデンティティを Merkle tree にコミットする Rekor のレコード。このツリーのルートは定期的に公開されます。

### 主観的な信頼: 「制度以前」の仕組みとしての GPG

GPG の設計には、技術的な比較では見落とされがちな性質があります。それは、*制度以前の*信頼メカニズムだということです。当事者のどちらかが人（訳注なしの法的な意味での人格）、法的主体、法人組織になる前の段階でも、二者は身元と合意について、暗号学的で法廷で証拠となりうる証明を成立させられます。

これが成り立つのは、GPG の信頼チェーンが*ピアツーピア*だからです。特定の鍵を信頼するのは、どこかの機関が保証したからではなく、自分でそう決めたからです。チェーンの根底にあるのは自分自身の判断（主観的な信頼）であり、その判断がいったん記録されれば（たとえば鍵を keyring にインポートすれば）、あとは数学が引き受けます。

これに対して、Sigstore の設計の根底にあるのは *OIDC IdP*（通常は GitHub、Google、Microsoft）です。これらは法人格を持つ制度的な主体です。Sigstore の署名アイデンティティとは、*IdP が保証することに同意した誰か*を指します。これは商業的な文脈の多くでは有用ですが、前提条件があります。IdP があなたに ID トークンを発行してくれなければならず、そのためには通常、アカウント、支払い手段、組織など、何らかの制度的な拠り所が必要です。

具体的には次のとおりです。

- **匿名の OSS コントリビューター**は GPG で自分のコードに署名でき、下流の利用者はそのフィンガープリントをピン留めできます。誰も人（法的な人格）や会社である必要はありません。
- 同じコントリビューターが Sigstore を同じように使うことは、おそらくできません。署名アイデンティティを紐づける GitHub 組織や、それに相当する制度的な拠り所がないからです。

これは*法的*にも意味のある性質です。多くの法域において、フィンガープリントは、特定の文書や成果物が対応する秘密鍵の保持者によって署名されたことを示す*証拠として認められうる*ものです。信頼チェーンは仲介を経ない直接的なものであり、第三者が信頼に値し、説明責任を果たし続けることに依存する制度的なアテステーションよりも、作者性の強い証拠として扱う法的枠組みもあります。（法域によって異なります。これは法的助言ではありません。）

これは一般論として「GPG > Sigstore」という意味ではありません。商業的な文脈では、Sigstore が制度を拠り所とすることは利点です。どちらかを選ぶ前に*自分に実際に必要な信頼はどんな種類のものか*を考え、2つのパラダイムは異なるシナリオに最適化されていると認識すべき理由なのです。

## ユースケースの境界

**GPG が適切な選択となる場合:**

- 成果物が OS レベルのパッケージマネージャー（`dnf`、`yum`、`apt`、`zypper`、`pacman`）で利用される。これらは OpenPGP の検証機能をネイティブに備えており、未署名の RPM / DEB はデフォルトでインストールを拒否します。
- エコシステムが保守的である（RHEL、CentOS、Rocky、Debian、Ubuntu LTS、SUSE、Alpine、組み込み Linux ディストリビューション）。
- 利用者が、Sigstore の検証ツールを使えないレガシーなインフラを運用するシステム管理者である。
- 署名者が企業や組織のアイデンティティを持っていない（あるいは持ちたくない）。

**Sigstore が適切な選択となる場合:**

- 成果物がコンテナイメージ、Kubernetes リソース、またはソフトウェアサプライチェーンのアテステーション（SLSA / in-toto）である。
- 利用者が、Sigstore の検証をすでに組み込んだ Kubernetes の admission controller や CI/CD システム（`cosign verify`、`kyverno`、policy controller など）を持っている。
- チームが、長期的な鍵管理の規律を背負うことなく、誰が何にいつ署名したかを検証できる公開監査証跡を求めている。
- チームが、署名アイデンティティの拠り所となる制度的なアイデンティティ（GitHub 組織など）を持っている。

**どちらか一方だけでは適切でない場合:** 成果物を、旧来（OS レベル）と新しい（クラウドネイティブ）の両方のエコシステムで利用できる必要がある場合です。下の「二重署名」を参照してください。

## 二重署名戦略

**二重署名**（デュアル署名とも呼ばれます）とは、同じ成果物に、各パラダイムで1つずつ、独立した2つの署名を付けることです。利用者は自分のツールチェーンに合う署名を検証し、もう一方のエコシステムの利用者はそちらの署名を検証します。成果物を受け入れるために、誰もツールを変える必要はありません。

RPM の場合、典型的なパイプラインは次のとおりです。

1. `.rpm` をビルドします（未署名）。
2. **GPG レイヤー。** `rpmsign --addsign package.rpm` — OpenPGP の署名ヘッダーを RPM のメタデータに埋め込みます。
3. **Sigstore レイヤー。** `cosign sign-blob package.rpm` — Rekor のログエントリを参照する分離署名（`sig`）と証明書（`cert`）を生成します。
5. 成果物、cosign の `sig` + `cert` + バンドル、GPG 公開鍵を公開します。

### 二重署名に見合う価値がある場合

次のような場合、二重署名は CI やストレージの追加コストに見合います。

- 成果物が**両方**のエコシステム（OS レベルのパッケージマネージャー*と*クラウドネイティブなサプライチェーンツール）で利用される。
- チームが運用上の負担を吸収できる（CI で2回署名し、2組の成果物を公開し、2つの検証手順を文書化する）。
- チームの脅威モデルに、旧来と新しい攻撃対象領域の両方が含まれる。

これがうまく機能している具体的なチームやプロジェクトとしては、Kubernetes のアップストリーム（コンテナイメージに cosign で、ソース tarball に GPG で署名）、OS パッケージと併せてクラウドネイティブな成果物を配布しているいくつかの Linux ディストリビューション、そして Sigstore プロジェクト自体が挙げられます。

### 二重署名が過剰になる場合

次のような場合、二重署名は負担に**見合いません**。

- 利用者が一方のエコシステムに限られる。
- 成果物が複数の文脈で再利用されない。
- チームに、倍増する CI の複雑さを抱える余裕がない。

### ハイブリッドパイプラインの注意点

二重署名を採用する場合、実務上の考慮点がいくつかあります。

- **順序が重要です。** まず GPG で署名し（RPM ヘッダーが変更されます）、次にできあがった RPM に cosign で署名します。順序を逆にすると、cosign は GPG 適用前の状態に署名することになり、GPG 署名は Rekor の対象に含まれません。
- **透明性ログの対象範囲。** Rekor は署名した時点の成果物のハッシュを記録します。cosign の署名は GPG 適用後の RPM を対象とします。
- **鍵ローテーションのコスト。** GPG レイヤーには引き続き鍵ローテーションの方針が必要です。Sigstore レイヤーは自動的にローテーションされます（証明書が短命なため）。2つのレイヤーの運用サイクルは互いに独立しています。
- **ドキュメント。** チームは2つの検証手順のドキュメントを保守する必要があります。README やドキュメントには、`rpm -K` と `cosign verify-blob` の両方の手順が必要です。

## Sigstore の採用状況（2026年）

Sigstore は2023年に CNCF を卒業（graduated）し、現在は次のような本番環境で使われています。

- **Kubernetes** のアップストリーム — 署名付きのリリース成果物とコンテナイメージ。
- **GitHub** — `gh` CLI は Cosign でリリースに署名できます。
- **npm** — npm パッケージの sigstore ベースのアテステーション。
- **いくつかの Linux ディストリビューション** — OS レベルのパッケージへの GPG 署名と併用。
- **Sigstore プロジェクト自体** — 自身のバイナリに GPG と Cosign の両方で署名。

## Sigstore の制約

留意すべき点がいくつかあります。

- **OIDC IdP の信頼性。** Sigstore の信頼チェーンの根底にあるのは OIDC アイデンティティプロバイダーです。GitHub 組織が侵害されると、攻撃者はあなたになりすまして署名用証明書を発行できます。防御策は、OIDC アイデンティティの堅牢化（組織のセキュリティ、ブランチ保護、2FA の必須化など）です。
- **Rekor の肥大化。** Rekor の Merkle tree は追記専用で、際限なく増え続けます。Rekor のフルノードはツリー全体を保持します。軽量クライアントは、公開されたチェックポイントに対して包含証明を検証できます。
- **時間制限のある検証期間。** Fulcio の証明書は約10分で失効します。署名は署名した時点ではそれ自体で正当性を示しますが、その後も有効であることを確かめるには、透明性ログの確認が必要です。
- **OS レベルのパッケージマネージャーは（まだ）非対応。** 2026年時点で、`dnf` や `apt` などは Cosign の署名をネイティブに検証しません。OS レベルの配布では、依然として GPG が定石です。
- **制度以前のアイデンティティがない。** Sigstore には制度的な拠り所が必要です。それを持たない匿名の OSS コントリビューターは、GPG で署名するのと同じようには Sigstore で署名できません。

## 次に読むもの

- [0. x-cmd/gpg の概要](./0-x-cmd-gpg-overview.en.md) — このリポジトリの内容と保守方針。
- [1. GPG とは何か、どう使うのか](./1-what-is-gpg-and-how-do-i-use-it.en.md) — エンドユーザー向けの入門。信頼の起点としてのフィンガープリント。
- [3. 年次の鍵戦略](./3-annual-key-strategy-explained.en.md) — 長期的な GPG 鍵ローテーションのトレードオフ。二重署名を採用する場合は、Sigstore レイヤーと組み合わせて検討します。
- [4. GPG の UID 命名規則](./4-gpg-uid-naming-conventions.en.md) — UID 内の ™/®。ブランド保護の取り組みは別の場所で扱います。
- [`CONTRIBUTING.md`](../CONTRIBUTING.md) — 署名戦略を決定した後の、リリース側パイプラインの規約。

## 出典

- [Sigstore プロジェクトのホームページ](https://www.sigstore.dev/)
- [Cosign のドキュメント](https://docs.sigstore.dev/policy-controller/overview)
- [Fulcio — Sigstore の CA](https://github.com/sigstore/Fulcio)
- [Rekor — Sigstore の透明性ログ](https://github.com/sigstore/Rekor)
- [RFC 4880 — OpenPGP Message Format](https://datatracker.ietf.org/doc/html/rfc4880)
