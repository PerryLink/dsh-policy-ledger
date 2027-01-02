# dsh-policy-ledger

[简体中文](README.md) · [繁體中文](README-zh-TW.md) · [English](README-en.md) · [日本語](README-ja.md) · [한국어](README-ko.md) · [हिन्दी](README-hi.md) · [Español](README-es.md) · [Português](README-pt.md) · [Français](README-fr.md) · [Deutsch](README-de.md) · [Русский](README-ru.md)

**DeepSeek Harness용 읽기 전용 설치 진단 및 신뢰 원장 플러그인 — 설치 전 로컬 `.tgz`를 메모리에서 분석해 선언된 기능과 R0–R3 위험을 추출하고, 스냅샷 일관성 검증과 설치 실패 로그 원인 진단을 수행합니다.**

![DeepSeek Harness Web UI의 dsh-policy-ledger 도구 결과 카드](docs/assets/dsh-policy-ledger-tool-card-2026-12-13.png)

DSH `>=0.4.0-rc.1 <0.5.0-0`(`0.4.1-alpha.1` PTC 기본 모드 호환) · Node `^24.22.3 || >=26.13.1` · Apache-2.0 · 메모리 내 파싱 · 기본 읽기 전용

### 설치 후 첫 질문 예시

> 내장 샘플로 설치 진단을 실행해 주세요: 이 패키지의 기능은 무엇이고 위험 등급은 몇 단계이며 실패한 로그 줄의 원인은 무엇인가요?

## 소개

`dsh-policy-ledger`는 서드파티 DeepSeek Harness(DSH) 플러그인을 설치하기 전에 읽기 전용 사전 점검을 수행합니다. 로컬 npm `.tgz`를 디스크에 풀거나 코드를 실행하지 않고 메모리에서 분석해 선언된 tools, bundle/client/bin/skill, 빌드 스크립트, 외부 호스트 및 자격 증명 참조를 추출하고 고정 규칙으로 R0–R3 위험 등급을 산출합니다.

설치 실패 시 `install_diagnose`는 로그를 `resolve` / `fetch` / `extract` / `link` / `build` / `activate` / `unknown` 단계로 분류해 오류 코드, 근본 원인, 3가지 실행 조치 및 신뢰도를 반환하며 `install_bundle`로 민감정보가 마스킹된 ZIP 증거 번들을 생성할 수 있습니다.

## 빠른 시작

DeepSeek Harness 프로필에 설치합니다:

```bash
dsh plugin --profile <profile> add dsh-policy-ledger
```

등록 확인 및 번들 샘플 실행:

```bash
# macOS / Linux
dsh --profile <profile> --dump-config | grep dsh-policy-ledger
# Windows PowerShell
dsh --profile <profile> --dump-config | Select-String dsh-policy-ledger
node samples/quickstart/run.mjs
```

## 핵심 기능

- **메모리 내 기능 스냅샷(`trust_capability_snapshot`)**: 디스크 압축 해제나 코드 실행 없이 `.tgz`에서 선언 항목과 R0–R3 위험을 추출합니다.
- **결정적 R0–R3 위험 평가(`trust_risk_report` / `trust_risk_matrix`)**: 고정 가중치로 R0–R3를 계산하고 다중 패키지 위험 매트릭스를 생성합니다.
- **스냅샷 비교 및 tarball 단언(`trust_diff` / `trust_assert_tarball`)**: 기능 변경과 위험 상승을 비교하고 `.tgz`를 재검증해 `pass` / `missing` / `extra` / `changed`를 판정합니다.
- **설치 로그 진단 및 환경 프로브(`install_diagnose` / `install_probe`)**: 실패 단계와 복구 조치를 제시하며 `network: true`를 명시한 경우에만 5초 타임아웃으로 registry 연결을 점검합니다.
- **마스킹된 증거 ZIP(`install_bundle`, R1 로컬 쓰기)**: `token` / `secret` / `password` / `api_key`를 `<redacted>`로 치환해 SHA-256 매니페스트와 함께 패키징합니다.

## 동작 원리

![dsh-policy-ledger 기능 원장과 설치 로그 원장 구조도](docs/assets/dsh-policy-ledger-flow-v5-light.svg)

