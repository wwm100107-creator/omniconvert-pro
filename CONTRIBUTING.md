# Contributing to UyConvert Pro (`omniconvert-pro`)

Thank you for your interest in contributing to **UyConvert Pro**! Contributions that add new binary-safe encoders/decoders, expand format coverage, improve UI accessibility, or tighten TypeScript safety are always appreciated.

## Project Stack & Architecture

- **Frontend & Tooling:** TypeScript, React 19, Vite 8, Tailwind CSS v4, `oxlint`.
- **Client-Side Transcoding Libraries:** Web Audio API + `lamejs` (audio), Canvas 2D + `jspdf` (images/PDF), `xlsx` / SheetJS (spreadsheets & tabular data), `mammoth` (Word `.docx`), `jszip` + `file-saver` (batch `.ZIP` exports), plus custom XML `mxCell` parsing for `.drawio`/`.io` diagrams.
- **Safety Layer:** Dynamic format compatibility rules (`conversion-matrix.ts` under `src/`) that expose only verified encoder-backed target formats.

## Getting Started

1. **Fork** the repository and clone your fork:
   ```bash
   git clone https://github.com/<your-username>/omniconvert-pro.git
   cd omniconvert-pro
   ```
2. **Create a branch:**
   ```bash
   git checkout -b feat/your-change
   ```
3. **Install dependencies & start the dev server (Node.js 20+ recommended):**
   ```bash
   npm install
   npm run dev
   ```

## Local Verification

Run linting and full TypeScript + Vite production builds before opening a PR:

```bash
npm run lint
npm run build
npm run preview
```

### Core Engineering Principles

- **True Binary Transcoding Only:** Never fake conversions by renaming file extensions. Every target format in the conversion matrix must produce valid, spec-compliant binary/text output verified in real target software.
- **100% Client-Side & Offline-Capable:** Keep all file decoding and encoding in the browser with zero server uploads.
- **Clean Vector UI:** Follow the minimalist vector SVG aesthetic established across `src/components/`.

## Reporting Bugs & Requesting Features

- Use the **Bug Report** template specifying source format, target format, approximate file size, browser/OS, and any error shown when opening the converted file.
- Use the **Feature Request** template to propose new source/target format pairs or batch workflow enhancements.

## Submitting a Pull Request

1. Keep PRs focused on one format family, bug fix, or UI improvement.
2. Confirm both `npm run lint` and `npm run build` succeed without errors.
3. Describe the exact source → target conversions you tested locally in the PR description.
