---
title: 每日創業情報 — 2026-12-01
date: 2026-12-01
tags: 創業情報, AI 產業, SaaS, 台灣
summary: Day 8 Anthropic ANT 11/30 Mon 收 ~$102.92 大漲 12% 重登 IPO $83 + MSCI Global Standard 指數 11/30 close 生效 12/01 Tue 實質首個 passive flow catalyst 日 + OpenAI Agent Builder EOL T+1 第一個台灣工作日 migration 承接窗口開啟 + Cyber Monday T+1 續約陷阱審查週 + 數發部百億 AI 投資方案截至 8 月底實投 2.55 億 / 10 家。
keywords: Anthropic ANT Monday November 30 2026 close MSCI index inclusion 102 Day 8 rally 12 percent, Anthropic lockup December 15 2026 T-14 Russell 1000 December 14 T-13 Nasdaq 100 December 21 T-20, OpenAI Agent Builder EOL December 1 2026 T+1 ChatKit migration postmortem Taipei timezone, Cyber Monday 2026 T+1 SaaS tool renewal audit indie hacker December 1, 數發部 百億AI投資方案 2026年 8月 10家 2.55億 5.7億民間投資, TSMC China 16nm export license November 19 2026 T+12 continuous enforcement week, 立法院 中小微企業 1000億 轉型條例 連續 14 日無進展 12月1日 Day 14, GitHub Copilot Claude Fable 5.2 Gemini 4 Carbon Pro Pro Plus November 2026, Product Hunt Viktor Code Tollecode buildpipe Graphbit PRFlow November December 2026, Taiwan AI Basic Act December 23 2025 one year anniversary enforcement review
---

# 每日創業情報 — 2026-12-01

## 🎯 今日 TL;DR

- **🆕 Anthropic ANT Day 8（11/30 Mon）收 ~$102.92 +12% 大漲** — 雙假後首個完整工作日以實質反彈收場，重返 $83 IPO 價上方；主要催化為 **MSCI Global Standard Indexes[^msci-gsi] 11/30 close 生效**（12/01 Tue 為指數追蹤 ETF 首個完整交易日 passive flow 進場日）與一封被引述為「bullish letter」的對沖基金信函；Day 5 新低 $73.86 → Day 8 高 $103.75 盤內波動幅度 +40%，首週浮虧從 -34% 收斂至 Day 8 收盤隱含約 -8%。
- **🔄 OpenAI Agent Builder / Evals / reusable prompts EOL T+1**——US 11/30 Mon 下架完成；12/01 Tue Taipei 為**第一個台灣完整工作日**、US 客戶發現 workflow 404 後的 T+1 outsource 緊急承接窗口開啟；ChatKit[^chatkit] frontend 保留但 hosted backend 已消失，社群實測「hosted → self-hosted backend 成本翻倍」的 cost 擔憂首次進入實證期。
- **🔄 Cyber Monday 11/30 T+1 續約陷阱審查週 Day 1**——Cybernews 事前警告「多數 AI 訂閱於 Cyber Monday 後自動續約原價」今日起進入實證；台灣 solo dev 工具堆疊年度 renewal 鎖定後 72 小時為退費 / 降級最後窗口（Beehiiv、Framer、1Password、Linear 等多半 ToS 允許 7 日內退款）。
- **🆕 12/14 Russell 1000[^russell-1000] inclusion T-13、12/15 Lock-up 303M T-14、12/21 Nasdaq 100 T-20 三層同週倒數**——MSCI 11/30 passive flow 已實現後，12/14–12/15「Russell 1000 passive 進 vs 303M insider 出 T+1 對陣」dominant tension thesis 持續，但 Day 8 +12% 收盤重新讓 12/15 T+1 insider 拋壓的心理壓力退回被動 flow 利多端。
- **🆕 數發部百億 AI 投資方案進度公開**——截至 2026/8 月底累計投資 10 家 AI 新創、動用 NT$2.55 億、帶動民間投資約 NT$5.7 億；相較 2 月底「5 家、7,500 萬」半年內進度翻倍但距離百億目標仍 <3%；10 月修訂作業要點允許「主要營運在台的境外公司」納投，Q4 預計加速核定。

