<p align="center">
  <a href="README.md">English</a> · <a href="README.ko.md">한국어</a> · <strong>日本語</strong> · <a href="README.zh.md">简体中文</a> · <a href="README.zh-hant.md">繁體中文</a> · <a href="README.de.md">Deutsch</a> · <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <a href="README.pt.md">Português</a> · <a href="README.it.md">Italiano</a>
</p>

<p align="center">
  <img src="assets/og-ja.png" alt="AhaTools — すべての処理はお使いの端末のブラウザ内で実行されます" width="760" />
</p>

<h1 align="center">AhaTools — 100% ローカル処理アーキテクチャ & 技術仕様</h1>

<p align="center">
  <strong>100% クライアントサイド · サーバー送信 0バイト · 精密整数演算 · 自前ホスト WASM · トラッキングなし</strong>
</p>

<p align="center">
  <code>拡張型スイート (147種+ 掲載)</code> · <code>10カテゴリ</code> · <code>PC・タブレット・モバイル対応</code> · <code>読み込み後オフライン動作</code> · <a href="https://ahatools.app/ja/">AhaTools を開く ↗</a>
</p>

---

**AhaTools**（[https://ahatools.app/ja/](https://ahatools.app/ja/)）は、PC・タブレット・スマートフォンの**ブラウザ内メモリだけですべての演算・ファイル処理を完結させる拡張型ユーティリティデッキ**です。

> **このリポジトリの目的:** マーケティング文句ではなく、開発者やセキュリティ担当者が直接確認できるよう、掲載ツールの**ローカル実行構造、利用 Web API、数学・丸め規則、入力上限、明示的な拒否（Refusal）ルール、ローカル保存境界**をまとめた技術仕様アーカイブです。*（ソースコード本体や内部インフラ情報は含みません。詳細技術仕様書は英語で管理しています。）*

---

## アーキテクチャ：ゼロアップロードのプライバシー境界

```mermaid
flowchart TB
  subgraph Client["お使いの端末（PC・タブレット・モバイルブラウザ）"]
    direction TB
    UI["静的アプリシェル & マルチタブデッキ\n（OS標準フォントのみ・外部CDN 0件）"]
    PURE["決定論的 TypeScript コア\n（BigInt 有理数・RFCパーサー・EXIF/ZIPバイナリ）"]
    NATIVE["ブラウザ内蔵 API\n（Web Crypto・Canvas 2D・Web Audio・Speech・PointerEvent）"]
    WASM["遅延ロード自前ホスト WASM\n（/wasm/zxing_reader.wasm・pdfjs worker）"]
    STORE["制限付き設定専用ローカル保存\nsessionStorage (at.tabs.v1)\nlocalStorage（UI設定のみ・ファイル/入力値 0バイト）"]

    UI --> PURE
    UI --> NATIVE
    UI --> WASM
    UI -.->|"設定値のみ（入力データ未保存）"| STORE
  end

  Edge["静的オリジン (ahatools.app)\nHTML/JS/CSS/WASM 静的ファイルのみ配信"]
  Edge -->|"初回ページ / 必要時の同一オリジン GET"| UI
  Client -.-x|"ファイル送信 0件・入力テキスト送信 0件・API通信なし"| Edge
```

---

## 30秒で直接検証する方法

1. 任意のツールを開きます（例：[EXIF 除去ツール](https://ahatools.app/ja/tools/exif-remover/)、[JWT デコーダー](https://ahatools.app/ja/tools/jwt-decoder/)、[PDF パスワード](https://ahatools.app/ja/tools/protect-pdf/)）。
2. `F12` で **DevTools → Network** を開き、**Preserve log** を有効にしてクリアします。
3. 写真や PDF のドロップ、トークン貼り付け、計算などを実行し、**入力データを含む外部リクエストが 0件**であることを確認します。
4. 読み込み後に **Offline** モード（モバイルなら機内モード）を有効にしても、変換・差分比較・QR作成・画像編集などがそのまま動作します。

---

## 4つのエンジニアリング原則

| アーキテクチャ文書（英語） | 保証する内容 |
| :--- | :--- |
| **[Zero-Upload Security & Sandbox](docs/architecture/zero-upload-security.md)** | バックエンドアップロードAPIなし、Google Fonts等の外部CDN排除、Web Crypto CSPRNG乱数、`sessionStorage` タブ隔離（`?tabs=` URL漏洩なし）、設定専用 `localStorage`、アプリ内WebViewの3段階ダウンロードフォールバック。 |
| **[Determinism & Exact Arithmetic](docs/architecture/determinism-arithmetic.md)** | IEEE 754 浮動小数点誤差を避ける `BigInt` 整数・有理数演算、一貫した **Half-up** 丸め規則、時計非依存の再現性、勝手な切り捨てを行わない**明示的拒否（Named Refusal）**ルール。 |
| **[Media, PDF & Self-Hosted WASM Pipeline](docs/architecture/media-wasm-engines.md)** | ネイティブ `BarcodeDetector`＋自前ホスト `zxing-wasm` 二重スキャナー、`pdfjs-dist`・`pdf-lib`・`@cantoo/pdf-lib`、無損失 JPEG EXIF 除去、依存ゼロ STORE ZIP/CRC-32、50 MB 確認ダイアログ、メモリ即時解放ガード。 |

---

## 技術カタログ（10分野 · 現在 147種 掲載）

| 分野（Bank） | ツール数 | 主なエンジン / Web API | 詳細仕様（英語） | ライブ |
| :--- | :---: | :--- | :--- | :--- |
| **01 · 画像 & グラフィック** | **17** | Canvas 2D、`createImageBitmap`、独自 EXIF & STORE ZIP パーサー | [01-image.md](docs/tools/01-image.md) | [開く ↗](https://ahatools.app/ja/image/) |
| **02 · PDF & ドキュメント** | **15** | `pdf-lib`、`@cantoo/pdf-lib`、`pdfjs-dist`（WASM/Worker）、制限キュー | [02-pdf.md](docs/tools/02-pdf.md) | [開く ↗](https://ahatools.app/ja/pdf/) |
| **03 · テキスト & 執筆** | **17** | Unicode UTF-8/コードポイント、IME・ローマ字変換、Web Speech | [03-text.md](docs/tools/03-text.md) | [開く ↗](https://ahatools.app/ja/text/) |
| **04 · 計算 & 金融** | **20** | `BigInt` 精密有理数演算、ユークリッド互除法、Half-up・銀行丸め | [04-calc.md](docs/tools/04-calc.md) | [開く ↗](https://ahatools.app/ja/calc/) |
| **05 · 日付 & 時刻** | **11** | 民法暦/ISO 8601 整数演算、KASI 陰暦表（`1900–2050`）、`.ics` | [05-datetime.md](docs/tools/05-datetime.md) | [開く ↗](https://ahatools.app/ja/datetime/) |
| **06 · 単位変換** | **11** | `BigInt` 精密分数・分数インチ（SI・IEC・坪・斤/銭・指輪サイズ） | [06-unit.md](docs/tools/06-unit.md) | [開く ↗](https://ahatools.app/ja/unit/) |
| **07 · 集中 & ウェルネス** | **10** | 目標タイムスタンプ同期、Web Audio 合成、Screen Wake Lock | [07-focus.md](docs/tools/07-focus.md) | [開く ↗](https://ahatools.app/ja/focus/) |
| **08 · ハードウェア / 音声診断** | **13** | Web Audio（`0.8` リミッター）、`MediaRecorder`、YIN 音程、`pointerdown` CPS | [08-diagnostics.md](docs/tools/08-diagnostics.md) | [開く ↗](https://ahatools.app/ja/diagnostics/) |
| **09 · カラー・CSS・アート** | **9** | 整数 sRGB、WCAG 2.1 コントラスト、シード K-means、mm 方眼 | [09-color.md](docs/tools/09-color.md) | [開く ↗](https://ahatools.app/ja/color/) |
| **10 · QR・セキュリティ・開発** | **24** | `BarcodeDetector`＋`zxing-wasm`、Web Crypto AES-GCM/HMAC、RFC/Cron | [10-dev.md](docs/tools/10-dev.md) | [開く ↗](https://ahatools.app/ja/dev/) |

---

## 対応言語（10言語ライブ提供中）

AhaTools（[https://ahatools.app](https://ahatools.app)）は、**English (`/en/`)**・**한국어 (`/ko/`)**・**日本語 (`/ja/`)**・**简体中文 (`/zh/`)**・**繁體中文 (`/zh-hant/`)**・**Deutsch (`/de/`)**・**Español (`/es/`)**・**Français (`/fr/`)**・**Português (`/pt/`)**・**Italiano (`/it/`)** の10言語で提供中です。

---

## ブランドアセット

[`assets/`](assets/logo.svg) フォルダにベクターアイコンと各言語バナーを同梱しています：
- ロゴ / アプリアイコン：[`assets/logo.svg`](assets/logo.svg) · [`assets/logo.png`](assets/logo.png)（`512x512` RGBA）
- 言語別ヒーローバナー：[`assets/og-ja.png`](assets/og-ja.png)（`1280x640`）