1. **기능 원장**: `fflate`로 메모리에서 `.tgz`를 파싱(입력 8 MiB / 압축 해제 32 MiB / 5000 항목 상한)해 `trust` 저장소 `snapshots` 테이블에 기록합니다.
2. **로그 원장**: 설치 로그를 분석해 `incidents` 테이블에 기록합니다.
3. **대조 및 내보내기**: `trust_diff` / `trust_assert_tarball`로 검증하거나 마스킹된 ZIP을 출력합니다.

![dsh-policy-ledger quickstart 실행 결과](docs/assets/quickstart.png)

## 명령, 도구 및 인터페이스

9개 에이전트 도구와 `dsh-policy-ledger` CLI를 제공합니다:

| 도구명 | 위험 등급 | 설명 |
| --- | --- | --- |
| `trust_capability_snapshot` | R0 | `.tgz` 메모리 파싱 및 기능 스냅샷/R0–R3 위험 생성 |
| `trust_diff` | R0 | 두 스냅샷 간 기능 변화와 위험 상승 비교 |
| `trust_assert_tarball` / `trust_assert` | R0 | `.tgz` 재검증을 통한 스냅샷 일관성 단언 |
| `trust_risk_report` / `trust_risk_matrix` | R0 | 단일 패키지 위험 분해 또는 다중 패키지 위험 매트릭스 |
| `install_diagnose` / `install_probe` | R0 | 설치 로그 단계 귀인 및 환경/선택적 네트워크 프로브 |
| `install_bundle` | R1 | 마스킹된 사건 증거 ZIP 생성(`$DSH_TRUST_HOME/bundles/`) |

자세한 옵션은 [docs/configuration.md](docs/configuration.md)를 참고하세요.

## 설정

Schemastery 설정 키는 없으며 런타임에 세 환경 변수로 경로 경계를 제어합니다([docs/configuration.md](docs/configuration.md)):

- `DSH_TRUST_HOME`: 증거 ZIP(`bundles/*.zip`) 및 쓰기 점검 루트(기본값 `$DSH_HOME/storages/dsh-policy-ledger`).
- `DSH_TRUST_INPUT_ROOTS`: `.tgz` 및 로그 읽기를 허용할 입력 루트 목록(범위 초과 시 `E_TRUST_PATH_NOT_ALLOWED`).
- `DSH_HOME`: 호스트 저장소 루트 폴백 값.

## 보안 경계, 권한 및 알려진 제한

- **대상 패키지 코드 미실행**: 디스크에 풀지 않으며 `postinstall` 스크립트를 실행하지 않습니다.
- **엄격한 압축 폭탄 방지 한도**: 단일 `.tgz` `8 MiB`(`E_TRUST_ARCHIVE_LIMIT`), 해제 `32 MiB`, tar 항목 `5000`(`E_TRUST_TARBALL_LIMIT`).
- **정적 선언 평가**: R0–R3는 수동 코드 감사나 자동 차단 게이트를 대체하지 않습니다.

## 호환성

- **DeepSeek Harness**: `>=0.4.0-rc.1 <0.5.0-0`(`0.4.1-alpha.1` PTC 기본 모드 호환)
- **Node.js**: `^24.22.3 || >=26.13.1`
- **런타임 의존성**: `fflate`, `zod`

## 확장 및 심화

- 운영 환경에서는 `DSH_TRUST_INPUT_ROOTS`를 명시해 스캔 범위를 제한하세요.
- 설치 오류 해결 방법은 [TROUBLESHOOTING.md](TROUBLESHOOTING.md)를 참고하세요.

## 자주 묻는 질문

**실패한 플러그인을 자동으로 차단하거나 수정하나요?** 아니요. 읽기 전용 진단과 원장 기록에 집중합니다(`install_bundle`만 마스킹된 ZIP 출력).

**`install_probe`는 기본적으로 네트워크에 접속하나요?** 아니요. `network: true`를 명시할 때만 5초 타임아웃으로 점검합니다.

**기존 `dsh-install-audit` / `dsh-install-ledger`와의 관계는?** `2026-12-06`에 폐기되었으며 신규 사용자는 `dsh-policy-ledger`를 사용합니다.

## 생태계 및 상호운용성

`dsh-policy-ledger`는 PerryLink DSH 플러그인 제품군의 통합 설치 진단 및 신뢰 원장 구성요소입니다. 전체 목록은 [docs/family.md](docs/family.md)를 참고하세요.

## 개발 및 라이선스

```bash
pnpm install --frozen-lockfile
pnpm run check
```

라이선스: [Apache-2.0](LICENSE).
