---
x-title: "x-cmd/gpg가 사용자를 보호하는 방법 — 그리고 사용법"
x-desc: "x-cmd 팀의 GPG keyring이 공급망 공격으로부터 최종 사용자를 보호하는 방법과 이 키를 실제로 사용하는 방법을 다룹니다. 서명된 패키지를 설치하고, 릴리스를 검증하고, 독립적인 참조 출처와 대조해 fingerprint를 고정합니다."
x-sidebar: "x-cmd/gpg가 사용자를 보호하는 방법"
x-keywords: "gpg, gpg란, gpg 튜토리얼, 공개 키, 개인 키, gpg 키, gpg 서명, gpg verify, gpg import, x gpg, 최종 사용자, 공급망, 신뢰 앵커"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "x-cmd/gpg가 사용자를 보호하는 방법 — 그리고 사용법"
      inLanguage: 'ko'
      about: "x-cmd/gpg가 최종 사용자를 보호하는 방법과 사용자가 keyring을 사용하는 방법"
---

# x-cmd/gpg가 사용자를 보호하는 방법 — 그리고 사용법

이 키링 저장소를 배포하면서 x-cmd 팀이 맡은 일은, 여러분이 컴퓨터에 x-cmd를 설치할 때 그 바이트가 사칭자가 아닌 우리에게서 왔다는 암호학적 증거를 갖도록 보장하는 것입니다. 이 문서는 *우리가 여러분을 보호하는 방법*(신뢰 모델과 팀의 약속)과 *실제 사용 방법*(서명된 패키지 설치, 릴리스 검증, 독립된 참조와 대조한 지문(fingerprint) 고정)을 안내합니다.

이 문서는 `gpg`(또는 `gpg2`)가 설치된 Linux/macOS를 전제로 합니다. 대부분의 배포판에는 기본으로 포함되어 있습니다. 없다면 `dnf install gnupg2` / `apt install gnupg2`를 실행하십시오.

## 우리가 여러분을 보호하는 방법

신뢰 모델은 의도적으로 작고 명확하게 설계했습니다. 다음 세 가지가 함께 시스템을 안전하게 만듭니다.

1. **저장소가 정식 원본입니다.** 팀이 키링을 관리하는 곳은 이 저장소 하나뿐입니다. 별도의 키서버를 운영하지 않으며 CDN으로 배포하지도 않습니다. 공개 키의 모든 바이트는 이 저장소에서 나옵니다.
2. **사용자는 우리가 관리하는 도메인에서 HTTPS로 가져옵니다.** 팀이 보증하는 채널은 `https://raw.githubusercontent.com/x-cmd/gpg/...`와 `https://x-cmd.com/gpg/...` 두 곳뿐입니다. 둘은 같은 바이트를 가리킵니다. 첫 번째는 원본이고, 두 번째는 배포 시점에 이 저장소로부터 빌드한 표시 계층입니다.
3. **사용자는 독립된 참조와 대조하여 지문에 고정합니다.** 키를 임포트하는 것만으로는 부족합니다. 바이트가 잘못되었을 수 있기 때문입니다. 지문은 *독립된* 출처(직접 별도 경로로 확인한 정보, `index.tsv` 참조, 팀 사이트)와 일치해야 합니다. 로컬 키링, `index.tsv`, 팀 사이트의 3자 비교가 핵심 단계입니다.

팀의 약속은 실제로 다음과 같이 지켜집니다.

- **`keyring/`과 `index.tsv`는 팀만 변경할 수 있습니다.** 외부 pull request는 병합하지 않고 닫습니다. 이는 예의의 문제가 아니라 공급망 원칙입니다. 실제 지문을 비슷하게 생긴 것으로 바꿔치기하는 PR은 기여가 아니라 공격입니다.
- **키 교체는 팀의 책임입니다.** 키가 만료되거나 교체되면 팀은 새 키를 이 저장소에 게시하고 `index.tsv`를 업데이트합니다. 이전 키는 `keyring/archive/`에 계속 남아 있으므로 과거 서명의 검증도 통과합니다.
- **마케팅 없이 쉬운 말로 문서화합니다.** 문서는 우리가 무엇을 왜 하는지 설명합니다. 빈틈이나 개선할 점을 발견하면 issue를 열어 주십시오. 피드백을 환영합니다.

우리가 *하지 않는* 일은 다음과 같습니다.

