<p align="center">
  <a href="README.md">English</a> · <a href="README.ko.md">한국어</a> · <a href="README.ja.md">日本語</a> · <a href="README.zh.md">简体中文</a> · <a href="README.zh-hant.md">繁體中文</a> · <a href="README.de.md">Deutsch</a> · <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · <strong>Português</strong> · <a href="README.it.md">Italiano</a>
</p>

<p align="center">
  <img src="assets/og-pt.png" alt="AhaTools — Todas as ferramentas rodam localmente no seu navegador" width="760" />
</p>

<h1 align="center">AhaTools — Arquitetura 100% local e especificações técnicas</h1>

<p align="center">
  <strong>100% no cliente · Zero uploads · Aritmética exata BigInt · WASM auto-hospedado · Sem rastreamento</strong>
</p>

<p align="center">
  <code>Suíte em expansão (147+ ferramentas documentadas)</code> · <code>10 categorias</code> · <code>PC · Tablet · Celular</code> · <code>Offline após carregar</code> · <a href="https://ahatools.app/pt/">Abrir AhaTools ↗</a>
</p>

---

**AhaTools** ([https://ahatools.app/pt/](https://ahatools.app/pt/)) é um conjunto estático em crescimento de **ferramentas de navegador de propósito único que rodam totalmente na memória do seu dispositivo** — computador, tablet ou smartphone.

> **Por que este repositório existe:** Em vez de depender de promessas de marketing, este arquivo documenta de forma verificável a **arquitetura no cliente, as APIs web usadas, as fórmulas matemáticas e regras de arredondamento, os limites de entrada, as recusas nomeadas e os limites de armazenamento** de cada ferramenta documentada. *(Apenas especificações técnicas: não inclui código-fonte nem infraestrutura interna; os documentos detalhados em `docs/` estão em inglês.)*

---

## Arquitetura: fronteira de privacidade de zero uploads

```mermaid
flowchart TB
  subgraph Client["Seu dispositivo (PC · Tablet · Navegador móvel)"]
    direction TB
    UI["App estático e painel multiabas\n(Fontes do sistema · Zero CDNs externos)"]
    PURE["Núcleos determinísticos em TypeScript\n(Frações BigInt · Parsers RFC · Binários EXIF/ZIP)"]
    NATIVE["APIs nativas do navegador\n(Web Crypto · Canvas 2D · Web Audio · Speech · PointerEvent)"]
    WASM["WASM auto-hospedado sob demanda\n(/wasm/zxing_reader.wasm · pdfjs worker)"]
    STORE["Armazenamento local apenas de preferências\nsessionStorage (at.tabs.v1)\nlocalStorage (apenas opções de UI, ZERO arquivos/entradas)"]

    UI --> PURE
    UI --> NATIVE
    UI --> WASM
    UI -.->|"Apenas preferências (nunca dados do usuário)"| STORE
  end

  Edge["Origem estática (ahatools.app)\nServe apenas HTML/JS/CSS/WASM"]
  Edge -->|"Carga inicial / GET mesma origem"| UI
  Client -.-x|"ZERO uploads de arquivos · ZERO texto enviado · Sem API"| Edge
```

---

## Verifique em 30 segundos

1. Abra qualquer ferramenta — por exemplo [Removedor de EXIF](https://ahatools.app/pt/tools/exif-remover/), [Decodificador JWT](https://ahatools.app/pt/tools/jwt-decoder/) ou [Senha em PDF](https://ahatools.app/pt/tools/protect-pdf/).
2. Pressione `F12` (**DevTools → Network**), marque **Preserve log** e limpe o histórico.
3. Envie uma foto ou PDF, cole um token ou faça cálculos — você verá **0 requisições de saída** contendo seus dados.
4. Após o carregamento inicial, ative o modo **Offline** (ou modo avião no celular) — conversões, comparação de texto, geração de QR e edição em canvas continuam funcionando normalmente.

---

## Quatro princípios centrais de engenharia

| Documento de arquitetura (EN) | O que é garantido |
| :--- | :--- |
| **[Zero-Upload Security & Sandbox](docs/architecture/zero-upload-security.md)** | Sem APIs de upload, sem Google Fonts ou CDNs externos, aleatoriedade CSPRNG exclusiva da Web Crypto, isolamento de abas em `sessionStorage` (sem URLs `?tabs=`), `localStorage` restrito a preferências e 3 níveis de fallback para download em WebView. |
| **[Determinism & Exact Arithmetic](docs/architecture/determinism-arithmetic.md)** | Matemática exata com inteiros e frações `BigInt` em vez de erro IEEE 754, arredondamento explícito **Half-up**, reprodutibilidade independente do relógio e recusas nomeadas em vez de truncamento silencioso. |
| **[Media, PDF & Self-Hosted WASM Pipeline](docs/architecture/media-wasm-engines.md)** | Leitor duplo `BarcodeDetector` nativo + `zxing-wasm` auto-hospedado, `pdfjs-dist` + `pdf-lib`/`@cantoo/pdf-lib`, limpador JPEG EXIF sem perda, gravador STORE ZIP/CRC-32 próprio, aviso suave de 50 MB e liberação explícita de RAM. |

---

## Catálogo técnico (10 categorias · 147 ferramentas atuais)

| Categoria (Bank) | Ferramentas | Motores / APIs web principais | Especificação (EN) | Ao vivo |
| :--- | :---: | :--- | :--- | :--- |
| **01 · Imagem e gráficos** | **17** | Canvas 2D, `createImageBitmap`, parsers `EXIF` e `STORE ZIP` próprios | [01-image.md](docs/tools/01-image.md) | [Abrir ↗](https://ahatools.app/pt/image/) |
| **02 · PDF e documentos** | **15** | `pdf-lib`, `@cantoo/pdf-lib`, `pdfjs-dist` (WASM/Worker), fila limitada | [02-pdf.md](docs/tools/02-pdf.md) | [Abrir ↗](https://ahatools.app/pt/pdf/) |
| **03 · Texto e escrita** | **17** | Motores Unicode UTF-8/code points, IME e romanização, Web Speech | [03-text.md](docs/tools/03-text.md) | [Abrir ↗](https://ahatools.app/pt/text/) |
| **04 · Cálculo e finanças** | **20** | Aritmética racional exata `BigInt`, MDC euclidiano, Half-up / bancário | [04-calc.md](docs/tools/04-calc.md) | [Abrir ↗](https://ahatools.app/pt/calc/) |
| **05 · Data e hora** | **11** | Matemática civil/ISO 8601, tabela lunar KASI (`1900–2050`), `.ics` | [05-datetime.md](docs/tools/05-datetime.md) | [Abrir ↗](https://ahatools.app/pt/datetime/) |
| **06 · Conversores de unidades** | **11** | Frações exatas `BigInt` e polegadas fracionárias (SI, IEC, medidas) | [06-unit.md](docs/tools/06-unit.md) | [Abrir ↗](https://ahatools.app/pt/unit/) |
| **07 · Foco e bem-estar** | **10** | Cronômetros sincronizados ao horário-alvo, Web Audio, Wake Lock | [07-focus.md](docs/tools/07-focus.md) | [Abrir ↗](https://ahatools.app/pt/focus/) |
| **08 · Diagnóstico de hardware** | **13** | Web Audio (`<= 0.8`), `MediaRecorder`, afinador YIN, CPS `pointerdown` | [08-diagnostics.md](docs/tools/08-diagnostics.md) | [Abrir ↗](https://ahatools.app/pt/diagnostics/) |
| **09 · Cor, CSS e arte** | **9** | sRGB inteiro, contraste WCAG 2.1, K-means com semente, grade mm | [09-color.md](docs/tools/09-color.md) | [Abrir ↗](https://ahatools.app/pt/color/) |
| **10 · QR, segurança e dev** | **24** | `BarcodeDetector` + `zxing-wasm`, Web Crypto, parsers RFC/Cron | [10-dev.md](docs/tools/10-dev.md) | [Abrir ↗](https://ahatools.app/pt/dev/) |

---

## Idiomas disponíveis (10 idiomas ao vivo)

AhaTools ([https://ahatools.app](https://ahatools.app)) está no ar em **English (`/en/`)**, **한국어 (`/ko/`)**, **日本語 (`/ja/`)**, **简体中文 (`/zh/`)**, **繁體中文 (`/zh-hant/`)**, **Deutsch (`/de/`)**, **Español (`/es/`)**, **Français (`/fr/`)**, **Português (`/pt/`)** e **Italiano (`/it/`)**.

---

## Recursos de marca

Os ícones vetoriais e banners estão disponíveis em [`assets/`](assets/logo.svg):
- Logotipo / ícone do app: [`assets/logo.svg`](assets/logo.svg) · [`assets/logo.png`](assets/logo.png) (`512x512` RGBA)
- Banner em português: [`assets/og-pt.png`](assets/og-pt.png) (`1280x640`)
