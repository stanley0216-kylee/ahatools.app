<p align="center">
  <a href="README.md">English</a> · <strong>한국어</strong> · <a href="README.ja.md">日本語</a> · <a href="README.zh.md">简体中文</a> · <a href="README.zh-hant.md">繁體中文</a> · <a href="README.de.md">Deutsch</a> · <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <a href="README.pt.md">Português</a> · <a href="README.it.md">Italiano</a>
</p>

<p align="center">
  <img src="assets/og-ko.png" alt="아하툴즈 — 모든 연산은 오직 당신의 기기 안에서 실행됩니다" width="760" />
</p>

<h1 align="center">아하툴즈 (AhaTools) — 100% 로컬 아키텍처 & 기술 명세서</h1>

<p align="center">
  <strong>100% 클라이언트 실행 · 서버 업로드 0바이트 · 정수 정밀 연산 · 자체 호스팅 WASM · 추적 없음</strong>
</p>

<p align="center">
  <code>지속 확장형 (147종+ 등재)</code> · <code>10개 카테고리</code> · <code>PC · 태블릿 · 모바일 지원</code> · <code>초기 로드 후 오프라인 동작</code>
</p>

---

**아하툴즈(AhaTools)**([https://ahatools.app/ko/](https://ahatools.app/ko/))는 PC, 태블릿, 스마트폰의 **웹 브라우저 내부 메모리에서만 모든 연산과 파일 처리를 수행하는 지속 확장형 유틸리티 덱**입니다.

> **이 저장소의 목적:** 마케팅 문구 대신 개발자와 보안 담당자가 직접 검증할 수 있도록, 아하툴즈에 등재된 도구의 **로컬 실행 구조, 사용 Web API, 수학/반올림 공식, 입력 상한, 명명된 거부(Refusal) 정책, 로컬 저장소 경계**를 사실 그대로 정리한 기술 아카이브입니다. *(소스 코드 원문이나 내부 인프라 정보는 포함하지 않으며 기술 명세 문서만 제공합니다.)*

---

## 아키텍처: 100% 로컬 실행 & 무전송 경계

```mermaid
flowchart TB
  subgraph Client["사용자 디바이스 (PC · 태블릿 · 모바일 브라우저)"]
    direction TB
    UI["정적 앱 셸 & 멀티탭 데크\n(OS 시스템 폰트만 사용 · 외부 CDN 0건)"]
    PURE["순수 결정론적 TypeScript 연산 코어\n(BigInt 유리수 · RFC 파서 · EXIF/ZIP 바이너리)"]
    NATIVE["브라우저 내장 API\n(Web Crypto · Canvas 2D · Web Audio · Speech · PointerEvent)"]
    WASM["지연 로드 자체 호스팅 WASM\n(/wasm/zxing_reader.wasm · pdfjs worker)"]
    STORE["제한된 설정 전용 로컬 저장소\nsessionStorage (at.tabs.v1)\nlocalStorage (설정 칩 전용, 파일·입력값 0바이트)"]

    UI --> PURE
    UI --> NATIVE
    UI --> WASM
    UI -.->|"UI 설정값만 보관 (사용자 입력/파일 미저장)"| STORE
  end

  Edge["정적 웹 오리진 (ahatools.app)\nHTML/JS/CSS/WASM 정적 파일만 배포"]
  Edge -->|"최초 접속 / 필요 시 동일 출처 리소스 GET"| UI
  Client -.-x|"파일 업로드 0건 · 입력 텍스트 전송 0건 · 백엔드 API 없음"| Edge
```

---

## 말보다 검증: 30초 만에 직접 확인하는 방법

아하툴즈가 데이터를 외부로 보내지 않는다는 사실은 브라우저 개발자 도구로 즉시 확인할 수 있습니다.

1. 아무 도구나 엽니다 — 예: [EXIF 제거기](https://ahatools.app/ko/tools/exif-remover/), [JWT 디코더](https://ahatools.app/ko/tools/jwt-decoder/), [PDF 비밀번호](https://ahatools.app/ko/tools/protect-pdf/).
2. `F12` → **Network(네트워크)** 탭 → **Preserve log(로그 보존)** 체크 후 기록을 비웁니다.
3. 고화질 사진이나 PDF를 올리거나, JWT·비밀번호·금융 수치를 입력해 실행합니다 → **외부로 나가는 요청이 0건**임을 확인할 수 있습니다.
4. 페이지 로드 후 DevTools의 **Offline(오프라인)** 모드(또는 모바일 비행기 모드)를 켜도 계산, 텍스트 비교, QR 생성, 캔버스 이미지 편집 등이 그대로 동작합니다.

---

## 4대 핵심 엔지니어링 원칙

| 아키텍처 문서 | 상세 내용 |
| :--- | :--- |
| **[무전송 보안 & 브라우저 샌드박스](docs/architecture/zero-upload-security.md)** | 백엔드 업로드 API 부재, Google Fonts 및 외부 CDN 전면 배제, Web Crypto CSPRNG 전용 난수, `?tabs=` URL 누출 차단(`sessionStorage` 격리), 128B 이하 설정 전용 `localStorage`, 인앱 웹뷰(카카오톡/인스타/위챗) 3단계 다운로드 폴백 설계. |
| **[결정론 & 정수 정밀 연산](docs/architecture/determinism-arithmetic.md)** | IEEE 754 부동소수점 오차(`0.1 + 0.2`)를 배제한 `BigInt` 정수 센트·유리수 연산, 일관된 **Half-up** 반올림 규칙, 시계 비의존 재현성, 임의 절삭을 금지하는 **명명된 거부(Named Refusal)** 사다리. |
| **[미디어 · PDF · 자체 호스팅 WASM 파이프라인](docs/architecture/media-wasm-engines.md)** | 네이티브 `BarcodeDetector` 우선 + 동일 출처 `zxing-wasm` 이중 스캐너, `pdfjs-dist`·`pdf-lib`·`@cantoo/pdf-lib`, 픽셀 무손실 JPEG EXIF 스크러버, 무의존성 STORE ZIP/CRC-32 빌더, 50 MB Soft Cap 확인창, Canvas·Blob URL 즉시 메모리 해제 가드. |

---

## 기술 명세 카탈로그 (10개 분야 · 현재 147종 등재)

*(각 분야별 상세 기술 문서 `docs/tools/*.md`에는 현재 등재된 147종 도구의 엔진, 표준/공식, 입력 상한, 거부 사양, 저장 키가 정리되어 있습니다.)*

| 분야 (Bank) | 도구 수 | 주요 실행 엔진 / 브라우저 API | 상세 기술 명세 | 라이브 이동 |
| :--- | :---: | :--- | :--- | :--- |
| **01 · 이미지 & 그래픽** | **17종** | Canvas 2D, `createImageBitmap`, 자체 EXIF & STORE ZIP 파서 | [01-image.md](docs/tools/01-image.md) | [열기 ↗](https://ahatools.app/ko/image/) |
| **02 · PDF & 문서** | **15종** | `pdf-lib`, `@cantoo/pdf-lib`, `pdfjs-dist` (WASM/Worker), 제한 큐 | [02-pdf.md](docs/tools/02-pdf.md) | [열기 ↗](https://ahatools.app/ko/pdf/) |
| **03 · 텍스트 & 글쓰기** | **17종** | 유니코드 UTF-8/코드포인트 엔진, IME·로마자 변환, Web Speech | [03-text.md](docs/tools/03-text.md) | [열기 ↗](https://ahatools.app/ko/text/) |
| **04 · 일상/금융 계산기** | **20종** | `BigInt` 정밀 유리수 연산, 유클리드 GCD, Half-up·은행가 반올림 | [04-calc.md](docs/tools/04-calc.md) | [열기 ↗](https://ahatools.app/ko/calc/) |
| **05 · 날짜 & 시간** | **11종** | 민사력/ISO 8601 정수 연산, KASI 음력 테이블(`1900–2050`), `.ics` | [05-datetime.md](docs/tools/05-datetime.md) | [열기 ↗](https://ahatools.app/ko/datetime/) |
| **06 · 단위 변환기** | **11종** | `BigInt` 정밀·분수 인치(SI·IEC 2진 용량·평·근/돈·반지 호수) | [06-unit.md](docs/tools/06-unit.md) | [열기 ↗](https://ahatools.app/ko/unit/) |
| **07 · 집중 & 웰니스** | **10종** | 목표 타임스탬프·벽시계 동기화, Web Audio 합성, Wake Lock | [07-focus.md](docs/tools/07-focus.md) | [열기 ↗](https://ahatools.app/ko/focus/) |
| **08 · 하드웨어/오디오 진단** | **13종** | Web Audio(`0.8` 리미터), `MediaRecorder`, YIN 튜너, `pointerdown` CPS | [08-diagnostics.md](docs/tools/08-diagnostics.md) | [열기 ↗](https://ahatools.app/ko/diagnostics/) |
| **09 · 컬러 · CSS · 아트** | **9종** | 정수 sRGB, WCAG 2.1 명도 대비, 시드 기반 K-means, mm 단위 격자 | [09-color.md](docs/tools/09-color.md) | [열기 ↗](https://ahatools.app/ko/color/) |
| **10 · QR · 보안 · 개발 · 시뮬** | **24종** | `BarcodeDetector`+`zxing-wasm`, Web Crypto AES-GCM/HMAC, RFC/Cron 파서 | [10-dev.md](docs/tools/10-dev.md) | [열기 ↗](https://ahatools.app/ko/dev/) |

---

## 주요 기술 하이라이트

- **이중 도어 QR·바코드 스캐너 ([`MOD-092`](docs/tools/10-dev.md#2-qr--barcode-scanner-mod-092)):** Chrome/Edge 등 지원 기기에서는 네이티브 `BarcodeDetector`를 먼저 써서 추가 WASM 다운로드 없이 동작하고, iOS Safari·Firefox 등 미지원 환경에서는 자체 호스팅 `zxing-wasm`(~1 MB)을 필요 시 단 1회 로드합니다.
- **화질 손상 0% JPEG EXIF 제거기 ([`MOD-005`](docs/tools/01-image.md#5-exif-remover-mod-005)):** JPEG 마커 체인을 직접 파싱해 GPS·시리얼 번호 등 제거된 태그 목록을 출력하되, 이미지 압축 스캔 바이트(`SOS` 이후)는 재인코딩 없이 바이트 그대로 복사합니다.
- **사전 자가 검증 PDF 암호화·메타데이터 소거 ([`MOD-022`](docs/tools/02-pdf.md#8-pdf-password-mod-022) · [`MOD-023`](docs/tools/02-pdf.md#9-pdf-metadata-mod-023)):** 메모리에서 암호화·XMP 스트림 삭제 후 결과 바이트를 다시 열어 실제 잠금 여부와 잔여 XMP 부재를 검증한 뒤에만 다운로드를 제공합니다.
- **시계 비의존·정수 센트 금융/측정 벤치 ([`MOD-106`..`MOD-112`](docs/tools/10-dev.md)):** 복리·대출 상환표, 타자 WPM, 반응속도, 모스 부호 PARIS 타이밍 모두 보이는 입력값과 정수 연산만으로 계산되어 언제 어디서나 종이와 펜으로 재검산할 수 있습니다.
- **8,000 Hz 마우스 폴링 & YIN 튜너 ([`MOD-079`](docs/tools/08-diagnostics.md#6-mouse-polling-rate-tester-mod-079) · [`MOD-081`](docs/tools/08-diagnostics.md#8-metronome--440-hz-tuner-mod-081)):** 브라우저 `getCoalescedEvents()` 델타 측정 및 마이크 입력 기반 YIN 음정 분석을 로컬 메모리 안에서만 처리합니다.

---

## 지원 언어 현황

아하툴즈([https://ahatools.app](https://ahatools.app))는 현재 **10개 언어 전체가 라이브 서비스 중**입니다: **한국어(`/ko/`)**, **English(`/en/`)**, **日本語(`/ja/`)**, **简体中文(`/zh/`)**, **繁體中文(`/zh-hant/`)**, **Deutsch(`/de/`)**, **Español(`/es/`)**, **Français(`/fr/`)**, **Português(`/pt/`)**, **Italiano(`/it/`)**.

---

## 브랜드 에셋

[`assets/`](assets/logo.svg) 폴더에 벡터 아이콘과 배너 이미지를 함께 제공합니다:
- 대표 로고 / 앱 아이콘: [`assets/logo.svg`](assets/logo.svg) · [`assets/logo.png`](assets/logo.png) (`512x512` RGBA)
- 소셜 프리뷰 / 히어로 배너 (10개 언어): [`assets/og-en.png`](assets/og-en.png) · [`assets/og-ko.png`](assets/og-ko.png) · [`assets/og-ja.png`](assets/og-ja.png) · [`assets/og-zh.png`](assets/og-zh.png) · [`assets/og-zh-hant.png`](assets/og-zh-hant.png) · [`assets/og-de.png`](assets/og-de.png) · [`assets/og-es.png`](assets/og-es.png) · [`assets/og-fr.png`](assets/og-fr.png) · [`assets/og-pt.png`](assets/og-pt.png) · [`assets/og-it.png`](assets/og-it.png) (`1280x640`)