- **keys.openpgpg.org나 keyserver.ubuntu.com에 푸시하지 않습니다.** 키는 이 저장소를 통해 배포됩니다. 공개 키서버에서 우리 키를 발견했다면, 우리가 아닌 누군가가 올린 것입니다.
- **서드파티 미러나 CDN 프록시를 일절 승인하지 않습니다.** `raw.githubusercontent.com`이나 `x-cmd.com`에서 직접 가져오십시오. 프록시 재배포 조항은 LICENSE 하단을 참고하십시오.
- **호스트에 이전 키를 남겨 둘지에 대해서는 입장을 정하지 않습니다.** 이는 사용자가 결정할 일입니다. 관련 철학은 [5. Sigstore, Cosign, 그리고 이중 서명](./5-sigstore-cosign-and-double-signing.en.md)을 참고하십시오.

## GPG란 무엇인가, 간단히

**GPG**(GNU Privacy Guard)는 **OpenPGP** 표준을 구현한 오픈 소스 암호화 프로그램입니다. 암호화, 복호화, 서명 생성, 서명 검증 같은 암호 작업을 수행합니다. 즉, 프로그램입니다.

**GPG 키**는 이 프로그램이 다루는 자격 증명 데이터로, **공개 키**(공유해도 안전함)와 **개인 키**(반드시 비밀로 유지해야 함)로 이루어진 키 쌍입니다. 공개 키는 짝이 되는 개인 키로 만든 서명을 검증하고, 서명을 만드는 것은 개인 키입니다.

이 문서에서 한 가지만 기억한다면 이것입니다. **지문은 키의 암호학적 신원입니다.** `gpg --list-keys --fingerprint`를 실행하면 보이는 40자리 16진수 문자열(예: `4E1C1B9E5C5F0A2D7B3C...`)입니다. 지문이 같은 두 키는 정의상 같은 키이며, 그 밖에 신원을 판단할 근거는 없습니다. 올바른 지문에 고정했다면 올바른 키에 고정한 것입니다.

## 최종 사용자의 일반적인 시나리오

### 시나리오 1: 서명된 패키지 설치

대부분의 Linux 패키지 관리자(`dnf`, `apt`, `zypper`, `pacman`)는 GPG 서명을 자동으로 검증합니다. 일반적인 흐름은 다음과 같습니다.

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

임포트를 건너뛰면 패키지 관리자가 설치를 거부하거나 신뢰할 수 없는 서명이라는 경고를 띄웁니다. 이는 의도된 동작입니다. 서명되지 않은 패키지는 공급망 위험이기 때문입니다.

### 시나리오 2: 다운로드한 아티팩트 수동 검증

tarball, 소스 릴리스처럼 패키지 관리자가 관리하지 않는 아티팩트는 직접 검증하십시오.

```sh
# Pull the team's keyring and import it
curl -fsSL https://raw.githubusercontent.com/x-cmd/gpg/main/keyring/keyring.asc \
  | gpg --import

# Verify the signature
gpg --verify x-cmd-1.2.3.tar.gz.asc x-cmd-1.2.3.tar.gz

# Output should end with "Good signature from ..."
```

출력에 `BAD signature`가 나오면 **파일을 신뢰하기 전에 작업을 멈추고 조사하십시오**. 해당 바이트는 팀이 서명한 것과 일치하지 않습니다.

### 시나리오 3: 지문이 독립된 참조와 일치하는지 확인

키를 임포트하는 것만으로는 부족합니다. 지문이 독립된 출처의 내용과 일치하는지도 확인해야 합니다. x-cmd 저장소는 [`index.tsv`](../index.tsv)에 팀의 지문을 게시합니다. 임포트한 뒤 교차 확인하십시오.

```sh
# After `gpg --import`, list the fingerprint
gpg --list-keys --with-colons x-cmd \
  | awk -F: '/^fpr:/{print $10}'
# Compare to the fingerprint in index.tsv
curl -fsSL https://raw.githubusercontent.com/x-cmd/gpg/main/index.tsv \
  | awk -F'\t' 'NR > 1 {print $3}'
```

일치하면 받은 바이트는 팀이 게시한 바이트입니다. 일치하지 않으면 **작업을 멈추십시오**. 생각한 것과 다른 출처에서 다운로드했을 수 있습니다.

### 시나리오 4: `x gpg` 셸 모듈 사용

`x`(x-cmd 셸 프레임워크)가 설치되어 있다면 `x gpg` 모듈이 수동 절차를 감싸 캐싱과 지문 교차 확인까지 처리합니다.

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

`x gpg`는 `x-cmd/x-cmd`의 `mod/gpg/`에 있습니다. 도구 자체를 검증하고 싶다면 처음부터 끝까지 감사할 수 있을 만큼 작습니다.

