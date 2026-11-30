## .NET Software Developer, TechLead at Deeplay.io.

### What a time to be alive!

#### [@jamminroot (telegram)](https://t.me/jamminroot), [Dmitrii Chichuk (LinkedIn)](https://linkedin.com/in/dchichuk)

Feel free to reach out!

<!-- ACTIVITY-SUMMARY-START -->
## Recent activity (last 12 months)

*Auto-generated weekly from commit history · updated 2026-11-30*

Over the past year I've been deeply focused on two major projects: Summit, a SaaS crypto algo trading platform with AI/neural network components, and j-uni-hid, a feature-rich mouse and keyboard emulation firmware for ESP32-S3. On Summit, I built out wallet-group proposal execution, an LLM-based judge system (System One / Jev) for quorum and sentiment analysis, calm-liquidity rebalancing signals, and a copy-trading follow system with trailing stops and honest cost accounting. I also reworked the scanner performance, fixed auth session persistence, and added admin backtesting configurator features. For j-uni-hid, I iterated through firmware versions v10 through v13, adding dual-core support, USB HID digitizer touch, BLE touch+mouse, self-reporting, safe serial print, throttled performance modes, and an 8x8 matrix variant.

Alongside these, I maintained several secondary projects. On agent-harness (Rust), I built a peer-to-peer agentic worker with chat windows, speech cascades, node admission via journal, and Android VPN binding. The crypto-model-research project involved a systematic audit and refit of 11 distinct price prediction models, unifying the evaluation protocol, discarding underperforming features, and building drift monitoring and reconciliation tooling. I also worked on sunflower (Go), a browser-in-a-browser system, adding font packs, human-like input simulation, tenant fencing, and deployment infrastructure.

Other notable work includes j-tts-android, where I integrated multiple TTS engines (Piper, VITS, F5-TTS, GPT-SoVITS) with pitch control, accent dictionaries, and background processing; ozwil-android, an on-device LLM with phone-use capabilities featuring sub-agent delegation, tool routing strategies, and model keep-alive; and intag2, a Windows Explorer file-tagging utility where I added Matroska/WebM tag writing, DPI-aware UI scaling, and MS Store publishing pipeline fixes.
<!-- ACTIVITY-SUMMARY-END -->

<img src="https://raw.githubusercontent.com/Jamminroot/Jamminroot/master/cards/charts.svg" alt="Activity charts">

<img src="https://raw.githubusercontent.com/Jamminroot/Jamminroot/master/cards/projects.svg" alt="Project cards">

<!-- ACTIVITY-TIMELINE-START -->
> **2026 Nov**
>
> - **Agentic worker chat and networking** *(agent-harness)* — Built a chat window with model picker, thread management, and terminal; added node admission via journal, peer-to-peer networking, speech cascades, and Android VPN binding.
> - **Summit documentation updates** *(summit)* — Updated product documentation including Business.md, CLAUDE.md, and release token roles.

> **2026 Oct**
>
> - **Wallet-group proposals and auth fixes** *(summit)* — Implemented scheduled wallet-group resize proposals with Jev settlement, fixed auth session persistence, and optimized scanner lane evaluation.
> - **YOLO labeler updates** *(yolo-labeler)* — Added validator, constraint highlighting, and label transparency features to the on-host YOLO labeler.

> **2026 Sep**
>
> - **LLM judge system and copy trading fixes** *(summit)* — Built the System One / Jev LLM judge seat for quorum, sentiment, and wallet-group decisions; fixed copy-trading floor/cap logic, prediction model window slack, and follow kill-switch.
> - **Sunflower browser-in-browser features** *(sunflower)* — Added font pack mounting, human-like input simulation, tenant fencing, permission prompt handling, and deployment infrastructure for the remote browser system.
> - **Intag2 tag writing and UI scaling** *(intag2)* — Added Matroska/WebM tag writing, DPI-aware UI scaling, and user zoom level for the Windows Explorer file-tagging utility.
> - **Crypto model research audit** *(crypto-model-research)* — Conducted a systematic audit of 11 price prediction models, unified evaluation protocol, discarded underperforming features, and built drift monitoring and reconciliation tooling.

> **2026 Aug**
>
> - **Rebalancing and follow system enhancements** *(summit)* — Implemented calm-liquidity basket signals, backtest replay, account share management, and continuous trailing slider for copy trading.
> - **Crypto model catalog and validation** *(crypto-model-research)* — Rebuilt model catalog with 5 distinct models, added bull holdout column, refuted vol-noise hypothesis, and prepared live-batch deployment gates.
> - **Sunflower deployment and identity masking** *(sunflower)* — Added browser identity masking, WebGL probe fixes, AppArmor profile support, and operator panel deployment.
> - **Intag2 settings and Explorer refresh fixes** *(intag2)* — Fixed settings persistence, Explorer refresh, and backdrop fallback for the file-tagging utility.

