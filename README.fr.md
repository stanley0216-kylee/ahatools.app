<p align="center">
  <a href="README.md">English</a> · <a href="README.ko.md">한국어</a> · <a href="README.ja.md">日本語</a> · <a href="README.zh.md">简体中文</a> · <a href="README.zh-hant.md">繁體中文</a> · <a href="README.de.md">Deutsch</a> · <a href="README.es.md">Español</a> · <strong>Français</strong> · <a href="README.pt.md">Português</a> · <a href="README.it.md">Italiano</a>
</p>

<p align="center">
  <img src="assets/og-fr.png" alt="AhaTools — Chaque outil s'exécute localement dans votre navigateur" width="760" />
</p>

<h1 align="center">AhaTools — Architecture 100 % locale et spécifications techniques</h1>

<p align="center">
  <strong>100 % côté client · Zéro envoi serveur · Arithmétique exacte BigInt · WASM auto-hébergé · Sans pistage</strong>
</p>

<p align="center">
  <code>Suite évolutive (147+ outils documentés)</code> · <code>10 catégories</code> · <code>PC · Tablette · Mobile</code> · <code>Hors ligne après chargement</code> · <a href="https://ahatools.app/fr/">Ouvrir AhaTools ↗</a>
</p>

---

**AhaTools** ([https://ahatools.app/fr/](https://ahatools.app/fr/)) est une suite statique en expansion d'**outils web à usage unique qui s'exécutent intégralement dans la mémoire de votre navigateur** — ordinateur, tablette ou smartphone.

> **Objectif de ce dépôt :** Plutôt que de vous demander de croire des promesses marketing, ce dépôt publie de manière vérifiable l'**architecture côté client, les API web utilisées, les formules mathématiques et règles d'arrondi, les limites d'entrée, les refus nommés et les frontières de stockage** de chaque outil documenté. *(Spécifications techniques uniquement : aucun code source ni donnée d'infrastructure interne ; la documentation détaillée sous `docs/` est en anglais.)*

---

## Architecture : frontière de confidentialité zéro envoi

```mermaid
flowchart TB
  subgraph Client["Votre appareil (PC · Tablette · Navigateur mobile)"]
    direction TB
    UI["Interface statique et deck multi-onglets\n(Polices système uniquement · Zéro CDN externe)"]
    PURE["Cœurs déterministes TypeScript\n(Fractions BigInt · Parseurs RFC · Binaires EXIF/ZIP)"]
    NATIVE["API natives du navigateur\n(Web Crypto · Canvas 2D · Web Audio · Speech · PointerEvent)"]
    WASM["WASM auto-hébergé à la demande\n(/wasm/zxing_reader.wasm · pdfjs worker)"]
    STORE["Stockage local limité aux préférences\nsessionStorage (at.tabs.v1)\nlocalStorage (options UI uniquement, ZÉRO fichier/saisie)"]

    UI --> PURE
    UI --> NATIVE
    UI --> WASM
    UI -.->|"Préférences uniquement (jamais de données utilisateur)"| STORE
  end

  Edge["Origine statique (ahatools.app)\nSert uniquement HTML/JS/CSS/WASM"]
  Edge -->|"Chargement initial / GET même origine"| UI
  Client -.-x|"ZÉRO envoi de fichier · ZÉRO texte transmis · Aucune API"| Edge
```

---

## Vérifiez par vous-même en 30 secondes

1. Ouvrez n'importe quel outil — par exemple [Suppresseur EXIF](https://ahatools.app/fr/tools/exif-remover/), [Décodeur JWT](https://ahatools.app/fr/tools/jwt-decoder/) ou [Mot de passe PDF](https://ahatools.app/fr/tools/protect-pdf/).
2. Appuyez sur `F12` (**DevTools → Network**), cochez **Preserve log** et videz le journal.
3. Déposez une photo ou un PDF, collez un jeton ou lancez un calcul — vous constaterez **0 requête sortante** contenant vos données.
4. Une fois la page chargée, activez le mode **Offline** (ou le mode avion sur mobile) — conversions, comparaisons de texte, génération QR et édition sur canevas fonctionnent toujours hors ligne.

---

## Quatre principes clés d'ingénierie

| Document d'architecture (EN) | Ce qui est garanti |
| :--- | :--- |
| **[Zero-Upload Security & Sandbox](docs/architecture/zero-upload-security.md)** | Aucune API d'envoi, aucune police Google ni CDN tiers, aléatoire CSPRNG exclusivement via Web Crypto, isolation des onglets dans `sessionStorage` (sans URL `?tabs=`), `localStorage` réservé aux réglages et 3 niveaux de repli de téléchargement pour WebView. |
| **[Determinism & Exact Arithmetic](docs/architecture/determinism-arithmetic.md)** | Arithmétique exacte par entiers et fractions `BigInt` sans dérive IEEE 754, arrondi explicite **Half-up**, reproductibilité indépendante de l'horloge et refus nommés plutôt que troncature silencieuse. |
| **[Media, PDF & Self-Hosted WASM Pipeline](docs/architecture/media-wasm-engines.md)** | Double lecteur `BarcodeDetector` natif + `zxing-wasm` auto-hébergé, `pdfjs-dist` + `pdf-lib`/`@cantoo/pdf-lib`, nettoyeur JPEG EXIF sans perte, écrivain STORE ZIP/CRC-32 autonome, avertissement doux à 50 Mo et libération explicite de la RAM. |

---

## Catalogue technique (10 catégories · 147 outils actuellement)

| Catégorie (Bank) | Outils | Moteurs / API web principaux | Spécification (EN) | En ligne |
| :--- | :---: | :--- | :--- | :--- |
| **01 · Image et graphisme** | **17** | Canvas 2D, `createImageBitmap`, parseurs `EXIF` et `STORE ZIP` internes | [01-image.md](docs/tools/01-image.md) | [Ouvrir ↗](https://ahatools.app/fr/image/) |
| **02 · PDF et documents** | **15** | `pdf-lib`, `@cantoo/pdf-lib`, `pdfjs-dist` (WASM/Worker), file bornée | [02-pdf.md](docs/tools/02-pdf.md) | [Ouvrir ↗](https://ahatools.app/fr/pdf/) |
| **03 · Texte et rédaction** | **17** | Moteurs Unicode UTF-8/points de code, IME et romanisation, Web Speech | [03-text.md](docs/tools/03-text.md) | [Ouvrir ↗](https://ahatools.app/fr/text/) |
| **04 · Calcul et finance** | **20** | Arithmétique rationnelle exacte `BigInt`, PGCD d'Euclide, Half-up / bancaire | [04-calc.md](docs/tools/04-calc.md) | [Ouvrir ↗](https://ahatools.app/fr/calc/) |
| **05 · Date et heure** | **11** | Calcul civil/ISO 8601, table lunaire KASI (`1900–2050`), `.ics` | [05-datetime.md](docs/tools/05-datetime.md) | [Ouvrir ↗](https://ahatools.app/fr/datetime/) |
| **06 · Convertisseurs d'unités** | **11** | Fractions exactes `BigInt` et pouces fractionnaires (SI, IEC, tailles) | [06-unit.md](docs/tools/06-unit.md) | [Ouvrir ↗](https://ahatools.app/fr/unit/) |
| **07 · Concentration et bien-être** | **10** | Minuteurs synchronisés à l'horloge cible, Web Audio, Wake Lock | [07-focus.md](docs/tools/07-focus.md) | [Ouvrir ↗](https://ahatools.app/fr/focus/) |
| **08 · Diagnostics matériel** | **13** | Web Audio (`<= 0.8`), `MediaRecorder`, accordeur YIN, CPS `pointerdown` | [08-diagnostics.md](docs/tools/08-diagnostics.md) | [Ouvrir ↗](https://ahatools.app/fr/diagnostics/) |
| **09 · Couleur, CSS et art** | **9** | sRGB entier, contraste WCAG 2.1, K-means à graine, grille mm | [09-color.md](docs/tools/09-color.md) | [Ouvrir ↗](https://ahatools.app/fr/color/) |
| **10 · QR, sécurité et dev** | **24** | `BarcodeDetector` + `zxing-wasm`, Web Crypto, parseurs RFC/Cron | [10-dev.md](docs/tools/10-dev.md) | [Ouvrir ↗](https://ahatools.app/fr/dev/) |

---

## Langues disponibles (10 langues en ligne)

AhaTools ([https://ahatools.app](https://ahatools.app)) est en ligne en **English (`/en/`)**, **한국어 (`/ko/`)**, **日本語 (`/ja/`)**, **简体中文 (`/zh/`)**, **繁體中文 (`/zh-hant/`)**, **Deutsch (`/de/`)**, **Español (`/es/`)**, **Français (`/fr/`)**, **Português (`/pt/`)** et **Italiano (`/it/`)**.

---

## Ressources de marque

Les icônes vectorielles et bannières sont fournies dans [`assets/`](assets/logo.svg) :
- Logo / icône d'application : [`assets/logo.svg`](assets/logo.svg) · [`assets/logo.png`](assets/logo.png) (`512x512` RGBA)
- Bannière française : [`assets/og-fr.png`](assets/og-fr.png) (`1280x640`)