## 키링을 가져오는 세 가지 방법

팀의 키링 바이트를 얻는 자사(first-party) 경로는 세 가지이며, 모두 같은 바이트를 제공합니다.

**경로 1 — GitHub에서 직접 curl.** 가장 빠르고 의존성이 없으며 어디서나 동작합니다.

```sh
curl -fsSL https://raw.githubusercontent.com/x-cmd/gpg/main/keyring/keyring.asc \
  | gpg --import
```

**경로 2 — `x gpg` 셸 모듈.** 캐싱과 지문 교차 확인이 추가됩니다.

```sh
x gpg import
```

**경로 3 — `https://x-cmd.com/gpg/`.** 배포 시점에 이 GitHub 저장소로부터 빌드한 짧은 URL 표시 계층입니다. `rpm --import https://x-cmd.com` 같은 짧은 URL을 쓸 때 편리합니다.

```sh
sudo rpm --import https://x-cmd.com
```

서드파티 CDN, 리버스 프록시, 캐싱 서비스(jsdelivr, gcore, statically 등)를 **거치지 마십시오**. 프록시는 몇 분 전의 바이트, 심지어 키 교체 이전의 바이트를 반환할 수 있으며, 그 오래된 바이트에 대해서도 지문 확인은 통과합니다. 신뢰 앵커의 근거는 LICENSE 하단을 참고하십시오.

## 흔히 빠지는 함정

### 설치할 때 "Public key not found"가 나오는 경우

시스템의 rpm 데이터베이스에 팀의 공개 키가 없는 것입니다. 키를 임포트하십시오(위의 시나리오 1).

### CDN 캐시

자신도 모르게 오래된 키를 임포트하는 가장 흔한 경로입니다. 매번 중간 단계 없이 GitHub에서 직접 가져오십시오.

### 비슷하게 생긴 키

공격자는 UID는 팀의 것과 일치하지만(같은 이름, 같은 이메일) 지문은 다른 키를 만듭니다. 공개 키서버에서 `gpg --search-keys <email>`을 실행해 일치하는 UID를 발견하고, 지문을 확인하지 않은 채 임포트하게 됩니다. **알려진 팀의 키를 키서버에서 검색하지 마십시오.** 이 저장소에서 직접 가져오고 지문에 고정하십시오.

### 핸들 재사용

교체 후에는 새 키가 같은 핸들을 이어받습니다. 도구는 "공식 키"에 고정되어 있지만 바이트 문자열은 바뀐 상태입니다. **핸들이 아니라 항상 지문에 고정하십시오.**

### 짧은 키 ID

일부 레시피는 32비트 짧은 키 ID(`0xDEADBEEF`)에 고정합니다. 160비트를 32비트로 잘라내는 것은 실제로 역산이 가능합니다. 공격자는 잘라낸 짧은 ID가 대상과 일치하는 키를 만들 수 있습니다. 고정에 짧은 키 ID를 사용하지 마십시오. **항상 40자리 전체 지문을 사용하십시오.**

## 최초 사용 시 신뢰(Trust on first use)

원본을 확인할 독립된 참조에 접근할 수 없다면(예: `x-cmd.com`에 접속할 수 없거나 `index.tsv`와 비교할 수 없는 경우), 남는 것은 "GitHub가 제공하는 바이트를 신뢰"하는 것뿐입니다. 대부분의 일반적인 사용 사례에서는 이것으로 충분합니다. GitHub 인증서는 `https://your.tld`를 OS의 신뢰 저장소에 있는 GitHub 인증 기관에 고정합니다.

위협 모델에 "GitHub가 잘못된 바이트를 제공하는 경우"가 포함된다면 별도 경로의 검증이 필요합니다. 일반적으로는 팀의 다른 채널에서 새 지문을 확인해 주는 서명된 메시지입니다. 팀은 키를 전환할 때 이러한 메시지를 게시합니다.

## 다음 읽을거리

- [3. 연간 키 전략](./3-annual-key-strategy-explained.en.md) — 팀의 장기 GPG 키 교체 전략(커뮤니티 마스터 + 연간 격리 키)
- [4. GPG UID 명명 규칙](./4-gpg-uid-naming-conventions.en.md) — UID의 ™/®, 앵커로서의 지문
- [5. Sigstore, Cosign, 그리고 이중 서명](./5-sigstore-cosign-and-double-signing.en.md) — 클라우드 네이티브 공급망을 위한 현대적 대안과 양쪽 모두로 이중 서명해야 하는 이유
