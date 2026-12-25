<p align="center">
  <a href="README.md">English</a> · <a href="README.ko.md">한국어</a> · <a href="README.ja.md">日本語</a> · <strong>简体中文</strong> · <a href="README.zh-hant.md">繁體中文</a> · <a href="README.de.md">Deutsch</a> · <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <a href="README.pt.md">Português</a> · <a href="README.it.md">Italiano</a>
</p>

<p align="center">
  <img src="assets/og-zh.png" alt="AhaTools — 所有工具均在您的浏览器本地运行" width="760" />
</p>

<h1 align="center">AhaTools — 100% 本地客户端架构与技术规格说明</h1>

<p align="center">
  <strong>100% 客户端运行 · 零服务器上传 · 精确整数运算 · 自托管 WASM · 零追踪</strong>
</p>

<p align="center">
  <code>持续扩展套件 (已收录 147+ 工具)</code> · <code>10 大分类</code> · <code>PC · 平板 · 手机适配</code> · <code>加载后可离线使用</code> · <a href="https://ahatools.app/zh/">打开 AhaTools ↗</a>
</p>

---

**AhaTools**（[https://ahatools.app/zh/](https://ahatools.app/zh/)）是一个持续扩展的静态网页工具台，**所有计算与文件处理均完全在您设备的浏览器内存中执行**。

> **本仓库说明：** 本仓库不依赖营销话术，而是面向开发者与安全人员公开每个已收录工具的**客户端执行边界、调用的 Web API、数学/舍入规则、输入上限、明确拒绝（Refusal）策略与本地存储边界**。*（仅包含技术规格文档，不含源码与内部基础设施信息；详细分项规格为英文。）*

---

## 架构：零上传隐私边界

```mermaid
flowchart TB
  subgraph Client["您的设备（PC · 平板 · 手机浏览器）"]
    direction TB
    UI["静态应用外壳与多标签工作台\n（仅用系统字体 · 零外部 CDN）"]
    PURE["确定性 TypeScript 核心\n（BigInt 有理数 · RFC 解析器 · EXIF/ZIP 二进制）"]
    NATIVE["浏览器原生 API\n（Web Crypto · Canvas 2D · Web Audio · Speech · PointerEvent）"]
    WASM["按需加载自托管 WASM\n（/wasm/zxing_reader.wasm · pdfjs worker）"]
    STORE["仅限偏好的本地存储\nsessionStorage (at.tabs.v1)\nlocalStorage（仅保存设置，零文件/输入内容）"]

    UI --> PURE
    UI --> NATIVE
    UI --> WASM
    UI -.->|"仅限 UI 设置（从不保存用户数据）"| STORE
  end

  Edge["静态源站 (ahatools.app)\n仅分发静态 HTML/JS/CSS/WASM"]
  Edge -->|"首次访问 / 按需同源 GET"| UI
  Client -.-x|"零文件上传 · 零文本发送 · 无后端 API"| Edge
```

---

## 30 秒自行验证

1. 打开任意工具，例如 [EXIF 移除器](https://ahatools.app/zh/tools/exif-remover/)、[JWT 解码器](https://ahatools.app/zh/tools/jwt-decoder/) 或 [PDF 密码保护](https://ahatools.app/zh/tools/protect-pdf/)。
2. 按 `F12` 打开 **DevTools → Network**，勾选 **Preserve log** 并清空日志。
3. 拖入照片/PDF、粘贴令牌或执行计算，确认**携带用户数据的外部请求为 0 条**。
4. 加载完成后开启 **Offline（离线）** 模式（或手机飞行模式），转换、文本对比、二维码生成与图像编辑仍可正常运行。

---

## 四项核心工程原则

| 架构文档（英文） | 核心保障 |
| :--- | :--- |
| **[Zero-Upload Security & Sandbox](docs/architecture/zero-upload-security.md)** | 无上传后端 API、禁用 Google Fonts 与第三方 CDN、仅用 Web Crypto CSPRNG、`sessionStorage` 隔离标签状态（无 `?tabs=` 泄露）、仅限设置的 `localStorage`、内置浏览器三阶下载回退。 |
| **[Determinism & Exact Arithmetic](docs/architecture/determinism-arithmetic.md)** | 以 `BigInt` 整数与有理数消除 IEEE 754 浮点误差、统一的 **Half-up** 舍入规则、脱离系统时钟的可复现性，以及“拒绝而非静默截断”的命名拒绝规则。 |
| **[Media, PDF & Self-Hosted WASM Pipeline](docs/architecture/media-wasm-engines.md)** | 原生 `BarcodeDetector` + 自托管 `zxing-wasm` 双通道扫码、`pdfjs-dist`·`pdf-lib`·`@cantoo/pdf-lib`、无损 JPEG EXIF 清除、零依赖 STORE ZIP/CRC-32、50 MB 软上限提示与内存即时释放。 |

---

## 技术目录（10 大分类 · 当前收录 147 款工具）

| 分类（Bank） | 工具数 | 主要引擎 / Web API | 详细规格（英文） | 在线打开 |
| :--- | :---: | :--- | :--- | :--- |
| **01 · 图像与图形** | **17** | Canvas 2D、`createImageBitmap`、自研 EXIF & STORE ZIP 解析 | [01-image.md](docs/tools/01-image.md) | [打开 ↗](https://ahatools.app/zh/image/) |
| **02 · PDF 与文档** | **15** | `pdf-lib`、`@cantoo/pdf-lib`、`pdfjs-dist`（WASM/Worker）、限流队列 | [02-pdf.md](docs/tools/02-pdf.md) | [打开 ↗](https://ahatools.app/zh/pdf/) |
| **03 · 文本与写作** | **17** | Unicode UTF-8/码点引擎、输入法与罗马音转换、Web Speech | [03-text.md](docs/tools/03-text.md) | [打开 ↗](https://ahatools.app/zh/text/) |
| **04 · 计算与财务** | **20** | `BigInt` 精确有理数、欧几里得 GCD、Half-up / 银行家舍入 | [04-calc.md](docs/tools/04-calc.md) | [打开 ↗](https://ahatools.app/zh/calc/) |
| **05 · 日期与时间** | **11** | 公历/ISO 8601 整数计算、KASI 农历表（`1900–2050`）、`.ics` | [05-datetime.md](docs/tools/05-datetime.md) | [打开 ↗](https://ahatools.app/zh/datetime/) |
| **06 · 单位换算** | **11** | `BigInt` 精确分数与分数英寸（SI、IEC、坪、斤/钱、戒圈） | [06-unit.md](docs/tools/06-unit.md) | [打开 ↗](https://ahatools.app/zh/unit/) |
| **07 · 专注与健康** | **10** | 目标时间戳同步、Web Audio 合成、Screen Wake Lock | [07-focus.md](docs/tools/07-focus.md) | [打开 ↗](https://ahatools.app/zh/focus/) |
| **08 · 硬件与音频诊断** | **13** | Web Audio（`0.8` 限幅）、`MediaRecorder`、YIN 音高、`pointerdown` CPS | [08-diagnostics.md](docs/tools/08-diagnostics.md) | [打开 ↗](https://ahatools.app/zh/diagnostics/) |
| **09 · 颜色、CSS 与艺术** | **9** | 整数 sRGB、WCAG 2.1 对比度、固定种子 K-means、mm 网格 | [09-color.md](docs/tools/09-color.md) | [打开 ↗](https://ahatools.app/zh/color/) |
| **10 · 二维码、安全与开发** | **24** | `BarcodeDetector` + `zxing-wasm`、Web Crypto AES-GCM/HMAC、RFC/Cron | [10-dev.md](docs/tools/10-dev.md) | [打开 ↗](https://ahatools.app/zh/dev/) |

---

## 多语言支持（10 种语言已全部上线）

AhaTools（[https://ahatools.app](https://ahatools.app)）现已上线 **English (`/en/`)**、**한국어 (`/ko/`)**、**日本語 (`/ja/`)**、**简体中文 (`/zh/`)**、**繁體中文 (`/zh-hant/`)**、**Deutsch (`/de/`)**、**Español (`/es/`)**、**Français (`/fr/`)**、**Português (`/pt/`)**、**Italiano (`/it/`)** 共 10 种语言。

---

## 品牌资源

[`assets/`](assets/logo.svg) 目录包含矢量图标与本地化横幅：
- 标志 / 应用图标：[`assets/logo.svg`](assets/logo.svg) · [`assets/logo.png`](assets/logo.png)（`512x512` RGBA）
- 简体中文横幅：[`assets/og-zh.png`](assets/og-zh.png)（`1280x640`）
