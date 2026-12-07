## .NET Software Developer, TechLead at Deeplay.io.

### What a time to be alive!

#### [@jamminroot (telegram)](https://t.me/jamminroot), [Dmitrii Chichuk (LinkedIn)](https://linkedin.com/in/dchichuk)

Feel free to reach out!

<!-- ACTIVITY-SUMMARY-START -->
## Recent activity (last 12 months)

*Auto-generated weekly from commit history · updated 2026-12-07*

Over the past year, I've been deeply engaged in building and refining a SaaS crypto algo trading platform called Summit, which incorporates AI and neural network components. The work spanned the full stack: developing wallet-group management, copy trading mechanics, LLM-based judge systems for quorum and sentiment analysis, and a backtesting configurator. I also invested heavily in the firmware for a custom HID device (j-uni-hid), porting it to new microcontrollers (nRF52840) and adding features like a high-frequency ABCurves renderer and USB/BLE HID support.

Alongside the primary projects, I made significant progress on a Windows kernel-mode input driver (input-driver), adding event-driven listener APIs, integration tests, and per-event blocking capabilities. I also worked on an agentic worker framework (agent-harness) in Rust, implementing peer-to-peer node discovery, speech cascades, and a chat UI with model routing. In the research domain, I conducted an extensive audit and refactoring of a crypto price prediction model (crypto-model-research), unifying evaluation protocols, discarding dead-end approaches, and establishing a frozen benchmark for reproducible comparisons.

On the mobile side, I developed an Android TTS engine (j-tts-android) with multiple model backends, pitch control, and Russian language support, and an on-device LLM assistant (ozwil-android) with sub-agent delegation, tool routing strategies, and persistent model keep-alive. I also maintained a Windows file-tagging utility (intag2), adding WebP/Matroska metadata writing, DPI-aware UI scaling, and CI pipeline improvements. Other efforts included a browser-in-browser project (sunflower) with container orchestration and anti-fingerprinting measures, a poker CV research project (poker-cv) for hand detection from video, and various smaller tools and configurations.
<!-- ACTIVITY-SUMMARY-END -->

<img src="https://raw.githubusercontent.com/Jamminroot/Jamminroot/master/cards/charts.svg" alt="Activity charts">

<img src="https://raw.githubusercontent.com/Jamminroot/Jamminroot/master/cards/projects.svg" alt="Project cards">

<!-- ACTIVITY-TIMELINE-START -->
> **2026 Dec**
>
> - **nRF52840 port and high-frequency renderer** *(j-uni-hid)* — Ported the HID firmware to nRF52840 (nice!nano) with USB/BLE support, and added a 200 Hz ABCurves Global Renderer for the v14 variant.
> - **USB HID streamer and mouse input** *(MEMU3)* — Added a 1 kHz ABCurves Renderer streamer and Raw Input mouse support to the USB-HID subsystem.

> **2026 Nov**
>
> - **Summit documentation and CI alignment** *(summit)* — Wrote Business.md describing the product, audience, and revenue model, and aligned CLAUDE.md with the current CI, ADR, and token layout.
> - **Agent chat UI and peer networking** *(agent-harness)* — Built a chat window with model picker, threads, and terminal; implemented signed node admission, peer discovery, and speech cascades for the agentic worker framework.

> **2026 Oct**
>
> - **Wallet groups and auth session fixes** *(summit)* — Fixed scheduled wallet-group proposal execution and admin wallet notifications, extended auth session lifetime to 7 days, and optimized scanner lane evaluation.
> - **YOLO labeler updates** *(yolo-labeler)* — Added validator, constraint highlighting, and label transparency features to the on-host YOLO labeling tool.

> **2026 Sep**
>
> - **LLM judge system and copy trading fixes** *(summit)* — Implemented System One judge seats for quorum, sentiment, and wallet-group decisions; added TypeSafe provider type; fixed copy trading floor/cap logic and prediction model window slack.
> - **Intag2 metadata writing and UI scaling** *(intag2)* — Added Matroska tag writing for .webm/.mkv, XMP tags for .webp, DPI-aware UI scaling, and user zoom level.
> - **Sunflower browser orchestration** *(sunflower)* — Built font pack mounting, tenant exit probing, anti-fingerprinting measures, and human-input gesture planning for the browser-in-browser project.

> **2026 Aug**
>
> - **Rebalance signals and calm-liquidity baskets** *(summit)* — Added calm-liquidity basket as a paper-only signal with hourly backtest replay, fixed rebalance floor silencing, and improved wallet-group veto scaling.
> - **Crypto model research audit and benchmark freeze** *(crypto-model-research)* — Conducted a full audit fixing six same-class defects, unified evaluation protocol across 11 models, froze benchmark v1, and discarded dead-end approaches like HMM features and conformal gates.
> - **Intag2 settings persistence and CI fixes** *(intag2)* — Fixed settings persistence, Explorer refresh, and backdrop fallback; collapsed release workflow into a single stage.

> **2026 Jul**
>
> - **Intag2 Vorbis comments and uninstall fixes** *(intag2)* — Added Vorbis comment writing for Ogg/Opus files, fixed silent metadata write failures, and removed shell extension from GUI uninstall path.
> - **Trading strategy development** *(freqtrade_startegies)* — Developed multiple pack-relative and BTC-relative reversion strategies with forward-test documentation and optimized parameters.

