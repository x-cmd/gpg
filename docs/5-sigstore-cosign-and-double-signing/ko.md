---
x-title: "Sigstore, Cosign, 이중 서명"
x-desc: "Sigstore를 종합적으로 다루는 단일 문서입니다. Sigstore와 Cosign이 무엇인지, Fulcio와 Rekor가 어떻게 맞물리는지, 최종 사용자가 Sigstore로 서명된 아티팩트를 검증하는 시나리오, GPG와의 비교, 제도 이전의 신뢰(pre-institutional trust)라는 구분, 이중 서명 전략과 그것이 가치 있는 경우를 설명합니다. **특정 프로젝트에 종속되지 않으며, 탐색적 성격의 문서입니다.**"
x-sidebar: "Sigstore, Cosign, 이중 서명"
x-keywords: "sigstore, cosign, fulcio, rekor, transparency log, keyless signing, oci, container, slsa, supply chain, gpg vs sigstore, double-signing, dual signing, cncf, cosign verify, end user"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "Sigstore, Cosign, 그리고 이중 서명"
      inLanguage: 'ko'
      about: "Sigstore / Cosign 생태계, GPG와의 비교, 이중 서명"
---

# Sigstore, Cosign, 그리고 이중 서명

2026년 현재 소프트웨어 공급망 보안에서는 서로 다른 두 가지 서명 패러다임이 주류를 이루고 있습니다. **GPG**는 1990년대부터 소프트웨어 서명의 사실상 표준이었습니다. **Sigstore**는 더 최근(2021년 이후)에 등장한 생태계로, OIDC ID 제공자(identity provider)와 공개 투명성 로그를 기반으로 하는 *keyless* 서명이 핵심입니다. 이 문서는 Sigstore 통합 문서로, 생태계 소개(Cosign / Fulcio / Rekor), 최종 사용자 검증 시나리오, GPG와의 비교, 제도 이전(pre-institutional) 신뢰라는 차이점, 그리고 이중 서명 전략을 다룹니다.

> **상태: 검토 중.** 이 글을 작성하는 시점까지 x-cmd 팀은 실제 릴리스 서명에 두 방식 중 어느 것도 도입하지 않았습니다.

## 최종 사용자 시나리오: Sigstore로 서명된 아티팩트 검증하기

Sigstore로 서명된 아티팩트(OCI 컨테이너 이미지, `cosign sign-blob` 출력이 함께 제공되는 blob 등)를 검증하는 최종 사용자라면, 일반적인 흐름은 다음과 같습니다.

### 시나리오 A: 컨테이너 이미지 검증

```sh
# Install cosign (https://docs.sigstore.dev/cosign/installation/)
# Then:
cosign verify --keyless \
  ghcr.io/example/app:v1.2.3 \
  --certificate-identity-regexp '^https://github.com/example/.*$' \
  --certificate-oidc-issuer 'https://token.actions.githubusercontent.com'
```

이 명령은 다음을 확인합니다.

1. 서명이 Fulcio가 발급한 인증서로 생성되었고, 해당 인증서의 OIDC 발급자가 예상한 값(여기서는 GitHub Actions)인지 여부.
2. 인증서의 ID가 예상 패턴(여기서는 `github.com/example/` 하위의 모든 것)과 일치하는지 여부.
3. 서명이 유효한 포함 증명(inclusion proof)과 함께 Rekor에 기록되어 있는지 여부.
4. 이미지의 다이제스트가 서명된 다이제스트와 일치하는지 여부.

정상이라면 출력이 `Verified OK`로 끝납니다. `FAILED to verify`나 예상하지 못한 OIDC ID 등 그 밖의 결과가 나오면 작업을 중단하고 원인을 조사해야 합니다.

### 시나리오 B: 분리된 sig + cert + bundle로 blob 검증

컨테이너 이미지가 아닌 아티팩트(RPM, 릴리스 tarball, 바이너리)의 경우, 배포자는 일반적으로 아티팩트와 함께 서명을 세 개의 별도 파일로 제공합니다.

