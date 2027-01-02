# semi sight intelligence: development record

[繁體中文簡介](#繁體中文簡介) · [Blog (Traditional Chinese)](https://passintotheiris.blogspot.com/)

This is a development record. It claims no gate, Freeze, Acceptance or Production readiness.

*semi sight intelligence* is a personal project that I am building: a platform for **semiconductor anomaly inference and diagnosis
on constrained hardware**. The source code and the detailed design are private. This repository records what the project aims to be,
what is planned, what work has been carried out and how the work is governed.

## What the project aims to be

A system that runs a verified model on a CPU, explains its output with a deterministic agent, records the evidence behind each
conclusion, and can be deployed, checked and torn down by one tool. These are goals. A first version of some runtime parts has been written; it is
**unfinished**, and the other parts are not built.

## Where the work is

Work has been carried out on the design, the interface contracts, a series of verification probes and two implementation
milestones. The first built a thin end-to-end path: data, a small model, inference, a diagnostic report, its evidence files and one
command to deploy, verify and tear down. The second added measured quantities of the wafer map and some defect names to the report,
more checks on recorded runs and handling of failed and interrupted runs. Some of this work still has open items. The third
milestone in the plan has not started.

## What is here

| file | what it holds |
|---|---|
| [docs/overview.md](docs/overview.md) | purpose and architecture, as goals |
| [docs/progress.md](docs/progress.md) | work carried out, and what is not built or not finished |
| [docs/governance.md](docs/governance.md) | the rules the AI agent works under |
| [docs/domain-references.md](docs/domain-references.md) | domain sources, as links |
| [extracts/execution-plan.md](extracts/execution-plan.md) | the plan ahead, dates stated as targets |
| [extracts/goals-positioning.md](extracts/goals-positioning.md) | the project's mission and positioning |
| [extracts/goals-decision-tests.md](extracts/goals-decision-tests.md) | the tests every design decision is put to |
| [MANIFEST.md](MANIFEST.md) | the private source commit and a digest of every other file |

Not published: source code, schemas, tools, run records, design decision records and the other internal documents.

## How this was built

I develop the project with an AI coding agent (Claude Code), and I say so plainly. I decide the rules the agent works
under, decide the design trade-offs and accept or reject each result. The agent reads, measures, proposes and implements inside
those rules. See [docs/governance.md](docs/governance.md).

## Walk-through

During an interview process I can give a live walk-through of the private repository. Please ask through
[my blog](https://passintotheiris.blogspot.com/).

## License

Read-only portfolio: no commercial use, and no use, copying or redistribution without permission. See [LICENSE](LICENSE).

---

## 繁體中文簡介

本紀錄是一份開發紀錄，不宣稱任何關卡、Freeze、Acceptance 或 Production 就緒。

*semi sight intelligence* 是我正在開發的個人專案，目標是**在受限硬體上進行半導體異常推論與診斷**的平台。原始碼與詳細設計
不公開；這裡記錄專案的目標、後續計畫、已經做過的工作，以及治理方式。

**目標：**在 CPU 上執行經過驗證的模型，由確定性的代理解釋輸出，保存每個結論背後的證據，並能以單一工具部署、檢查與拆除。
以上是目標。部分執行元件已寫出第一版的最小流程，**尚未完成**，其餘尚未建置。

**目前進度：**已進行設計、介面契約、一系列驗證探針，以及兩個實作里程碑的工作。第一個里程碑是最小的端到端流程
（資料、小型模型、推論、診斷報告、證據檔，以及部署、檢查與拆除的單一指令）。第二個里程碑在報告中加入晶圓圖的量測數字
與部分缺陷名稱、對執行紀錄增加更多檢查，並處理失敗與中斷的執行。其中部分仍有未結事項。
計畫中的第三個里程碑尚未開始。

**開發方式：**本專案與 AI 程式代理（Claude Code）協作開發。我負責代理所遵循的規則、裁決設計取捨並驗收成果；代理負責閱讀、
量測、提案與實作。

**現場說明：**面試流程中，我可以現場展示並說明私有 repository，請透過[部落格](https://passintotheiris.blogspot.com/)聯絡。

**授權：**本專案是求職作品集，僅供閱讀與連結；不得商用，未經書面同意不得使用、重製、複製或轉載。第三方內容依其原授權。詳見 [`LICENSE`](LICENSE)。
