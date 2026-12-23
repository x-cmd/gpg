---
x-title: "x-cmd/gpg — 개요"
x-desc: "x-cmd 팀의 GPG 공개 keyring입니다. 아래 심층 문서로 연결되는 한 페이지 요약입니다."
x-sidebar: "x-cmd/gpg 개요"
x-keywords: "x-cmd, gpg, 공개 키, 신뢰 앵커, 공급망, 서명 검증, keyring"
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: "x-cmd/gpg — 팀 keyring"
      inLanguage: 'ko'
      about: "x-cmd 팀 GPG keyring"
---

# x-cmd/gpg — 팀 키링

> x-cmd 코어 팀의 GPG 공개 키를 모은 정식 단일 원본(single source of truth) 목록입니다. **이 저장소에서 직접 가져오십시오.** 다른 도메인에서 제공하는 바이트는 모두 신뢰할 수 없습니다. 프록시 재배포 조항과 신뢰 앵커의 근거는 [`LICENSE`](../LICENSE)를 참고하십시오.

이 페이지는 한 페이지 요약입니다. 아래 문서들은 *왜*와 *어떻게*를 깊이 다룹니다. GPG 신뢰 앵커란 무엇인지, 키링이 어떻게 게시되는지, `index.tsv`를 어떻게 읽는지, 팀이 커뮤니티 키와 연간 엔터프라이즈 키를 모두 게시하는 이유, 지문(fingerprint)을 검증하는 방법, 그리고 바이트를 사용하는 세 가지 방법을 설명합니다.

## 현재 키

| 핸들 | UID | 지문 | 생성일 | 용도 |
| --- | --- | --- | --- | --- |
| _(아직 게시된 키가 없습니다 —_ [`CONTRIBUTING.md`](../CONTRIBUTING.md) _참고)_ | | | | |

실제 표는 팀이 릴리스 커밋을 할 때마다 [`index.tsv`](../index.tsv)에서 다시 생성합니다. 핸들이 아니라 **지문**에 고정하십시오. 핸들은 키를 교체하면서 재사용될 수 있지만 지문은 그럴 수 없습니다.

## 팀당 게시 키 두 개(FAQ Q4) — *후보 설계*

x-cmd 팀이 검토 중인 공급망 키 설계는 운영상 역할이 서로 다른 서명 키 두 개를 게시합니다. **이 글을 작성하는 시점에는 `index.tsv`에 그런 키가 없습니다.** 이 절은 현재 상태가 아니라 *후보* 설계를 설명합니다.

- **커뮤니티 키** — 표준 커뮤니티 패키지(`x-cmd.rpm` / `x-cmd.deb`)에 서명하게 됩니다. 한 번 가져오면 이후의 모든 업그레이드가 검증됩니다.
- **연간 키(`key-<year>`)** — 연도별 컴플라이언스 패키지(`x-cmd-annual-<year>.rpm`)에 서명하게 됩니다. 금융 / 정부 조달 감사를 위해 연도 단위로 엄격히 분리합니다.

이 후보 설계에서는 두 키 모두 이 저장소의 [`keyring/`](../keyring/) 아래에 두고 [`keyring/keyring.asc`](../keyring/keyring.asc)로 모읍니다. 이렇게 나누는 이유, 암호학적으로는 "만료 없음"이지만 운영상으로는 "연간 교체"인 이유, 리패키징 / 재서명 수명 주기 등 전체 근거는 [4. 연간 키 전략 — 설계 검토](./3-annual-key-strategy-explained.en.md)에 있습니다.

## 사용 방법(세 가지 경로)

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

**GitHub에서 직접 가져오십시오.** CDN, 리버스 프록시, 캐싱 서비스를 **거치지 마십시오**. 프록시 재배포 조항은 [`LICENSE`](../LICENSE)를 참고하십시오.

## 다음 읽을거리

- [1. x-cmd/gpg가 존재하는 이유](./1-what-is-gpg-and-how-do-i-use-it.en.md) — 이 저장소가 해결하는 공급망 문제
- [2. 키링이 게시되는 방식](./2-publishing-your-own-gpg-keyring.md) — 새로 `gpg --export`한 결과가 `index.tsv`의 한 행이 되기까지의 팀 내부 파이프라인
- [3. 키 카탈로그 읽기](./1-what-is-gpg-and-how-do-i-use-it.en.md) — `index.tsv`의 모든 열, 지문 계산, 지문에 고정해야 하는 이유
- [4. 연간 키 전략 해설](./3-annual-key-strategy-explained.en.md) — FAQ Q4–Q8의 상세판
- [5. 키 검증하기](./1-what-is-gpg-and-how-do-i-use-it.en.md) — 가져오기(fetch) → 임포트 → 비교의 3단계 절차
- [6. 키링을 사용하는 세 가지 방법](./1-what-is-gpg-and-how-do-i-use-it.en.md) — 원시 curl, `x gpg`, x-cmd.com을 통한 GitHub Pages 리디렉션

기술 참고 자료(파일 구조, 스키마, CI)는 [`CONTRIBUTING.md`](../CONTRIBUTING.md)를, AI 에이전트용 레시피와 빠른 명령줄 사용법은 [`SKILL.md`](../SKILL.md)를 참고하십시오.