## 🔄 昨日追蹤

- 🔄 **ANT Day 7 (~$85.56) → Day 8 (~$102.92) +20%**：11/27 Fri 半日 anchor 隔了週末後，11/30 Mon 開盤即 gap up 並收在近兩週高；驗證 11/30 brief「Day 8 open gap 測試」情境中的 gap up $90+ 反彈劇本，gap down 跌破 $80 情境作廢。
- 🔄 **OpenAI Agent Builder EOL T-0 → T+1**：US 11/30 Mon 下架完成；12/01 Tue Taipei 為第一個台灣完整工作日承接窗口；未見 OpenAI 延後或 rollback 公告，EOL 實質執行。
- 🔄 **MSCI Global Standard 11/30 close 生效**：昨日 brief 中未單列、今日為首個實質 passive 進場交易日；FTSE Russell Fast Entry 12/21 T-20 續行。
- 🔄 **12/15 Lock-up 303M 股解鎖**：T-15 → T-14；Day 8 大漲後短利累積 ~55M 股的 cover 成本上升，空方預期部分被迫調整。
- 🔄 **美新規 11/19 生效 TSMC 暫停對陸 16nm 以下交貨**：第 12 個交易日；供應鏈題材尚未見 TSMC 11 月營收（12/10 公告 T-9）前的指引修正公告。
- 🔄 **立法院中小微企業轉型升級條例**：連續 14 日無媒體進展；2027Q1 作為申請起點情境固化 Day 10；12 月本週仍無排審新聞則年底難通過。
- ✅ **Cyber Monday T-0 → T+1**：11/30 全球 SaaS 促銷窗口已關閉；進入續約陷阱審查週。

## 📰 台灣特定產業動向