> **2026 Jun**
>
> - **CV pipeline and profile automation** *(jamminroot)* — Overhauled the CV generation pipeline: added importance tags, split Deeplay into multiple roles, and created project cards with pulse line charts.
> - **Jolt scenario engine** *(jolt)* — Built a minimal AutoHotKey alternative with interception support, typed actions, conditions, and stateless themes.

> **2026 May**
>
> - **Input driver event delivery and integration tests** *(input-driver)* — Added JidStartListener/JidStopListener push-style event delivery, integration-test runner covering all documented capabilities, and per-event blocking support.
> - **Android TTS engine expansion** *(j-tts-android)* — Integrated multiple TTS model backends (F5-TTS, GPT-SoVITS, Fish-Speech), added pitch control, RuNorm text normalization, and Piper engine via Kotlin G2P.
> - **MEMU3 YOLO inference and bow/flick features** *(MEMU3)* — Switched GPU inference from CUDA to DirectML, added closed-loop tracking flick, user-input compensation, and debug overlay window.

> **2026 Apr**
>
> - **Summit wallet-group proposals and auth fixes** *(summit)* — Implemented scheduled wallet-group resize proposals, admin wallet notifications, and fixed auth session persistence across server restarts.
> - **j-uni-hid v13 firmware variant** *(j-uni-hid)* — Drafted new v13 firmware variant with 8x8 matrix support and PlatformIO build system.
> - **Papyrix map and knowledge base apps** *(papyrix)* — Added Map app with region selection and tile viewer, Knowledge Base app with taxonomy browser, and FB2 encoding fixes.
> - **FlClash XHTTP transport support** *(FlClash)* — Added XHTTP transport support via rebased mihomo and bumped Clash.Meta to re-expose proxy APIs.

> **2026 Mar**
>
> - **Summit LLM judge and provider capabilities** *(summit)* — Added System One judge seat for quorum and wallet-group decisions, provider capability-based seat placement, and TypeSafe provider type.
> - **OzWil Android sub-agent architecture** *(ozwil-android)* — Rewrote sub-agent delegation with session-based tool execution, added model routing strategies, and implemented persistent model keep-alive.
> - **MEMU3 overlay rewrite and status window** *(MEMU3)* — Rewrote overlay using D3D11+D2D+DComp, added status window with COM disconnect indicator, and fixed autofire pause behavior.
> - **Blackboard launcher for Eink readers** *(blackboard-launcher)* — Built a note-centric Android launcher with swipe page navigation, status bar control, and Onyx SDK drawing integration.

> **2026 Feb**
>
> - **Intag2 CI and MS Store publishing** *(intag2)* — Restructured CI pipelines for manual triggering, fixed Partner Center API issues with exponential backoff, and added .pdf extension support.
> - **Jaxon code intelligence engine** *(jaxon)* — Added LSP integration, incremental index sync, and expanded framework coverage for DI registration and dead code detection.
> - **Neovim dotfiles setup** *(.dotfiles)* — Set up full Neovim IDE configuration with LSP, treesitter, telescope, and pre-commit hooks for secret detection.

> **2026 Jan**
>
> - **Poker CV hand detection pipeline** *(poker-cv)* — Implemented generator-based recovery, interpreter timeline visualization, and achieved 99% hand detection accuracy with board card and blinds detection.
> - **n8n TelePilot2 session storage fix** *(n8n-nodes-telepilot-2)* — Moved TDLib session storage to a stable path outside node_modules and bumped version to 0.7.7.
> - **Tasker touch event visualization** *(tasker)* — Improved UX with direct launch, completed status, and touch event visualization on sensor charts.

> **2025**
>
> - **Summit core development** *(summit)* — Built the foundation of the SaaS crypto algo trading platform, including wallet-group management, copy trading, LLM judge systems, and backtesting infrastructure.
> - **j-uni-hid firmware evolution** *(j-uni-hid)* — Developed multiple firmware versions (v9-v13) for ESP32-S3 HID devices, adding BLE/USB support, touch input, and performance profiles.
> - **Agent-harness peer-to-peer networking** *(agent-harness)* — Built the agentic worker framework with node discovery, speech cascades, and chat UI; implemented signed node admission and VPN-aware networking.
> - **Crypto model research and strategy development** *(crypto-model-research)* — Conducted extensive research on crypto price prediction models, unified evaluation protocols, and developed multiple trading strategies for freqtrade.
> - **Telegram bot and monitoring tools** *(freqtrade-tg-multibot)* — Built Telegram-based multi-bot monitoring with daily profit calculations, authentication, and Docker deployment.
> - **Auto-claude autonomous coding tool** *(auto-claude)* — Developed an autonomous multi-session AI coding tool with squash merging, git rules system, and task management UI.

> **2024**
>
> - **Early Summit and tooling work** *(summit)* — Initial development of the crypto trading platform, including core trading engine and wallet management.
> - **Telegram bot and assistant projects** *(pAssistant)* — Worked on Telegram automation tools including content summarization, image deduplication, and multi-target message sending.
> - **ChatGPT Telegram bot** *(chatgpt_telegram_net)* — Maintained a .NET-based ChatGPT Telegram bot integration.
<!-- ACTIVITY-TIMELINE-END -->

[**Download CV (PDF)**](https://raw.githubusercontent.com/Jamminroot/Jamminroot/master/cards/cv.pdf)
