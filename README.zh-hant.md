<p align="center">
  <a href="README.md">English</a> · <a href="README.ko.md">한국어</a> · <a href="README.ja.md">日本語</a> · <a href="README.zh.md">简体中文</a> · <strong>繁體中文</strong> · <a href="README.de.md">Deutsch</a> · <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <a href="README.pt.md">Português</a> · <a href="README.it.md">Italiano</a>
</p>

<p align="center">
  <img src="assets/og-zh-hant.png" alt="AhaTools — 所有工具皆在您的瀏覽器本機執行" width="760" />
</p>

<h1 align="center">AhaTools — 100% 本機用戶端架構與技術規格說明</h1>

<p align="center">
  <strong>100% 用戶端執行 · 零伺服器上傳 · 精確整數運算 · 自託管 WASM · 零追蹤</strong>
</p>

<p align="center">
  <code>持續擴充套件 (已收錄 147+ 工具)</code> · <code>10 大分類</code> · <code>PC · 平板 · 手機支援</code> · <code>載入後可離線使用</code> · <a href="https://ahatools.app/zh-hant/">開啟 AhaTools ↗</a>
</p>

---

**AhaTools**（[https://ahatools.app/zh-hant/](https://ahatools.app/zh-hant/)）是一個持續擴充的靜態網頁工具台，**所有運算與檔案處理皆完全在您裝置的瀏覽器記憶體中執行**。

> **本儲存庫說明：** 本儲存庫不靠行銷口號，而是面向開發者與資安人員公開每項已收錄工具的**本機執行邊界、使用 Web API、數學／四捨五入規則、輸入上限、明確拒絕（Refusal）政策與本機儲存邊界**。*（僅收錄技術規格文件，不含原始碼與內部基礎設施資訊；各分類詳細規格以英文維護。）*

---

## 架構：零上傳隱私邊界

```mermaid
flowchart TB
  subgraph Client["您的裝置（PC · 平板 · 手機瀏覽器）"]
    direction TB
    UI["靜態應用程式外殼與多分頁工作台\n（僅使用系統字型 · 零外部 CDN）"]
    PURE["確定性 TypeScript 核心\n（BigInt 有理數 · RFC 解析器 · EXIF/ZIP 二進位）"]
    NATIVE["瀏覽器內建 API\n（Web Crypto · Canvas 2D · Web Audio · Speech · PointerEvent）"]
    WASM["按需載入自託管 WASM\n（/wasm/zxing_reader.wasm · pdfjs worker）"]
    STORE["僅限偏好的本機儲存空間\nsessionStorage (at.tabs.v1)\nlocalStorage（僅儲存設定，零檔案/輸入內容）"]

    UI --> PURE
    UI --> NATIVE
    UI --> WASM
    UI -.->|"僅限 UI 設定（絕不儲存使用者資料）"| STORE
  end

  Edge["靜態來源站 (ahatools.app)\n僅發佈靜態 HTML/JS/CSS/WASM"]
  Edge -->|"首次連線 / 按需同源 GET"| UI
  Client -.-x|"零檔案上傳 · 零文字傳送 · 無後端 API"| Edge
```

---

## 30 秒自行驗證

1. 開啟任一工具，例如 [EXIF 移除器](https://ahatools.app/zh-hant/tools/exif-remover/)、[JWT 解碼器](https://ahatools.app/zh-hant/tools/jwt-decoder/) 或 [PDF 密碼保護](https://ahatools.app/zh-hant/tools/protect-pdf/)。
2. 按 `F12` 開啟 **DevTools → Network**，勾選 **Preserve log** 並清除紀錄。
3. 拖入照片／PDF、貼上權杖或執行計算，確認**夾帶使用者資料的外部請求為 0 筆**。
4. 載入完成後切換至 **Offline（離線）** 模式（或手機飛航模式），轉換、文字比對、QR Code 產生與影像編輯仍可正常執行。

---

## 四項核心工程原則

| 架構文件（英文） | 核心保障 |
| :--- | :--- |
| **[Zero-Upload Security & Sandbox](docs/architecture/zero-upload-security.md)** | 無上傳後端 API、停用 Google Fonts 與第三方 CDN、僅用 Web Crypto CSPRNG、`sessionStorage` 隔離分頁狀態（無 `?tabs=` 網址外洩）、僅限設定的 `localStorage`、內建瀏覽器三階段下載備援。 |
| **[Determinism & Exact Arithmetic](docs/architecture/determinism-arithmetic.md)** | 以 `BigInt` 整數與有理數消除 IEEE 754 浮點誤差、一致的 **Half-up** 四捨五入規則、獨立於系統時鐘的可重現性，以及「拒絕而非靜默截斷」的具名拒絕規則。 |
| **[Media, PDF & Self-Hosted WASM Pipeline](docs/architecture/media-wasm-engines.md)** | 原生 `BarcodeDetector` + 自託管 `zxing-wasm` 雙通道掃描、`pdfjs-dist`·`pdf-lib`·`@cantoo/pdf-lib`、無損 JPEG EXIF 清除、零相依 STORE ZIP/CRC-32、50 MB 軟上限確認與記憶體即時釋放。 |

---

## 技術目錄（10 大分類 · 目前收錄 147 款工具）

| 分類（Bank） | 工具數 | 主要引擎 / Web API | 詳細規格（英文） | 線上開啟 |
| :--- | :---: | :--- | :--- | :--- |
| **01 · 影像與圖形** | **17** | Canvas 2D、`createImageBitmap`、自研 EXIF & STORE ZIP 解析 | [01-image.md](docs/tools/01-image.md) | [開啟 ↗](https://ahatools.app/zh-hant/image/) |
| **02 · PDF 與文件** | **15** | `pdf-lib`、`@cantoo/pdf-lib`、`pdfjs-dist`（WASM/Worker）、限流佇列 | [02-pdf.md](docs/tools/02-pdf.md) | [開啟 ↗](https://ahatools.app/zh-hant/pdf/) |
| **03 · 文字與寫作** | **17** | Unicode UTF-8/碼點引擎、輸入法與羅馬字轉換、Web Speech | [03-text.md](docs/tools/03-text.md) | [開啟 ↗](https://ahatools.app/zh-hant/text/) |
| **04 · 計算與財務** | **20** | `BigInt` 精確有理數、歐幾里得 GCD、Half-up / 銀行家捨入 | [04-calc.md](docs/tools/04-calc.md) | [開啟 ↗](https://ahatools.app/zh-hant/calc/) |
| **05 · 日期與時間** | **11** | 公曆/ISO 8601 整數計算、KASI 農曆表（`1900–2050`）、`.ics` | [05-datetime.md](docs/tools/05-datetime.md) | [開啟 ↗](https://ahatools.app/zh-hant/datetime/) |
| **06 · 單位換算** | **11** | `BigInt` 精確分數與分數英吋（SI、IEC、坪、斤/錢、戒圍） | [06-unit.md](docs/tools/06-unit.md) | [開啟 ↗](https://ahatools.app/zh-hant/unit/) |
| **07 · 專注與健康** | **10** | 目標時間戳記同步、Web Audio 合成、Screen Wake Lock | [07-focus.md](docs/tools/07-focus.md) | [開啟 ↗](https://ahatools.app/zh-hant/focus/) |
| **08 · 硬體與音訊診斷** | **13** | Web Audio（`0.8` 限幅）、`MediaRecorder`、YIN 音高、`pointerdown` CPS | [08-diagnostics.md](docs/tools/08-diagnostics.md) | [開啟 ↗](https://ahatools.app/zh-hant/diagnostics/) |
| **09 · 色彩、CSS 與藝術** | **9** | 整數 sRGB、WCAG 2.1 對比度、固定種子 K-means、mm 網格 | [09-color.md](docs/tools/09-color.md) | [開啟 ↗](https://ahatools.app/zh-hant/color/) |
| **10 · QR、資安與開發** | **24** | `BarcodeDetector` + `zxing-wasm`、Web Crypto AES-GCM/HMAC、RFC/Cron | [10-dev.md](docs/tools/10-dev.md) | [開啟 ↗](https://ahatools.app/zh-hant/dev/) |

---

## 多語言支援（10 種語言皆已上線）

AhaTools（[https://ahatools.app](https://ahatools.app)）目前已上線 **English (`/en/`)**、**한국어 (`/ko/`)**、**日本語 (`/ja/`)**、**简体中文 (`/zh/`)**、**繁體中文 (`/zh-hant/`)**、**Deutsch (`/de/`)**、**Español (`/es/`)**、**Français (`/fr/`)**、**Português (`/pt/`)**、**Italiano (`/it/`)** 共 10 種語言。

---

## 品牌素材

[`assets/`](assets/logo.svg) 目錄內附向量圖示與在地化橫幅：
- 標誌 / 應用程式圖示：[`assets/logo.svg`](assets/logo.svg) · [`assets/logo.png`](assets/logo.png)（`512x512` RGBA）
- 繁體中文橫幅：[`assets/og-zh-hant.png`](assets/og-zh-hant.png)（`1280x640`）