```text
package.rpm        ← the artifact
package.rpm.sig    ← the signature (binary or base64)
package.rpm.cert   ← the Fulcio certificate
package.rpm.bundle ← the Rekor inclusion proof
```

검증:

```sh
cosign verify-blob \
  --signature package.rpm.sig \
  --certificate package.rpm.cert \
  --bundle package.rpm.bundle \
  --certificate-identity your-identity \
  --certificate-oidc-issuer https://your-idp/ \
  package.rpm
```

정상이라면 출력이 `Verified OK`로 끝납니다.

### 시나리오 C: OIDC ID 교차 확인

OIDC ID는 가장 중요한 검증 대상입니다. Sigstore에서는 이것이 배포자의 "서명"에 해당하는 암호학적 요소입니다. 일반적인 CI 서명 ID는 다음과 같습니다.

```text
https://github.com/example/app/.github/workflows/release.yml@refs/tags/v1.2.3
```

배포자가 어떤 값을 기대해야 하는지 알려 주면, `cosign verify`에서 그 값을 문자 그대로 고정(pin)합니다. 인증서의 ID 필드가 일치하지 않으면 그 서명은 다른 주체가 생성한 것입니다. 그 시점에 OIDC 계정을 장악하고 있던 공격자일 수도 있습니다.

### 흔히 겪는 함정(최종 사용자)

- **잘못된 OIDC ID 정규식.** 지나치게 느슨한 패턴(`.*example.*`)은 의도한 것보다 많은 대상을 허용합니다. 신뢰하는 workflow / repo로 정확히 고정하십시오.
- **오래된 `--certificate-identity-regexp`.** 배포자가 workflow 파일 경로를 바꾸면 정규식이 일치하지 않습니다. 새 릴리스가 나올 때마다 갱신하십시오.
- **bundle 누락.** `--bundle`이 없으면 cosign은 공개 Rekor에서 가져오는 방식으로 대체합니다. 최종 사용자에게는 괜찮지만 더 느립니다. 오프라인용 아티팩트를 제공하는 배포자는 포함 증명을 번들에 담아야 합니다.
- **Cosign과 Docker Content Trust의 혼동.** 둘은 서로 다른 생태계입니다. `cosign verify`는 `DOCKER_CONTENT_TRUST` 서명을 확인하지 않으며, 그 반대도 마찬가지입니다.

## 한 문단 요약

**Sigstore**는 *keyless* 소프트웨어 서명을 제공하는 프로젝트입니다(원래 Google에서 시작했으며, 현재는 Linux Foundation 산하 CNCF의 graduated 프로젝트입니다). OIDC ID에 결합된 단기 인증서, 공개 append-only 로그 기록, 검증 도구를 제공합니다. **Cosign**은 컨테이너 이미지, blob, attestation 및 유사한 아티팩트에 서명하고 검증하는 Sigstore의 CLI 도구입니다. **Fulcio**는 단기 서명 인증서를 발급하는 인증 기관입니다. **Rekor**는 모든 서명 이벤트를 공개적으로 기록하는 투명성 로그입니다. 이들을 함께 사용하면 팀은 *장기 개인 키를 전혀 관리하지 않고도* 서명된 아티팩트를 배포할 수 있습니다. 그 대신 서명 ID의 기반은 팀이 보유한 키가 아니라 OIDC ID 제공자(일반적으로 GitHub 또는 Google)가 됩니다.

## 세 가지 구성 요소

