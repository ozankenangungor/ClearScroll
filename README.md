<p align="center"><img src="assets/icons/icon.svg" width="64" height="64" alt="ClearScroll icon"></p>
<h1 align="center">ClearScroll</h1>
<p align="center"><strong>Choose what you see.</strong><br>On-device semantic text filtering for Chrome.</p>

<p align="center">
  <a href="https://chromewebstore.google.com/detail/clearscroll/imngnmadkcegefgdncacgogpipgbadaj"><img alt="Install from Chrome Web Store" src="https://img.shields.io/badge/Chrome_Web_Store-Install-4285F4?logo=googlechrome&amp;logoColor=white"></a>
  <a href="https://github.com/ozankenangungor/ClearScroll/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/ozankenangungor/ClearScroll/actions/workflows/ci.yml/badge.svg?branch=main"></a>
  <a href="LICENSE"><img alt="ISC license" src="https://img.shields.io/badge/License-ISC-blue"></a>
</p>

<p align="center"><a href="https://chromewebstore.google.com/detail/clearscroll/imngnmadkcegefgdncacgogpipgbadaj"><strong>Install ClearScroll</strong></a> · <a href="https://clearscroll-docs.pages.dev/">Website</a> · <a href="https://clearscroll-docs.pages.dev/privacy">Privacy</a> · <a href="https://clearscroll-docs.pages.dev/support">Support</a></p>

ClearScroll helps you see less of topics you choose while browsing. A compact sentence encoder runs locally in the browser, matching eligible webpage text by meaning rather than exact keywords alone. Matching text and content cards are blurred, not removed; you stay in control.

The **published 0.4.0 release** is text-focused. No account or external AI inference service is required. Experimental image classification in this development repository is not included in the distributed package.

## Getting started

1. [Install from the Chrome Web Store](https://chromewebstore.google.com/detail/clearscroll/imngnmadkcegefgdncacgogpipgbadaj).
2. Open Settings, add a topic in English (for example, `cryptocurrency`), and choose a filtering mode.
3. Save changes and browse. Click a blurred item, or focus it and press Enter or Space, to reveal it.

Use the toolbar popup to pause filtering or exclude the current site. Nothing is filtered until a topic is configured.

## Features

- Custom topics with Precise, Balanced and Thorough filtering modes.
- Local semantic matching and topic-specific literal exceptions.
- Reversible text/card blurring, mouse and keyboard reveal.
- Global pause/resume and website exclusions.
- Local preferences and optional feedback export/deletion.
- WebGPU acceleration on compatible devices, with CPU fallback.

## Architecture

ClearScroll uses TypeScript for the extension and Rust/Burn compiled to WebAssembly for inference. Its [all-MiniLM-L6-v2](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2) model is a transformer sentence encoder, not a generative language model.

```mermaid
flowchart TD
    A["Page DOM"] --> B["Content script: extract and batch text"]
    B --> C["MV3 background service worker"]
    C --> D["Shared offscreen document / EngineHost"]
    D --> E["Dedicated inference worker"]
    E --> F["Rust / WASM MiniLM encoder"]
    F --> G["WebGPU or CPU backend"]
    G -->|"Embeddings"| D
    D -->|"Relevance decisions"| C
    C -->|"Classification reply"| B
    B --> H["Reversible DOM / CSS blur"]
    I["Settings and exclusions"] --> C
    J["Local extension storage"] <--> C
```

The offscreen document shares a loaded model across tabs and isolates inference from webpage CSPs. The host uses embeddings, background-topic margins and sibling veto logic to make relevance decisions. The controller tracks content ownership and handles DOM mutations so stale decisions can be released when text is removed or moved.

| Layer | Technology |
| --- | --- |
| Extension | TypeScript, Manifest V3, Chrome APIs |
| Inference | Rust, Burn, WebAssembly, MiniLM |
| Execution | Web Workers, WebGPU, CPU fallback |
| Quality assurance | Node.js, Cargo, Playwright, GitHub Actions |
| Documentation | Cloudflare Pages |

## Release engineering

The 0.4.0 release verification recorded:

- **44.1 MB** release ZIP, down from 213.1 MB for private alpha 0.3.5 (79.3% smaller, primarily by removing experimental image assets).
- **35/35** applicable text-focused end-to-end tests passed.
- Two independent clean assemblies produced byte-identical ZIPs.
- CPU fallback and actual NVIDIA WebGPU verified in Chrome on CachyOS; bounded lifecycle stress and privacy regression checks passed.
- Zero extension-origin requests observed in the final controlled privacy tests.

These are results for the verified release and tested environments, not claims of universal accuracy, performance or security. Windows and macOS were not covered by the original release browser acceptance.

The published release's source-availability materials are provided on the [Source Availability page](https://clearscroll-docs.pages.dev/source). This repository is a development tree; sharing a version number does not establish byte-for-byte equivalence with the Store package.

## Privacy and limitations

Eligible webpage text is processed on-device. Preferences and optional feedback remain in local extension storage and feedback can be exported or deleted. HTTP/HTTPS host access supports automatic filtering across eligible websites; users can exclude sites or pause filtering.

Filtering is best-effort. Relevant text can remain visible, unrelated text can blur, and content may appear before analysis completes. English semantic text filtering is the primary supported use case. Text matches may blur an entire card including its thumbnail, but the published release does not classify image pixels, audio or video. YouTube is excluded by default because hover previews can escape filtering. Browser-internal pages, the Web Store, PDFs and embedded frames are unsupported. ClearScroll is not a guaranteed spoiler blocker or parental-control tool.

[Privacy policy](https://clearscroll-docs.pages.dev/privacy) · [Known limitations](https://clearscroll-docs.pages.dev/limitations)

## Development

Requirements: Chrome 116+, Node.js 22.18+, the Rust toolchain pinned in [rust-toolchain.toml](rust-toolchain.toml), the matching wasm-bindgen CLI from [Cargo.lock](Cargo.lock), and Python 3.13 for model preparation.

```sh
npm ci
npm run setup:model
npm run build
npm run validate
```

Open `chrome://extensions`, enable Developer mode, click **Load unpacked**, and select `dist/`. Use a separate development profile rather than replacing the installed Store version.

The default build is text-focused. Image-related code and the optional `--with-images` build are experimental development paths, not part of the published 0.4.0 product.

## Testing

```sh
npm run check
npm run test:dom
npm run test:e2e:text
npm run verify:privacy
npm run verify:privacy:feedback
```

Build the extension and prepare pinned model assets before browser tests. See [GitHub Actions](https://github.com/ozankenangungor/ClearScroll/actions) for the actual CI results.

## License and support

ClearScroll is licensed under [ISC](LICENSE). Third-party components retain their own licenses; consult the [repository notices](THIRD_PARTY_NOTICES.md) and [published release notices](https://clearscroll-docs.pages.dev/licenses).

[Support](https://clearscroll-docs.pages.dev/support) · [Report an issue](https://github.com/ozankenangungor/ClearScroll/issues)