| 事件 | 來源 | 對台灣獨立開發者的影響 | 機會/威脅 |
| ---- | ---- | ---------------------- | --------- |
| 數發部[^moda] 百億 AI 投資方案進度：截至 2026/8 月底實投 10 家 / NT$2.55 億 / 帶動民間 NT$5.7 億；10 月修訂作業要點允許主要營運在台境外公司納投；Q4 加速核定期 | [中央社 10/04 數發部百億AI投資方案開放境外公司納投](https://cna.com.tw/news/afe/202610040029.aspx)、[數位時代 moda ai startup 100billion plan](https://www.bnext.com.tw/article/90239/moda-ai-startup-100billion-plan) | 1:2.24 的 crowd-in ratio 證明政府資金可帶動民間；但累計 2.55 億 vs 百億目標完成度 <3% 代表 Q4–2027 必加速；對台灣 solo dev 以及 2–5 人 AI 新創：Q4 為補件 window、作業要點新規允許境外公司納投（延台灣 + 新加坡 / 德拉瓦雙重結構的 team）| 🟢 機會：補件遞件諮詢 / pitch deck 顧問 / 財報 due diligence 代做市場需求集中 Q4；🔴 威脅：若 2027 年底前百億未落地將引發國會質詢，審議流程可能回縮變嚴格 |
| 立法院中小微企業 1,000 億轉型條例 Day 14 連續無媒體進展；2027Q1 情境固化 Day 10；R&D 抵減率 20% / 設備投資抵減門檻 NT$25 萬 / 171.6 萬家受惠 soundbite unchanged；12 月本週為最後觀察週 | [CNA 行政院通過中小微企業轉型條例](https://cna.com.tw/news/aipl/202610080165.aspx) | 下週仍無排審新聞則年底難通過、2026 稅年 R&D 支出帳務處理確認落入 2027Q1；對年底 4 週現金流敏感 team：2026 vs 2027 帳務切割仍需依現行稅法走；台灣會計事務所 B2B SaaS「2027Q1 R&D 帳務切割 workflow 自動化」客製需求續存 | 🟢 機會：2027Q1 一次性搶跑導入潮；🔴 威脅：若條例始終懸宕，171.6 萬家受惠 soundbite 失效、solo dev 稅務優惠 narrative 受挫 |
| TSMC 11 月營收 12/10 公告 T-9；10 月營收 NT$586.9B YoY +59.7% MoM +14.7%；Q4 2026 guidance $52.3B–$54.3B；中國 16nm 新規第 12 個交易日 | [TSMC October 2026 Revenue Report](https://pr.tsmc.com/english/news/3349)、[The Standard TSMC tightens China AI chip curbs](https://www.thestandard.com.hk/innovation/article/349047/TSMC-tightens-China-AI-chip-curbs-as-new-US-rules-close-manufacturing-loophole-sources-say) | Q4 月均隱含 US$17.7B 若 11 月營收公告符合或優於預期將進一步強化 AI 伺服器供應鏈題材；對 solo dev 關注 AI infra：中國訂單暫停已實質執行 12 個交易日、無逆轉訊號，Vera Rubin[^vera-rubin] ramp 2027H1 具體化 | 🟢 機會：12/10 公告前倉位布局、繁中「TSMC 11 月營收 + 中國 16nm 新規連續執行週」整合文首篇窗口；🔴 威脅：2027 H1 inference 單價降幅 10–15% 若因中國訂單暫停導致上調，壓力傳導至下游 SaaS |
| 台灣《人工智慧基本法》12/23 一週年 T-22——2025/12/23 立法院三讀通過、授權行政院設立國家 AI 策略專責委員會、數發部負責國際接軌的風險分級框架 | [Baker McKenzie Taiwan AI Basic Act](https://www.bakermckenzie.com/en/insight/publications/2026/01/taiwan-ai-basic-act)、[Chambers AI 2026 Taiwan Trends](https://practiceguides.chambers.com/practice-guides/artificial-intelligence-2026/taiwan/trends-and-developments) | 一週年前後媒體盤點必爆；對台灣 B2B AI 產品：風險分級框架若在週年前後定稿將直接決定 solo dev SaaS 的合規門檻；對 EU AI Act 高風險客戶出具文件的 team：母子法對照必須在 Q1 2027 前更新 | 🟢 機會：繁中「AI 基本法一週年執行盤點 + 風險分級框架草案進度」深度文首篇窗口；🔴 威脅：若數發部風險分級框架 Q1 2027 未出，台灣 AI 新創對歐出口 EU AI Act 合規文件難落地 |

## 🛠 新興 AI 工具

| 工具 | 類別 | 核心用途 | 定價 | 與主流替代品差異 | 採用建議 |
| ---- | ---- | -------- | ---- | ---------------- | -------- |
| Viktor Code 🆕（Product Hunt 近期上榜） | 本機 coding agent | 「懂你的 repo」的本機 coding agent，強調長 context 記憶與 repo-aware prompt | 未揭露；多為 freemium | 相較 Claude Code CLI：強調 repo 索引做為 memory layer 而非每次重讀；相較 Cursor：為 CLI / headless 而非 editor | solo dev 想試新的「repo-aware agent」paradigm；已有 VS Code + Cursor 工作流的 team 可作為 PR 自動化副控台 |
| Tollecode 🆕（Product Hunt 近期上榜） | 本機 AI coding agent | 本機執行、把子任務委派給多個 agent 的本機工具 | 未揭露 | 相較 Claude Code auto mode：顯性委派模型、使用者可選每個 agent 的 provider；相較 OpenAI Agents SDK：本機跑、不走 hosted | 隱私敏感碼庫（金融 / 法務 / 醫療）；需多 provider routing（Claude + Fable + Mistral 並用）的 solo dev |
| buildpipe 🆕（Product Hunt 近期上榜） | AI dev workflow 編排 | 組合、執行、自動化多步 AI 開發 workflow | 未揭露 | 相較 n8n / Make：專注 AI dev；相較 LangGraph：強調 pipeline 可視化與自動化 | 需把多個 Agent SDK / LLM 串成 pipeline 又不想每次寫 orchestrator 的 solo dev |
| Graphbit PRFlow 🆕 | AI code review | AI PR review，focus 在 code review workflow | 未揭露；多為 freemium | 相較 Greptile / CodeRabbit：新進玩家、未知 enterprise 整合深度；相較 GitHub Copilot code review：PR-first | 現有 CodeRabbit 不滿 pricing 的 team 可試用；對 GDPR 高敏感的 team 須先確認 data residency |
| OpenAI ChatKit advanced integration 🔄（Agent Builder EOL 後唯一官方 UI 路徑）| Agent UI SDK | Python / TS SDK 的 `stream_agent_response` helper；hosted backend 消失、frontend 保留 | 開源 + API 成本 | 唯一與 Agent Builder UX 兼容的官方 migration path | 承接 US 客戶 ChatKit 嵌入 migration 的 solo dev 首選；須同步驗證 workflow ID 是否仍能被 ChatKit frontend 解析（多數社群實測答案為「否」）|
| Cyber Monday T+1 續約審查 checklist 🆕 | 財務審查流程 | 11/30 鎖定的 SaaS 年費是否命中真正用量？續約陷阱退費窗口追蹤 | 流程，無軟體成本 | 相較單純看信用卡對帳：主動追蹤每項 SaaS 是否進入「原價續約陷阱」 | 11/30 下單超過 NT$10,000 的 team：72 小時內審查、ToS 允許 7 日退款的 vendor 視用量實測決定保留 |

## 💡 台灣個人可實作 SaaS 點子

### 點子 1：Anthropic ANT Day 8 Rally 後「12/14 Russell + 12/15 Lock-up + 12/21 Nasdaq 100」倒數專題 content SaaS 🔄

- **痛點來源**：Day 8（11/30 Mon）+12% 收 ~$102.92、MSCI 11/30 close 生效、12/01 Tue 為 passive 進場首個完整交易日；Day 5 新低 $73.86 → Day 8 高 $103.75 波動 +40%；12/14 Russell 1000 inclusion T-13 + 12/15 Lock-up 303M 股 T-14 + 12/21 Nasdaq 100 T-20 三層同週倒數；首週 -34% → Day 8 -8% 浮虧收斂；三券商 target range $120–$150（Wedbush $120 / Canaccord $135 / Oppenheimer $150）vs Day 8 收 ~$102.92 隱含 17–46% upside；中文媒體對「Day 8 Rally 後 12/14 passive 進 vs 12/15 insider 出對陣劇本」深度首篇空白
- **目標客群（台灣／亞洲）**：台灣散戶 + 複委託投資人（永豐金、富邦、國泰世華，估 30,000–100,000 人中 1% 願付）、Claude Pro / Teams / Enterprise 大客戶（估 1,500–3,500 家）、AI 相關個股配置者（TSMC、聯發科、緯創、技嘉）、2026Q4–2027Q1 想做 ANT ETF 槓桿配置的個人
- **技術複雜度**：2/5——中文 content + Playwright 爬 10–15 個來源 + Claude Opus 4.7 / Fable 5.2 寫 summary + Recharts 畫 Day 1–8 成交曲線（Day 6 休市 flag、Day 7 半日 flag、Day 8 gap up +12% 標註）+ staggered lock-up 五段甘特圖 + 12/14–12/15 passive 進 vs insider 出對陣時程視覺化 + Beehiiv newsletter funnel
- **預估 MRR**：免費 brief + Patreon \$5–15 tier；Beehiiv \$5 user × 400 users = \$2K MRR；高峰在 12/08–12/14 Russell 1000 inclusion T-7 → T-0 passive flow 布局週 + 12/14–12/15 雙日對陣 + 12/15–12/21 Nasdaq 100 inclusion 布局週，\$5 tier 轉換率 2–4%
- **競品弱點**：Yahoo 財經為片段式新聞；cnyes 無 Day 8 Rally + MSCI 11/30 生效 + 12/14 Russell / 12/15 Lock-up / 12/21 Nasdaq 100 三層時程整合；PressPlay 無針對台灣散戶 AI 配置 niche；英文 Finimize / Cryptobriefing 無中文版
- **切入建議**：今日（12/01 Tue）即寫「Day 8 Rally + MSCI 11/30 生效 passive 首日 + 12/14–12/15 passive 進 vs insider 出對陣劇本」繁中深度首篇；12/02–12/05 連續每日 Day 9–12 盤後 recap；12/08–12/14 轉專題週報 + Patreon \$5 tier；12/14–12/15 做「Russell passive 進 vs 12/15 insider 出 T+1 對陣實況」付費專題

### 點子 2：OpenAI Agent Builder EOL T+1 緊急 migration 承接 · 繁中 B2B 24h playbook 🔄

- **痛點來源**：Agent Builder 已於 US 11/30 Mon 下架、v1/prompts 410 Gone、Evals API & dashboard 同日下架；ChatKit frontend 保留但 hosted backend 消失；社群實測「hosted → self-hosted backend 成本翻倍」cost 擔憂首次進入實證期；Agents SDK export 不轉換 workflow graph；台灣 UTC+8 時差優勢（US 客戶 11/30 下班 → 12/01 Tue 台灣完整工作日）為 T+1 緊急承接窗口 Day 1；但繁中「Agent Builder EOL T+1 24h playbook + ChatKit advanced integration 最佳實務 + self-hosted backend 成本評估 + Agents SDK scaffold 手動補 tool handler + Evals 替代（Braintrust / Langfuse / Humanloop）checklist」深度首篇空白
- **目標客群（台灣／亞洲）**：US 客戶 ChatKit 嵌入 migration（估 200–500 家 / 單案 \$2,000–20,000）、年底前需交付 production agent workflow 的 US SaaS team（估 200–500 家 / 單案 \$3,000–15,000）、依賴 OpenAI Evals dashboard 做 regression 的 team 緊急 fallback（估 300–800 家 / 單案 \$1,500–8,000）、亞洲（日本 / 新加坡 / 韓國）ChatKit 用戶跨境承接（估 100–300 家）
- **技術複雜度**：3/5——Agents SDK scaffold 實跑 + ChatKit Python SDK + `stream_agent_response` helper 範例 code + hosted workflow ID 404 回退腳本 + v1/prompts 到 chat completions prompts 字串 migration 教學 + Evals 到 Braintrust / Langfuse / Humanloop migration checklist + self-hosted backend 成本評估模板 + 時差 handoff workflow（Taipei Tue 09:00–23:00 → US Tue 20:00 – Wed 10:00 handoff）
- **預估 MRR**：單案 \$2,000–20,000；若轉長期 retainer \$500–2,000/mo × 10 客戶 = \$5,000–20,000 MRR；高峰集中在 12/01–12/15（EOL 後首兩週）
- **競品弱點**：OpenAI 官方 migration guide 僅英文；dev.to / medium 多為概念文；AI 資訊農場無實跑 code；日本 classmethod 有英文版 Agent Builder 對比但非繁中 T+1 playbook；中文媒體截至今日無 T+1 當日 handoff 腳本
- **切入建議**：12/01 Tue 09:00 Taipei 即產出繁中「T+1 24h handoff 腳本 + self-hosted backend 成本評估」懶人包（Beehiiv + Threads 短文）+ 上 Upwork / Toptal profile + LinkedIn 冷開發 ChatKit Enterprise 客戶 + Fiverr Business gig $500–2,000 entry package；收 5 案即轉 \$5K+ retainer 方案

### 點子 3：數發部百億 AI 投資方案 Q4 補件遞件代工 · 繁中 solo dev 專用 pitch deck 範本 🆕

- **痛點來源**：數發部百億 AI 投資方案截至 2026/8 月底僅實投 10 家 / NT$2.55 億（距百億目標 <3%）+ 10 月修訂作業要點允許境外公司納投 + Q4 預計加速核定 + 2–3 人 solo dev team 多為個人工作室或有限公司、無 VC pitch deck 經驗；對應「補件諮詢 / pitch deck 顧問 / 財報 due diligence 代做」繁中 solo dev 專用服務市場空白
- **目標客群（台灣／亞洲）**：台灣 solo dev / 2–5 人 AI 新創（估 1,500–3,500 家中 10% 有興趣投遞）、台灣 + 德拉瓦 / 新加坡雙重結構 team（估 300–800 家）、需要台灣政府資金做 bridge 的 pre-seed AI 新創（估 200–500 家）
- **技術複雜度**：2/5——內容為主：數發部作業要點重點整理 + pitch deck 範本（繁中 + 英文對照）+ 財報整理 workflow + 境外公司納投 structure 範本 + Demo Day 準備 checklist + 一對一諮詢流程
- **預估 MRR**：基礎版 pitch deck 範本 \$49 × 50/mo = \$2,500；高階一對一諮詢 \$500/hr × 10h/mo = \$5,000；長期顧問 retainer \$1,000/mo × 5 = \$5,000（合計潛在 \$12.5K MRR）；高峰在 Q4–2027Q1 加速核定期
- **競品弱點**：數發部自家 Demo Day 教育性質偏製作而非 pitch 技巧；創投公會活動以中大型 pitch 為主；台灣 VC 顧問單價太高（\$5,000–20,000）不適合 solo dev；繁中「百億 AI 方案 solo dev 專用 pitch deck」中間層空白
- **切入建議**：以「數發部百億 AI 方案 Q4 solo dev 補件 checklist」為 lead magnet 做 Beehiiv 訂閱漏斗 + Threads 冷貼 + 經濟部中小企業數位轉型輔導顧問 referral；Q4 2026 → Q1 2027 為黃金 4 個月窗口

## 🧰 工具堆疊更新

- **Claude Fable 5.2 + Mythos 5.2**（11/9 release）：$8/$40 per 1M；Artificial Analysis[^artificial-analysis] 65 anchor 續行；可直接替換 Opus 5.5 default；長 agent loop 密集場景評估 Mythos 5.2（verified org only）
- **GitHub Copilot 週 11/9 更新**：JetBrains Air + Xcode 加入；agent 核准規則免 interactive；Fable 5.2 + Gemini 4 Carbon 可試用；iOS solo dev 可試 Xcode agent
- **ChatKit + Agents SDK**（Agent Builder EOL 已於 11/30 完成）：唯一官方 migration 路徑；Agents SDK export 不轉換 workflow graph；ChatKit frontend 保留但 hosted backend 消失；self-hosted backend 成本實測進入實證期
- **Evals 替代堆疊**：Braintrust / Langfuse / Humanloop 擇一；OpenAI Evals API & dashboard 11/30 已 410 Gone
- **Cyber Monday T+1 續約審查**：11/30 下單後 72h 為退費 / 降級最後窗口；多數 vendor ToS 允許 7 日退款

## ⚡ 今日行動建議

- [ ] **產出繁中「ANT Day 8 Rally + MSCI 11/30 生效 + 12/14–12/15 passive 進 vs insider 出對陣」深度首篇**（Beehiiv + Threads，12/01 Tue 18:00 Taipei 前上線搶 US Tue 盤前 search traffic）；預期成本 Beehiiv \$8/mo / 預期產出 \$5–20K Q1 2027 content 轉 ETF 教學課程
- [ ] **OpenAI Agent Builder EOL T+1 24h playbook 上 Upwork / Toptal profile**（繁中 + 英文對照）、LinkedIn 冷開發 10 家 US ChatKit Enterprise 客戶；預期成本 \$0 / 預期產出 1–3 案 single-project \$2–5K
- [ ] **Cyber Monday 續約陷阱 72h 審查**：列出 11/30 下單超過 NT$5,000 的 SaaS，比對實際用量；ToS 允許退款的 vendor 試用 1–3 日後決定；預期節省 \$100–500
- [ ] **數發部百億 AI 方案 Q4 補件 checklist 繁中 lead magnet**：下午前 draft 範本、晚上 Threads 發佈；預期成本 \$0 / 預期產出 Beehiiv 訂閱 50–100 人
- [ ] **TSMC 11 月營收 12/10 T-9 監控設定**：建立 Linear / Notion dashboard 追蹤 ANT / TSMC / 立法院三線；預期成本 \$0

## ⏳ 待觀察

- **ANT Day 9（12/01 Tue）開盤走勢**：MSCI passive 進場首個完整交易日；若 Day 9 收盤守 $100+ 將確立 Day 8 Rally 為 regime shift；跌破 $95 則需警戒 12/15 lock-up 前情緒面再壓縮。
- **TSMC 11 月營收 12/10 公告**：Q4 月均隱含 US$17.7B；若 11 月營收 < US$17B 將引發供應鏈題材分化。
- **立法院中小微企業條例 12 月排審**：連續 14 日無媒體進展；若 12/08 前仍無排審新聞，2027Q1 情境固化為最終結果。
- **數發部百億 AI 投資方案 Q4 核定進度**：8 月底 10 家 / 2.55 億；若 12 月底前無追加核定將面臨預算執行率壓力。
- **Google Gemini 4 全量釋出時程**：9/30 公告「Argon」給 cybersecurity 合作夥伴後尚無正式 GA 日期；若 12 月內未 GA 將推遲到 2027Q1。
- **OpenAI 對 Theo Browne 公開信回應**：T+13 續無正式回應；11/30 Mon Day 8 雙假後首個完整工作日已過仍無發聲，GPT-6.2 Astra 負評 anchor 進一步固化。
- **台灣《人工智慧基本法》12/23 一週年 T-22**：風險分級框架草案進度為盤點焦點。

[^moda]: 數位發展部（Ministry of Digital Affairs, moda），2022/8 成立的中央部會，整合原國家通訊傳播委員會、行政院資通安全處與交通部郵電部分業務。負責台灣數位轉型、數位基礎建設、資通安全治理與 AI 政策推動，是「加強投資 AI 新創實施方案」的主責單位。

[^artificial-analysis]: 獨立 LLM 綜合評比平台，以推論速度、價格、Intelligence Index 等維度為主流模型打分。其 Intelligence Index 已成為業界比較 Claude、Gemini、GPT 等旗艦模型表現的常見參考分數，但採通用任務，不代表特定工作流下的實測表現，仍建議以自家 scenario 驗證。

[^msci-gsi]: MSCI Global Standard Indexes，MSCI 編製的大型股標準指數系列，為全球追蹤型 ETF 與共同基金廣泛對標的基準之一。成分股新增或剔除於生效日 close 後正式計入，會驅動被動型資金在收盤前後機械式調倉，形成所謂「passive flow catalyst」事件窗口。

[^russell-1000]: FTSE Russell 編製的美股大型股指數，涵蓋 Russell 3000 市值前約 1,000 檔個股，為 iShares IWB 等多檔大型 ETF 追蹤標的。新上市股票若符合 Fast Entry 條件可在例行年度 reconstitution 之外提早納入，伴隨固定日期的被動資金買盤。

[^chatkit]: OpenAI 於 2025 年推出的 Agent 介面 SDK（Python / TypeScript），讓開發者把 agent 對話 UI 嵌入自家產品。Agent Builder 於 2026/11/30 EOL 後，hosted backend 下架、前端 SDK 保留，開發者需改用 Agents SDK 自建 self-hosted backend 才能沿用 ChatKit UI。

[^vera-rubin]: NVIDIA 下一代 GPU 架構代號，接續 Blackwell / Blackwell Ultra，命名自暗物質天文學家 Vera Rubin。預計 2026 下半年開始量產、2027H1 ramp，對 TSMC CoWoS-L 先進封裝與 HBM4 供應鏈具關鍵拉動效應，是 AI infra 2027 題材主線之一。

## 📚 引用來源

1. [Fool.com — Why Anthropic Stock Is Up Today (11/30)](https://www.fool.com/investing/2026/11/30/why-anthropic-stock-is-up-today/) — 2026-11-30
2. [Benzinga — Anthropic Rallies 12%, Alphabet Jumps 6%: Stock Market Today](https://www.benzinga.com/markets/equities/26/11/63718705/stock-market-today-anthropic-alphabet-ai-rebound-cybersecurity) — 2026-11-30
3. [Aroundprague — Why Is Anthropic Stock Up Today? Shares Rise 8% to $99.19 as MSCI Index Buying and a Bullish Letter Lift ANT](https://aroundprague.cz/en/news/us/why-is-anthropic-stock-up-today-shares-rise-8-to-99-19-as-msci-index-buying-and) — 2026-11-30
4. [StockTwits — Anthropic To Join MSCI Large Cap And FTSE Global Indexes After Record IPO](https://stocktwits.com/news-articles/markets/equity/anthropic-to-join-msci-large-cap-and-ftse-global-indexes-after-record-ipo/cNbio70R90w) — 2026-11
5. [Newsquawk — MSCI to add Anthropic to large-cap segment of MSCI Global Standard Indexes on November 30th](https://www.newsquawk.com/headlines/msci-to-add-anthropic-to-largecap-segment-of-msci-global-standard-indexes-on-november-30th) — 2026-11-13
6. [Newsquawk — FTSE Russell says Anthropic (ANT) will be a fast entry to the FTSE Global Equity Index Series](https://www.newsquawk.com/headlines/ftse-russell-says-anthropic-ant-will-be-a-fast-entry-to-the-ftse-global-equity-index-series) — 2026-11
7. [OpenAI Community — Deprecation notice: Agent Builder](https://community.openai.com/t/deprecation-notice-agent-builder/1382650) — 2026-06-03 原公告 / 2026-11-29 社群討論
8. [MCP Directory — OpenAI is winding down Agent Builder and Evals: your migration guide](https://mcp.directory/blog/openai-agentkit-deprecation-2026) — 2026-11
9. [Pickaxe — OpenAI Agent Builder deprecation](https://pickaxe.co/post/openai-agent-builder-deprecation) — 2026-11
10. [Developer's Digest — OpenAI Agent Builder Evals migration](https://www.developersdigest.tech/blog/openai-agent-builder-evals-migration) — 2026-11
11. [中央社 — 數發部百億 AI 投資方案開放境外公司納投](https://cna.com.tw/news/afe/202610040029.aspx) — 2026-10-04
12. [數位時代 — moda ai startup 100billion plan](https://www.bnext.com.tw/article/90239/moda-ai-startup-100billion-plan) — 2026-10
13. [TSMC — October 2026 Revenue Report](https://pr.tsmc.com/english/news/3349) — 2026-11-10
14. [The Standard — TSMC tightens China AI chip curbs](https://www.thestandard.com.hk/innovation/article/349047/TSMC-tightens-China-AI-chip-curbs-as-new-US-rules-close-manufacturing-loophole-sources-say) — 2026-11-19
15. [Cryptobriefing — Anthropic's first major lock-up expiration arrives December 15](https://cryptobriefing.com/anthropic-lock-up-expiration-december-15/) — 2026-11
16. [Cryptobriefing — Short interest in Anthropic climbs ahead of December 15 IPO lockup](https://cryptobriefing.com/anthropic-short-interest-ipo-lockup/) — 2026-11
17. [Baker McKenzie — Taiwan AI Basic Act](https://www.bakermckenzie.com/en/insight/publications/2026/01/taiwan-ai-basic-act) — 2026-01
18. [Chambers — Artificial Intelligence 2026 Taiwan Trends and Developments](https://practiceguides.chambers.com/practice-guides/artificial-intelligence-2026/taiwan/trends-and-developments) — 2026
19. [Cybernews — Top Cyber Monday AI tool deals 2026](https://cybernews.com/ai-tools/best-ai-tools-black-friday-deals/) — 2026-11
20. [Groupboss — 80+ Cyber Monday SAAS Deals 2026](https://groupboss.io/blog/cyber-monday-saas-deals) — 2026-11
21. [CNA — 行政院通過中小微企業轉型條例](https://cna.com.tw/news/aipl/202610080165.aspx) — 2026-10-08
22. [Khaleej Times — Google announces Gemini 4 flagship AI model after months of delays](https://www.khaleejtimes.com/business/google-announces-gemini-4-flagship-ai-model-after-months-of-delays-2) — 2026-10
23. [InfoWorld — Google plans Gemini 4 release before year-end](https://infoworld.com/article/4226642) — 2026-09-24