![cosign](https://repo.x-cmd.io/cosign.svg)

### Cosign — CLI

Cosign은 사용자가 직접 다루는 도구입니다. 하는 일은 두 가지입니다. **서명**(서명, 인증서, 투명성 로그 항목 생성)과 **검증**(서명이 특정 ID에 의해 생성되었고 Rekor에 기록되어 있는지 확인)입니다.

일반적인 명령은 다음과 같습니다.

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

2026년에는 `--keyless`가 기본값입니다. Sigstore의 핵심은 장기 개인 키가 필요 없다는 데 있습니다.

### Fulcio — 인증 기관

Fulcio는 단기 서명 인증서를 발급하는 CA입니다. `cosign sign --keyless`를 실행하면 다음 과정이 진행됩니다.

1. Cosign이 OIDC ID 제공자(일반적으로 GitHub Actions 또는 `gh auth login`)에게 OIDC ID token을 요청합니다. 이는 "나는 Y 조직의 사용자 X"라고 주장하는 서명된 JWT입니다.
2. Cosign이 그 token을 Fulcio로 보냅니다.
3. Fulcio는 OIDC token을 검증한 뒤, OIDC ID(예: `https://github.com/example/.github/workflows/release.yml@refs/tags/v1.2.3`)를 이번 서명 이벤트를 위해 새로 생성한 공개 키에 결합하는 X.509 서명 인증서를 발급합니다.
4. 인증서는 약 10분 후 만료됩니다(Fulcio는 기본적으로 인증서 수명이 짧게 설정되어 있습니다).
5. Cosign은 짝이 되는 개인 키로 아티팩트에 서명한 다음, 그 개인 키를 폐기합니다.

이후 서명된 아티팩트, 서명, 인증서는 투명성 로그 기록을 위해 Rekor로 전송됩니다.

### Rekor — 투명성 로그

Rekor는 Sigstore 네트워크가 처리한 모든 서명 이벤트를 담은 append-only 해시 연결 Merkle 트리입니다. Cosign의 모든 서명 이벤트는 서명, 인증서, 아티팩트 해시를 묶어 Rekor 항목으로 제출하며, Rekor는 해당 항목을 Merkle 루트에 연결하는 포함 증명을 반환합니다.

실질적인 의미는 다음과 같습니다.

- 모든 서명 이벤트는 **공개**되며 **변조 여부를 탐지할 수 있습니다**.
- Rekor는 끝없이 커지며, 풀 노드는 전체 트리를 보관합니다.
- Rekor는 Sigstore 프로젝트가 운영합니다. 클라이언트는 `rekor.sigstore.dev`의 공개 인스턴스와 통신하지만, 자체 인스턴스를 운영할 수도 있습니다.

### 지원 도구

그 밖의 몇 가지 도구가 생태계를 보완합니다.

- **gitsign** — GPG 대신 Sigstore(Cosign + Fulcio + Rekor)로 Git 커밋에 서명합니다. `git commit -S`를 그대로 대체할 수 있습니다.
- **policy-controller / kyverno 연동** — Cosign으로 서명된 이미지 중 설정된 ID로 서명이 검증되지 않는 것을 모두 거부하는 Kubernetes admission webhook입니다.
- **SLSA provenance** — Sigstore 도구는 아티팩트 서명과 함께 SLSA provenance attestation(in-toto)을 서명하고 검증하는 데 흔히 사용됩니다.
- **The Update Framework (TUF) 연동** — TUF 서명 메타데이터를 Cosign으로 서명할 수 있습니다.

## 일반적인 서명 및 검증 흐름

### 서명(배포자 측)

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

### 검증(사용자 측)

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

모든 단계는 독립적으로 확인할 수 있습니다.

## Sigstore와 GPG 비교

| 항목                 | GPG (전통 방식)                                              | Sigstore (keyless)                                                  |
| ---                       | ---                                                            | ---                                                                  |
| **핵심 메커니즘**        | 장기 개인 키로 서명하고, 짝이 되는 공개 키로 검증합니다. | OIDC ID에 결합된 단기 인증서(약 10분)로 서명하고, 인증서 체인과 투명성 로그 항목으로 검증합니다. |
| **자격 증명 관리 부담**     | 생성, 배포, 교체, 보호가 필요한 장기 개인 키가 있습니다. 유출 시 키의 전체 수명에 걸쳐 과거 시점의 서명까지 위조될 위험이 있습니다. | 장기 키가 없습니다. 서명 이벤트마다 서명 프로세스 안에서 새 키 쌍을 생성하며, 개인 키는 사용 직후 파기합니다. |
| **신뢰 루트**            | 신뢰할 수 있는 채널(팀이 관리하는 도메인의 HTTPS)로 전달된 공개 키, 그리고 사용자가 keyring에 가져온 모든 것. | 서명 ID를 보증하는 OIDC ID 제공자(GitHub, Google 등), 그리고 모든 서명 이벤트를 공개적으로 기록하는 Sigstore 투명성 로그(Rekor). |
| **감사 / 부인 방지** | 약함: 서명은 "이 키가 이 아티팩트에 서명했다"는 사실은 말해 주지만, 어디서 언제 서명했는지는 공개적이고 검증 가능한 방식으로 알려 주지 않습니다. | 강함: 모든 서명이 OIDC ID, 아티팩트 해시, 타임스탬프와 함께 Rekor에 기록됩니다. 누가, 무엇을, 언제, 어떤 ID로 서명했는지 누구나 감사할 수 있습니다. |
| **생태계 적합성**         | RPM / DEB / Apt / Pacman에 네이티브입니다. OS 수준 패키지 관리자에 검증 기능이 내장되어 있습니다. | OCI 컨테이너 이미지, Kubernetes admission controller, npm 패키지, GitHub Actions attestation에 네이티브입니다. 2026년 현재 OS 수준 패키지 관리자의 지원은 제한적입니다. |
| **폐기(revocation)**            | OpenPGP 폐기 인증서로 가능하지만, 폐기 정보 자체의 배포는 수작업으로 풀어야 할 문제입니다. | 암묵적: 인증서는 설계상 수명이 짧으며, 폐기는 자동으로 이루어집니다(새 인증서가 없으면 새 서명도 없음). |
| **신뢰 기반**      | P2P 방식 — 누구나 서명하고 누구나 고정할 수 있으며, 개인과 제도 이전 단계의 프로젝트에도 적합합니다. | 제도 기반 — OIDC ID 제공자(GitHub, Google, …)에 기반하며, 신원이 알려진 주체여야 합니다. |

### 신뢰 루트 분석

**GPG의 신뢰 체인**은 세 계층으로 이루어집니다.

1. 수학: 서명의 유효성(키 쌍이 변조되지 않았다면 항상 참입니다).
2. 키: 사용자가 가져오는 공개 키의 *구체적인 바이트*. 지문(fingerprint)은 160비트 커밋먼트이므로, 올바른 바이트를 가지고 있다면 그 키를 만든 주체에 암호학적으로 고정됩니다.
3. 채널: 사용자가 그 바이트를 얻은 경로. 실제 신뢰가 놓이는 곳입니다. `https://x-cmd.com/gpg/`, 서명된 릴리스 tarball, 검증된 USB를 통한 curl 등이 해당합니다. 방어책: 채널 신뢰
+ 지문 고정(fingerprint pinning).

**Sigstore의 신뢰 체인**은 다음으로 이루어집니다.

1. 수학: 단기 인증서에 대한 서명의 유효성.
2. 인증서: OIDC ID를 이번 한 번의 서명 이벤트를 위해 생성한 공개 키에 결합하는, Fulcio 발급 x.509 인증서.
3. 로그 항목: 인증서, 아티팩트 해시, OIDC ID를 Merkle 트리에 커밋하는 Rekor 레코드. 트리의 루트는 주기적으로 게시됩니다.

### 주관적 신뢰: 제도 이전의 메커니즘으로서의 GPG

GPG의 설계에는 기술적 비교에서 간과하기 쉬운 특성이 있습니다. GPG는 *제도 이전(pre-institutional)*의 신뢰 메커니즘입니다. 두 당사자는 어느 쪽도 자연인이나 법인, 설립된 조직이 되기 전에도, 법정에서 증거로 인정될 수 있는 신원과 합의의 암호학적 증명을 성립시킬 수 있습니다.

이것이 가능한 이유는 GPG의 신뢰 체인이 *P2P 방식*이기 때문입니다. 어떤 기관이 보증해서가 아니라, 스스로 결정했기 때문에 특정 키를 신뢰하는 것입니다. 체인의 끝에는 자신의 판단(주관적 신뢰)이 있으며, 그 판단이 기록되고 나면(예: 키를 keyring에 가져오면) 그다음은 수학이 맡습니다.

반면 Sigstore의 설계는 끝까지 따라가면 *OIDC IdP*(일반적으로 GitHub, Google, Microsoft)에 닿습니다. 이들은 법인격을 가진 제도권 주체입니다. Sigstore의 서명 ID는 *IdP가 보증해 주기로 한 누군가*입니다. 대부분의 상업적 맥락에서는 유용하지만 전제 조건이 있습니다. IdP가 ID token을 발급해 줄 의사가 있어야 하며, 그러려면 보통 계정, 결제 수단, 조직 또는 다른 제도적 기반이 필요합니다.

구체적으로 말하면 다음과 같습니다.

- **익명의 OSS 기여자**는 GPG로 코드에 서명할 수 있고, 하위 사용자는 그 지문을 고정할 수 있습니다. 누구도 자연인이나 회사일 필요가 없습니다.
- 같은 기여자가 Sigstore를 같은 방식으로 사용하기는 아마 어려울 것입니다. 서명 ID를 결합할 GitHub org나 이에 상응하는 제도적 기반이 없기 때문입니다.

이는 *법적으로도* 의미 있는 특성입니다. 많은 관할권에서 지문은 특정 문서나 아티팩트가 짝이 되는 개인 키의 보유자에 의해 서명되었다는 *증거 능력 있는 증거*가 됩니다. 신뢰 체인이 매개를 거치지 않고 직접 연결되는데, 일부 법체계는 이를 제3자가 계속 신뢰할 수 있고 책임을 져야만 성립하는 기관의 attestation보다 저작 사실에 대한 더 강한 증거로 취급합니다. (관할권에 따라 다르며, 법률 자문이 아닙니다.)

그렇다고 일반적으로 "GPG > Sigstore"라는 뜻은 아닙니다. 상업적 맥락에서 Sigstore의 제도적 기반은 장점입니다. 다만 하나를 고르기 전에 *실제로 어떤 종류의 신뢰가 필요한지* 따져 보고, 두 패러다임이 서로 다른 시나리오에 최적화되어 있다는 점을 인식해야 할 이유가 됩니다.

## 용도별 경계

**다음의 경우에는 GPG가 적합합니다.**

- 아티팩트를 OS 수준 패키지 관리자(`dnf`, `yum`, `apt`, `zypper`, `pacman`)가 사용합니다. 이들은 OpenPGP 검증 기능을 기본 내장하고 있으며, 서명되지 않은 RPM / DEB는 기본적으로 설치를 거부합니다.
- 생태계가 보수적입니다 — RHEL, CentOS, Rocky, Debian, Ubuntu LTS, SUSE, Alpine, 임베디드 Linux 배포판.
- 사용자가 Sigstore 검증 도구를 사용할 수 없는 레거시 인프라를 운영하는 시스템 관리자입니다.
- 서명자에게 기업 / 조직 ID가 없거나, 원하지 않습니다.

**다음의 경우에는 Sigstore가 적합합니다.**

- 아티팩트가 컨테이너 이미지, Kubernetes 리소스 또는 소프트웨어 공급망 attestation(SLSA / in-toto)입니다.
- 사용자에게 Sigstore 검증을 이미 통합한 Kubernetes admission controller나 CI/CD 시스템(`cosign verify`, `kyverno`, policy controller 등)이 있습니다.
- 팀이 장기적인 키 관리 규율을 떠맡지 않으면서, 누가 무엇을 언제 서명했는지에 대한 검증 가능한 공개 감사 추적을 원합니다.
- 팀에 서명 ID의 기반이 될 조직 ID(GitHub org 등)가 있습니다.

**어느 한쪽만으로는 부족한 경우:** 아티팩트를 구(OS 수준) 생태계와 신(클라우드 네이티브) 생태계 모두에서 사용할 수 있어야 할 때입니다. 아래의 "이중 서명"을 참조하십시오.

## 이중 서명 전략

**이중 서명**(double-signing, dual-signing이라고도 함)이란 같은 아티팩트에 패러다임별로 하나씩, 독립적인 서명 두 개를 생성하는 것을 말합니다. 사용자는 자신의 도구 체인에 맞는 서명을 검증하고, 다른 생태계의 사용자는 그쪽 서명을 검증합니다. 어떤 사용자도 아티팩트를 받아들이기 위해 도구를 바꿀 필요가 없습니다.

RPM의 일반적인 파이프라인은 다음과 같습니다.

1. `.rpm`을 빌드합니다(서명되지 않은 상태).
2. **GPG 계층.** `rpmsign --addsign package.rpm` — RPM 메타데이터에 OpenPGP 서명 헤더를 삽입합니다.
3. **Sigstore 계층.** `cosign sign-blob package.rpm` — Rekor 로그 항목을 참조하는 분리된 서명(`sig`)과 인증서(`cert`)를 생성합니다.
5. 아티팩트, cosign `sig` + `cert` + bundle, GPG 공개 키를 게시합니다.

### 이중 서명이 값어치를 하는 경우

다음의 경우에는 이중 서명에 드는 추가 CI / 저장 비용을 감수할 만합니다.

- 아티팩트를 **양쪽** 생태계(OS 수준 패키지 관리자 *및* 클라우드 네이티브 공급망 도구)에서 모두 사용합니다.
- 팀이 운영 오버헤드를 감당할 수 있습니다. CI에서 두 번 서명하고, 두 벌의 아티팩트를 게시하고, 두 가지 검증 절차를 문서화해야 합니다.
- 팀의 위협 모델에 신구 공격 표면이 모두 있습니다.

이 방식이 효과를 거둔 구체적인 팀/프로젝트로는 Kubernetes upstream(컨테이너 이미지는 cosign으로, 소스 tarball은 GPG로 서명), OS 패키지와 함께 클라우드 네이티브 아티팩트를 배포하는 여러 Linux 배포판, 그리고 Sigstore 프로젝트 자체가 있습니다.

### 이중 서명이 과한 경우

다음의 경우에는 이중 서명에 오버헤드를 들일 만한 가치가 **없습니다**.

- 대상 사용자가 오직 한쪽 생태계에만 있습니다.
- 아티팩트가 여러 맥락에서 재사용되지 않습니다.
- 팀이 두 배로 늘어나는 CI 복잡도를 감당할 수 없습니다.

### 하이브리드 파이프라인 참고 사항

이중 서명을 도입한다면 다음 몇 가지 실무 사항을 고려해야 합니다.

- **순서가 중요합니다.** 먼저 GPG로 서명하고(RPM 헤더가 수정됨), 그 결과물인 RPM을 cosign으로 서명합니다. 순서를 뒤집으면 cosign이 GPG 서명 전 상태에 서명하게 되어, GPG 서명은 Rekor 기록의 범위에 들어가지 않습니다.
- **투명성 로그의 적용 범위.** Rekor는 서명 시점의 아티팩트 해시를 기록합니다. cosign 서명은 GPG 서명 이후의 RPM을 대상으로 합니다.
- **키 교체 비용.** GPG 계층에는 여전히 키 교체 방안이 필요하지만, Sigstore 계층은 스스로 교체됩니다(인증서 수명이 짧음). 두 계층의 운영 주기는 서로 독립적입니다.
- **문서화.** 팀은 두 가지 검증 절차에 대한 문서를 유지해야 합니다. README / 문서에 `rpm -K`와 `cosign verify-blob` 사용법이 모두 있어야 합니다.

## Sigstore 도입 현황 (2026년)

Sigstore는 2023년에 CNCF에서 졸업(graduated)했으며, 현재 다음 곳에서 프로덕션에 사용되고 있습니다.

- **Kubernetes** upstream — 릴리스 아티팩트와 컨테이너 이미지에 서명합니다.
- **GitHub** — `gh` CLI는 Cosign으로 릴리스에 서명할 수 있습니다.
- **npm** — npm 패키지에 sigstore 기반 attestation을 제공합니다.
- **여러 Linux 배포판** — OS 수준 패키지의 GPG 서명과 병행합니다.
- **Sigstore 프로젝트 자체** — 자체 바이너리를 GPG와 Cosign 모두로 서명합니다.

## Sigstore의 한계

유의해야 할 몇 가지 사항이 있습니다.

- **OIDC IdP의 신뢰성.** Sigstore의 신뢰 체인은 끝까지 따라가면 OIDC ID 제공자에 닿습니다. GitHub org가 침해되면 공격자는 여러분 명의의 서명 인증서를 발급받을 수 있습니다. 방어책은 OIDC ID를 강화하는 것입니다(조직 보안, 브랜치 보호, 2FA 의무화 등).
- **Rekor의 증가.** Rekor의 Merkle 트리는 append-only이며 끝없이 커집니다. 풀 Rekor 노드는 전체 트리를 보관하며, 경량 클라이언트는 게시된 체크포인트를 기준으로 포함 증명을 검증할 수 있습니다.
- **시간 제한이 있는 검증 구간.** Fulcio의 인증서는 약 10분 후 만료됩니다. 서명은 서명 시점에는 자체적으로 증명되지만, 이후에도 유효성을 확인하려면 투명성 로그를 확인해야 합니다.
- **OS 수준 패키지 관리자 미지원(아직).** 2026년 현재 `dnf`, `apt` 등은 Cosign 서명을 네이티브로 검증하지 않습니다. OS 수준 배포에는 여전히 GPG를 사용해야 합니다.
- **제도 이전의 ID 미지원.** Sigstore에는 제도적 기반이 필요합니다. 이러한 기반이 없는 익명의 OSS 기여자는 GPG로 서명하는 것과 같은 방식으로 Sigstore를 사용해 서명할 수 없습니다.

## 다음에 읽을 문서

- [0. x-cmd/gpg 개요](./0-x-cmd-gpg-overview.en.md) — 이 저장소의 정체와 유지 관리 정책.
- [1. GPG란 무엇이며 어떻게 사용합니까?](./1-what-is-gpg-and-how-do-i-use-it.en.md) — 최종 사용자용 입문서. 신뢰 앵커로서의 지문.
- [3. 연간 키 전략](./3-annual-key-strategy-explained.en.md) — 장기 GPG 키 교체의 장단점. 이중 서명을 도입한다면 Sigstore 계층과 함께 참고할 문서입니다.
- [4. GPG UID 명명 규칙](./4-gpg-uid-naming-conventions.en.md) — UID의 ™/®. 브랜드 보호 작업은 다른 곳에서 다룹니다.
- [`CONTRIBUTING.md`](../CONTRIBUTING.md) — 서명 전략을 정한 뒤 적용할 릴리스 측 파이프라인 규칙.

## 출처

- [Sigstore 프로젝트 홈페이지](https://www.sigstore.dev/)
- [Cosign 문서](https://docs.sigstore.dev/policy-controller/overview)
- [Fulcio — Sigstore의 CA](https://github.com/sigstore/Fulcio)
- [Rekor — Sigstore의 투명성 로그](https://github.com/sigstore/Rekor)
- [RFC 4880 — OpenPGP 메시지 형식](https://datatracker.ietf.org/doc/html/rfc4880)