> **2026 Jul**
>
> - **Intag2 Vorbis comments and uninstall fixes** *(intag2)* — Added Vorbis comment writing for Ogg/Opus files, fixed silent metadata write failures, and removed shell extension from uninstall path.

> **2026 Jun**
>
> - **CV automation and Jolt scenario engine** *(jamminroot)* — Enhanced CV generation with skills section, role metrics, and importance tagging; added LLM model override and voice enforcement.
> - **Jolt input automation engine** *(jolt)* — Built a minimal AutoHotKey alternative with interception support, scenario engine, conditions, rules, and sound actions.

> **2026 May**
>
> - **USB HID firmware v13 release** *(j-uni-hid)* — Released firmware v13 with fire-and-forget USB HID events and 8x8 matrix variant support.
> - **Input driver library and integration tests** *(input-driver)* — Added push-style event delivery API and comprehensive integration test runner for the Windows input filter driver.
> - **Android TTS engine integration** *(j-tts-android)* — Integrated multiple TTS engines (Piper, VITS, F5-TTS, GPT-SoVITS) with pitch control, accent dictionaries, and background processing.
> - **MEMU3 YOLO and aim assist updates** *(MEMU3)* — Switched YOLO inference to DirectML, added bow/flick tracking with user-input compensation, and improved debug overlay.

> **2026 Apr**
>
> - **Firmware v13S8x8 and USB fixes** *(j-uni-hid)* — Drafted new firmware variant v13s8x8 and fixed USB disconnect issues.
> - **Papyrix map and knowledge base apps** *(papyrix)* — Added Map app with tile viewer and Knowledge Base app with taxonomy browser to the e-ink reader firmware.
> - **Intag2 desktop.ini and CI fixes** *(intag2)* — Fixed desktop.ini UTF-16 encoding for non-ASCII rendering and corrected changelog generation in release workflow.

> **2026 Mar**
>
> - **Ozwil Android sub-agent architecture** *(ozwil-android)* — Rewrote sub-agent delegation with session-based architecture, tool routing strategies, and model keep-alive for the on-device LLM.
> - **MEMU3 overlay and mode persistence** *(MEMU3)* — Rewrote overlay to D3D11+D2D+DComp, added status window, linger mode, autofire, and HID click emulation.
> - **Blackboard launcher for E-ink** *(blackboard-launcher)* — Built an Android launcher for E-ink readers with note-taking focus, backdrop overhaul, and swipe page navigation.

> **2026 Feb**
>
> - **Intag2 MS Store publishing pipeline** *(intag2)* — Restructured CI pipelines for manual triggering, fixed MS Store publish workflow with PowerShell REST API, and added PDF support.
> - **Jaxon code intelligence engine** *(jaxon)* — Added LSP integration, index freshness detection, and expanded language support (C++, Go, Rust, Svelte) for the graph-powered code analysis tool.
> - **Neovim dotfiles and n8n node fixes** *(.dotfiles)* — Set up Neovim IDE config with LSP, treesitter, and secret detection pre-commit hook.
> - **Telepilot n8n node auth fixes** *(n8n-nodes-telepilot-2)* — Fixed auth race condition, upgraded CI test version, and added album trigger to the Telegram n8n node.

> **2026 Jan**
>
> - **Poker CV pipeline refactoring** *(poker-cv)* — Refactored the poker computer vision pipeline with generator-based recovery, interpreter integration, and improved hand/board card detection accuracy.
> - **Firmware v11 and v10 releases** *(j-uni-hid)* — Released firmware v11 with self-reporting, throttled performance modes, and BLE touch+mouse; v10 with USB touch via mouse fallback.
> - **Tasker touch visualization** *(tasker)* — Improved UX with direct launch, completed status, and touch event visualization on sensor charts.

> **2025**
>
> - **Summit foundation and copy trading** *(summit)* — Continued building the Summit trading platform with copy trading follows, wallet-group proposals, and LLM judge system development.
> - **Firmware development and input driver** *(j-uni-hid)* — Developed firmware versions v9 through v11 with BLE, USB HID, touch, and mouse emulation; built the Windows input filter driver.
> - **Auto-claude and crypto strategies** *(auto-claude)* — Built autonomous multi-session AI coding tool with squash merging and git rules system; developed multiple crypto trading strategies with backtesting.
> - **Telegram bots and monitoring apps** *(freqtrade-tg-multibot)* — Maintained Telegram multi-bot monitoring and freqtrade monitor Flutter app with profit tracking and UI improvements.

> **2024**
>
> - **Early Summit and firmware work** *(summit)* — Began work on the Summit trading platform and early firmware versions for USB HID emulation.
> - **Telegram bot and assistant projects** *(pAssistant)* — Developed Telegram automation tools including content collection, summarization, and image deduplication.
<!-- ACTIVITY-TIMELINE-END -->

[**Download CV (PDF)**](https://raw.githubusercontent.com/Jamminroot/Jamminroot/master/cards/cv.pdf)
