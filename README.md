# VAN｜Visual Agent Network

### AI 時代一人公司、一支手機的可視覺化 Agent 公司治理網路架構

**VAE 工程架構系列｜原創公司治理架構**

由益力康生技永續智能研究院提出，以企業實際經營痛點為起點，整合獨立雲端 Agent、星狀雙向通訊、部門工作日誌、資料治理及行動決策，建立一套持續運作的數位員工公司治理方法。

**可視覺化**：把部門工作日誌與交辦進度轉成儀表板或互動式內容，經營者在手機上可瀏覽、可操作。

**原創提出者：AI Coach 益力康陳董（陳俊宏）**

[結構式研究摘要](docs/abstract.md) · [治理架構與案例](docs/governance.md) · [首創性研究](docs/VAN-research.md) · [版本紀錄](CHANGELOG.md)

## 經營者離開辦公室，如何知道昨天交辦的事有沒有下文？

經營者在手機打開 Muse 專案空間，按日期查看部門彙報，針對需要決定的事項直接回覆。幕僚長透過 Muse Network 逐一交辦，追蹤部門回覆，直到經營者確認結果。

| 管理問題 | VAN 的做法 |
|---|---|
| 哪些工作需要獨立 Agent？ | 按職責、資料權限與工作需求配置。數位員工的適配比數量更重要。 |
| 每個部門如何回報？ | 部門先用 AI 去識別化，再交給部門 Agent 整理，用各自信箱寄到決策者信箱。 |
| 如何找回某一天的日誌？ | 幕僚長在自己的雲端電腦硬碟按日存放原件與彙整。Google Drive 僅備份彙整資料。 |
| 決策如何持續跟進？ | 每個部門與幕僚長各有一條雙向連線。跨日以同一任務編號查回決策、回執與進度。 |

## 五張圖卡看懂 VAN

圖中選取四個部門說明八部門情境。手機畫面為治理概念示意，點選可查看原圖。

<p align="center"><a href="assets/cards/VAN-01.png"><img src="assets/cards/VAN-01.png" width="500" alt="01 一人公司，一支手機"></a></p>

<table><tr><td width="25%"><a href="assets/cards/VAN-02.png"><img src="assets/cards/VAN-02.png" width="100%" alt="02 Agent 越多越好嗎"></a></td><td width="25%"><a href="assets/cards/VAN-03.png"><img src="assets/cards/VAN-03.png" width="100%" alt="03 一對一網路架構"></a></td><td width="25%"><a href="assets/cards/VAN-04.png"><img src="assets/cards/VAN-04.png" width="100%" alt="04 工作日誌如何安全彙整"></a></td><td width="25%"><a href="assets/cards/VAN-05.png"><img src="assets/cards/VAN-05.png" width="100%" alt="05 回覆決策、持續跟進"></a></td></tr></table>

## VAE 系列專案

| Repository | 核心定位 | 解決問題 |
|---|---|---|
| [ai-to-agent-vae](https://github.com/draiagent/ai-to-agent-vae) | VAE 核心方法論 | 如何設計 Agent 工程？ |
| [ai-to-agent-vae-framework](https://github.com/draiagent/ai-to-agent-vae-framework) | VAE 通用工程框架 | 如何建立完整工程架構？ |
| [ai-to-agent-vae-hybrid](https://github.com/draiagent/ai-to-agent-vae-hybrid) | VAE 混合式協作工程 | 如何實現雲地互補與資源配置？ |
| [ai-to-agent-osd](https://github.com/draiagent/ai-to-agent-osd) | 多 Agent 協作決策模型 | 如何選擇協作模式？ |
| [ai-to-agent-re-agent](https://github.com/draiagent/ai-to-agent-re-agent) | 工作流程拆解與重組 | 如何優化現有工作流程？ |
| [ai-to-agent-output-review](https://github.com/draiagent/ai-to-agent-output-review) | 獨立驗收與品質管理 | 如何確保交付成果符合需求？ |
| [ai-to-agent-vae-playbook](https://github.com/draiagent/ai-to-agent-vae-playbook) | VAE 專案啟動手冊 | 如何啟動專案，並把經驗留給下次？ |
| [ai-to-agent-van](https://github.com/draiagent/ai-to-agent-van) | Agent 公司治理網路 | 一人公司如何用一支手機交辦、追蹤並驗收各部門的工作？ |

## 研究定位

**VAE 讓企業具備設計 Agent 的能力，VAN 讓經營者具備管理數位員工的能力。**

研究發表稿（繁中、英文、日文 PDF 與封面）見 [Visual-Agent-Network](https://github.com/draiagent/Visual-Agent-Network)。

v0.4.1 · 2026-12-31 · 治理方法研究版。首創性仍待查證。本版提供架構與案例，無須安裝程式。後續將累積可公開的日期紀錄、架構演進與去識別化企業案例。

[授權範圍](LICENSE) · [研究補充方式](CONTRIBUTING.md) · [版本說明](docs/release.md)

AI Coach 益力康陳董 × CGM Coach 血糖教練｜2026 AI to Agent｜2027 AI to AGI Agent
