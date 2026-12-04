---
title: 每日創業情報 — 2026-12-05
date: 2026-12-05
tags: 創業情報, AI 產業, SaaS, 台灣
summary: Nasdaq-100 官方 12/03 公告 ANT 以 fast entry rule 於 12/21 open 納入、ANT Day 11 收 $121.04 ATH、Cursor → Grok Build 11/30 rebrand 落地 + 12/07 @Build 切換 T-2、TSMC 11 月營收 12/10 T-5 中信 ~NT$5,690B vs 統一 NT$5,510–5,890B 區間名師喊高峰已過、立院轉型條例 Day 19 本週最後觀察日、數發部 AI 算力池 2026/9 底 320 家 / 266 模型新 datapoint、AI 基本法 12/23 T-18、OpenAI Agent Builder EOL T+5。
keywords: Anthropic ANT Nasdaq 100 fast entry rule December 21 2026 effective open annual reconstitution official announcement December 3 Thursday, Anthropic ANT Day 11 December 3 2026 close 121.04 ATH intraday 123.20 8 percent surge Nasdaq confirmation, Cursor Grok Build rename November 30 2026 Anysphere SpaceX xAI 60 billion deal December 7 at Build handle switch, TSMC November 2026 revenue December 10 forecast Chinatrust 5690 billion Uni-President 5510 5890 billion range analyst peak past month decline, 立法院 中小微企業 轉型條例 Day 19 12月5日 最後觀察日 2027Q1 情境固化 排審 無進展, 數發部 AI 算力池 2026年9月 320家 266模型 140片 GPU 國家策略性產業 投資租稅減免, Taiwan AI Basic Act December 23 2025 one year anniversary T-18 risk classification framework moda, OpenAI Agent Builder EOL T+5 Taipei December 5 2026 FastAPI custom ChatKit self-hosted backend cost postmortem week 2, Google Antigravity 2.0 Agent Manager Automations v2.37 standalone app Gemini 4 Argon IDE changelog 2026, Product Hunt Plurai Simulation Harness Memory Magic Patterns Agent 2.0 Intuned Agent Airbyte Agents Skill Inspector Otari Mozilla AI Laravel Rust 12月 2026, ABConvert 林益弘 Shopify A/B 測試 台灣 新創 一人公司 美國 Shopify 用戶 營收 百萬美元 2026 case study
---

# 每日創業情報 — 2026-12-05

## 🎯 今日 TL;DR

- **🆕 Nasdaq-100 官方公告落地 12/03 US Thu ANT 以 fast entry rule 於 12/21 open effective** — Nasdaq 於 12/03 Thu 盤後正式公告 Anthropic 將於 **December 21, 2026 開盤**納入 Nasdaq-100 Index，走 **fast entry rule**[^fast-entry-rule]（新上市股於第 7 個交易日 ranking、若 top-40 則納入）；完整年度 reshuffle 全數結果將於 **12/11 Fri 盤後**公布。先前「12/14 Russell 1000 open effective + 12/21 Nasdaq 100 effective」兩層倒數自 12/03 Thu 起正式從「推論」變「官方」，regime shift 確認性由市場 pricing 升級為指數維運事件。
- **🔄 ANT Day 11 收 $121.04 ATH + Day 12 (12/04 US Fri) 盤中 +1% 緩步** — 12/03 Thu 收盤 **$121.04（+8%）**為 IPO 後最高收盤，盤中觸 ATH **$123.20**；Day 12 (12/04 Fri) 盤中初步 +1% 區間震盪（Motley Fool 口徑）、Robinhood day range $112–$123 之間、premarket 116.85（-4.5% vs Day 11 close）；突破 IPO 盤中高 $115.10 後 $115 轉支撐、$125 為下個心理關卡；5 券商 range HSBC Hold $90 / Ives Yorkville $120 / Wedbush $120 / Canaccord $135 / Oppenheimer $150 相對 $121 隱含 downside -26% vs upside +24%。
- **🆕 Cursor → Grok Build 11/30 Mon rebrand 正式落地 + 12/07 Mon @Build 切換 T-2** — SpaceX 於 8/14 以 $60B 全股票收購 Anysphere 後 11/30 Mon 完成 rebrand，Cursor 桌面 app 變為 **Grok Build 桌面 app**、terminal 工具變為 Grok Build companion，Cursor 團隊編入 **SpaceXAI**[^spacexai]；**12/07 Mon 起 Slack / GitHub / Linear / Jira 內 `@Cursor` tag 一律改為 `@Build`**、CLI 與 API 腳本維持相容；訂閱 plan / 價格 / Composer 系列命名 (Composer 2.5 / Composer 3) 在 rebrand 後尚未同步官方 release notes、既有 Cursor Pro 用戶處於「Grok Build Pro 隱含續約」懸浮狀態。
- **🔄 TSMC 11 月營收 12/10 T-5 + 中信投顧 ~NT$5,690B vs 統一投顧 NT$5,510–5,890B 區間 + 「高峰期已過」敘事首發** — Yahoo 奇摩股市整理：中信投顧估 **~NT$5,690B**（≈ US$17.9B）、統一投顧估 **NT$5,510–5,890B 區間**（≈ US$17.3–18.5B）；另有 3 大名師口徑「高峰期已過」、單月可能 **月減一成**（即 vs 10 月 NT$586.9B 下探 NT$528B 下緣）；若 11 月 ≥NT$570B 則 Q4 top-of-range US$54.3B 鎖定、若 <NT$540B 則 Q4 下緣 US$52.3B 壓力顯現；savings clause[^savings-clause] 12/21 到期 T-16 + 12/14 Russell 1000 open effective T-9 + 12/21 Nasdaq-100 open effective T-16 同月三事件收斂為跨週交易主題。
- **🔄 立法院中小微企業 1,000 億轉型條例 Day 19 本週最後觀察日 12/05 Fri Taipei** — 條例本週 12/01–12/05 最後觀察週已到末日；12/05 Fri Taipei 當日仍無立院排審新聞、2026/10/08 行政院會通過後至今 **58 日無排審**；R&D 抵減率 20% / 設備投資抵減門檻 NT$25 萬 / 171.6 萬家受惠 soundbite unchanged；**2027Q1 作為申請起點情境自今日起正式固化**。
- **🆕 數發部 AI 算力池 2026/9 底 320 家業者 / 266 模型 / 140 片 GPU 擴充 新 datapoint** — 截至 2026/9 底已助 **320 家業者 使用**、累計開發 **266 個模型 + AI 應用服務**（其中 80 家資服業者完成 AI 服務產品化）、2026 年計畫將算力擴充至 **140 片 GPU**；AI 算力中心已被數發部**認定為國家策略性產業**並送審投資租稅減免評估案；相較 8 月底「百億 AI 投資方案 10 家 / 2.55 億」的直接投資線，算力池為更廣泛的 inference infrastructure 公共財線、320 家 vs 10 家為完全不同數量級的服務面。
- **🔄 OpenAI Agent Builder EOL T+5 Taipei 第二週開始 + 社群第一手「economically unviable」anecdote 浮現** — Taipei 12/05 Fri 為 T+5 第二週起始日；OpenAI 社群論壇 verified：有用戶已完成遷移到 self-hosted FastAPI custom ChatKit backend，直言「migrating to manage the backend myself, makes the use of this tool economically unviable」；但仍無具體 AWS / Cloudflare bill 數字；T+5 繁中「self-hosted bill postmortem 深度首篇」窗口仍開放、US client migration 單案 $2,000–20,000 需求進入第二波湧入期。

## 🔄 昨日追蹤

- 🆕 **Nasdaq-100 Dec 21 inclusion 官方公告 12/03 Thu 落地**：先前每日 brief 的 「12/21 Nasdaq 100 effective」皆為推論、標註「官方未 confirm」；12/03 Thu 盤後 Nasdaq 正式公告以 fast entry rule 納入，自今日起完全移出推論範疇。
- 🔄 **ANT Day 11 盤中 $123.18–$123.20 突破 IPO 高 → Day 11 收 $121.04 ATH + Day 12 (12/04 US Fri) 盤中 +1%**：Day 11 盤中高由 12/04 brief 的 $123.18 向上微修至 $123.20（Robinhood / TradingView 口徑）、收盤 $121.04 為 ATH；Day 12 盤中 +1% 區間震盪為「公告後第二日消化期」典型節奏。
- 🔄 **FTSE Russell 官方 12/11 close 納入 / 12/14 open effective T-9**：12/04 brief 的 T-10 遞延 1 日 → T-9；JPM[^jpm-passive-inflow] $12.7B Nasdaq-100 passive inflow 估算基礎在 12/03 Nasdaq 官方公告後實質鎖定。
- 🔄 **TSMC 11 月營收 T-6 → T-5**：新增中信 ~NT$5,690B / 統一 NT$5,510–5,890B 兩家投顧 point estimate；新增「3 大名師高峰期已過 + 月減一成」反向敘事為 downside scenario。
- 🔄 **立法院中小微企業條例 Day 18 → Day 19 本週最後觀察日 12/05**：若 12/05 Fri Taipei 收盤仍無排審新聞 → 2027Q1 情境固化為最終結果。
- 🆕 **Cursor → Grok Build 11/30 Mon rebrand 落地 + 12/07 @Build 切換 T-2**：11 月底 Cursor Composer 3 / Vega 不明的懸念被 rebrand 事件覆蓋；dev tool migration 路徑新增「Grok Build ↔ 原生 Cursor fork（社群分支）」選項。
- 🔄 **數發部百億 AI 投資方案 Q4 加速核定期 Day 4 + AI 算力池 320 家 / 266 模型 新 datapoint**：投資 10 家 / 2.55 億 unchanged、算力池服務 320 家為「百億 AI 外另一條公共財線」的證據。
- 🔄 **台灣 AI 基本法 12/23 一週年 T-19 → T-18**：倒數窗口收斂一日、12/23 一週年媒體盤點預期於 12/16–12/23 密集爆發。
- 🔄 **OpenAI Agent Builder EOL T+4 → T+5 Taipei**：進入第二週；社群 verified「economically unviable」anecdote 為第二週首個質性 datapoint。

## 📰 台灣特定產業動向

| 事件 | 來源 | 對台灣獨立開發者的影響 | 機會/威脅 |
| ---- | ---- | ---------------------- | --------- |
| TSMC 11 月營收 12/10 T-5 + 中信投顧 ~NT$5,690B vs 統一投顧 NT$5,510–5,890B 區間 + 「3 大名師高峰期已過 + 月減一成」反向敘事浮現：10 月 NT$586.9B 為 2026 單月新高、Q4 guidance US$52.3B–54.3B（NT$1,076B–1,117B）中值隱含 11+12 月合計 NT$1,076B、中國 2025 年營收占比 9%、美 11/19 新規第 16 個交易日、savings clause 12/21 到期 T-16 | [Yahoo 奇摩股市 — 台積電11月營收下周出爐！2大分析師最高喊到5890億元 年增逾6成](https://tw.stock.yahoo.com/news/%E5%8F%B0%E7%A9%8D%E9%9B%BB11%E6%9C%88%E7%87%9F%E6%94%B6%E4%B8%8B%E5%91%A8%E5%87%BA%E7%88%90%EF%BC%812%E5%A4%A7%E5%88%86%E6%9E%90%E5%B8%AB%E6%9C%80%E9%AB%98%E5%96%8A%E5%88%B05890%E5%84%84%E5%85%83-%E5%B9%B4%E5%A2%9E%E9%80%BE6%E6%88%90-042356399.html)、[Yahoo 奇摩股市 — 台積電11月營收明揭曉！3大名師齊喊高峰期已過 他估恐月減一成](https://tw.stock.yahoo.com/news/%E5%8F%B0%E7%A9%8D%E9%9B%BB11%E6%9C%88%E7%87%9F%E6%94%B6%E6%98%8E%E6%8F%AD%E6%9B%89%EF%BC%813%E5%A4%A7%E5%90%8D%E5%B8%AB%E9%BD%8A%E5%96%8A%E3%80%8C%E9%AB%98%E5%B3%B0%E6%9C%9F%E5%B7%B2%E9%81%8E%E3%80%8D-%E4%BB%96%E4%BC%B0%E6%81%90%E6%9C%88%E6%B8%9B%E4%B8%80%E6%88%90-043519430.html)、[TrendForce — TSMC Lifts 2026 Growth Forecast to 44%, Eyes Record 4Q Revenue of Up to US$54.3B](https://www.trendforce.com/news/2026/10/15/news-tsmc-lifts-2026-growth-forecast-to-44-eyes-record-4q-revenue-of-up-to-us54-3b-up-14-qoq/) | 若 11 月 ≥NT$570B（統一區間上緣）→ Q4 top-of-range US$54.3B 鎖定；若 <NT$540B（月減一成情境）→ Q4 下緣壓力顯現、下游 AI 伺服器 YoY 預測需下修；對 solo dev 關注 AI infra：中信 ~NT$5,690B 若兌現代表「與 10 月基本持平」regime 延續；統一 NT$5,890B 上緣兌現則 Q4 上緣鎖定；名師「月減一成」下探 NT$528B 兌現則下游 SaaS 2027Q1 inference 成本壓力劇升 | 🟢 機會：12/10 公告前 T-5 → T-0 繁中「中信 vs 統一 vs 名師高峰已過 三套情境模擬 + 緯創 / 技嘉 11 月營收 YoY 傳導模型」深度首篇窗口；🔴 威脅：若名師情境兌現（月減一成），Q1 2027 AI 推論單價成本壓力傳導至下游 SaaS、台灣 AI 類股情緒轉負、Vera Rubin[^vera-rubin] 2027H1 ramp 時程下修 |
| 立法院中小微企業 1,000 億轉型條例 Day 19 **本週最後觀察日 12/05 Fri Taipei 當日仍無排審新聞 → 2027Q1 情境正式固化**：R&D 抵減率 20% / 設備投資抵減門檻 NT$25 萬 / 171.6 萬家受惠 soundbite unchanged + 10/08 行政院通過至今 58 日無排審新聞 + 本週 12/01–12/05 最後觀察週每日連續觀察 | [CNA — 行政院通過中小微企業轉型條例](https://cna.com.tw/news/aipl/202610080165.aspx)、[經濟日報 — 立院新會期朝野優先法案 PK](https://money.udn.com/money/story/7307/9778118)、[iThome — 中小微企業發展條例修正草案](https://www.ithome.com.tw/news/179523) | 2027Q1 情境固化日定於今日；R&D 20% 抵減率對 solo dev 友善但入帳需 Q1 2027；對年底 4 週現金流敏感 team：2026 稅年 R&D 支出帳務處理確認落入 2027Q1、本週內須以現行稅法走帳；台灣會計事務所 B2B SaaS「2027Q1 R&D 帳務切割 workflow 自動化」客製需求續存 | 🟢 機會：「2027Q1 轉型條例 R&D 抵減 20% 情境準備 workflow」為 Q1 2027 首篇、搶在母子法施行週前上線作為 lead magnet；🔴 威脅：若條例始終懸宕，171.6 萬家受惠 soundbite 失效、solo dev 稅務優惠 narrative 受挫、2026 稅年優惠全數錯過、立院新會期整體產經八案可信度崩落 |
| 數發部 AI 算力池 2026/9 底 **320 家業者 / 266 個模型 + AI 應用服務 / 140 片 GPU 擴充** 新 datapoint + AI 算力中心已認定為國家策略性產業 + 送審投資租稅減免評估案：相較 8 月底「百億 AI 投資方案 10 家 / 2.55 億」直接投資線，算力池為更廣泛 inference 公共財、80 家資服業者完成 AI 服務產品化 | [udn Money — 數發部擴充 AI 算力池 2026年預計可協助逾300家次業者](https://money.udn.com/money/story/7307/9387010)、[udn — AI 新創獲百億基金助攻 數發部已核定投資10家、帶動民間資金5.7億](https://udn.com/news/story/7240/9813270)、[Technews — 百億 AI 基金首年僅投 7,500 萬 5家獲投新創](https://technews.tw/2026/03/07/moda-first-year-results-of-the-ai-startup-initiative) | 320 家 vs 投資 10 家數量級差（32x）→ solo dev / 2–5 人團隊更可及的實體支持為「算力池申請」而非「百億投資核定」；80 家資服業者 AI 服務產品化為可複製商業模式樣本；AI 算力中心國家策略性產業認定 + 投資租稅減免評估 → 2027 民間資料中心 AI infra 投資 cost basis 可能大幅下修 | 🟢 機會：繁中「數發部 AI 算力池申請 step-by-step + 320 家受惠樣本抽樣 + 80 家產品化 case study 抽樣」深度首篇窗口開啟；補件諮詢 / 申請代辦 單案 NT$5,000–30,000；🔴 威脅：若 2027 預算執行率 <50% 將引發國會質詢、GPU 擴充延期；算力池門檻未分級則 solo dev / seed 期新創申請排隊時間拉長 |
| 台灣《人工智慧基本法》12/23 一週年 T-18：2025/12/23 立法院三讀通過已滿一年；國科會主責、數發部負責風險分類框架（2026/7 公布 3 大類 20 項子類、採「分類而非分級」）、次長侯宜秀目標 2 年內完成法規調適；一週年媒體盤點預期於 12/16–12/23 密集爆發 | [Baker McKenzie — Taiwan AI Basic Act](https://www.bakermckenzie.com/en/insight/publications/2026/01/taiwan-ai-basic-act)、[iThome — 數發部 AI 風險分類框架](https://www.ithome.com.tw/news/175467)、[技術新聞 — AI 基本法草案 數發部](https://technews.tw/?p=1374796) | 一週年媒體盤點必爆；對歐出口 EU AI Act 高風險客戶出具文件的 team：母子法對照必須在 Q1 2027 前更新；對台灣 AI SaaS：採「分類而非分級」差異化於 EU AI Act 分級，合規說明文案與 EU AI Act 版本需雙軌維運 | 🟢 機會：繁中「AI 基本法一週年執行盤點 + 風險分類 3 大類 20 項子類 + EU AI Act 對照表」深度首篇窗口 T-18 進一步收斂；🔴 威脅：若數發部母子法 Q1 2027 未定稿，台灣 AI 新創對歐出口合規文件難落地、EU AI Act 需求迴流歐洲本地顧問 |

## 🛠 新興 AI 工具

| 工具 | 類別 | 核心用途 | 定價 | 與主流替代品差異 | 採用建議 |
| ---- | ---- | -------- | ---- | ---------------- | -------- |
| Grok Build（原 Cursor）🆕（11/30 rebrand 落地 + 12/07 @Build 切換 T-2） | AI coding IDE | 原 Cursor Composer / Agents Window 功能整組納入 xAI Grok 系列 | 訂閱 / 價格 rebrand 後未同步正式 release notes；既有 Cursor Pro 用戶處於「Grok Build Pro 隱含續約」懸浮狀態 | 相較 GitHub Copilot：Grok Build 強調 agent-first + @Build Slack / GitHub / Linear / Jira 捆綁；相較 Claude Code CLI：IDE 內 multi-agent 窗格原生；相較 Codex CLI：編入 xAI / SpaceXAI 母體後 GPU infra 與 Grok 4 模型優先 | 既有 Cursor Pro 用戶 12/07 Mon 前確認 @Build tag 切換配置；對 2026Q4 Composer 3 / Vega 等待派：重新評估 migration 候選 (Grok Build + Claude Code + Codex CLI 三主線 + GitHub Copilot MAI Code 2 Flash 備胎)；資料敏感 team：新 SpaceX / xAI ownership 需重做 data residency 盡職調查 |
| Plurai Simulation 🆕（Product Hunt 近期上榜） | Agent eval / simulation | 模擬世界讓 agent 每次 run 都能改進 | 未揭露；多為 freemium | 相較 Braintrust / Langfuse：以 simulation-based improvement 為核心而非純 trace log；相較 Lindy / Rowboat：偏 self-improve 迴圈而非固定 workflow | 做 long-running agent / self-improving loop 的 solo dev；原生 LangGraph / CrewAI 不夠用時值得試 |
| Harness Memory 🆕（Product Hunt 近期上榜） | Agent memory | 跨 harness 的 long-term agent memory | 未揭露；多為 freemium / early access | 相較 Mem0 / Letta：跨 harness（Claude Code、Cursor、Codex 等）的 portability 為差異化；相較 LangGraph memory：off-shelf service、非 self-host | 多個 agent harness 並用的 solo dev；跨 session 要保留長期狀態、不想自架 Postgres + vector DB 的 team |
| Magic Patterns Agent 2.0 🆕 | AI design agent | 從 idea 到 production 的設計 agent | 未揭露；多為 freemium | 相較 v0 / Lovable / Bolt：以 design agent 定位、強調從 idea → production 全鏈；相較 Figma Make：加 agent 自動迭代 | 做 B2C landing / onboarding 的 solo founder；MVP 設計到 production ship 一條龍需求 |
| Intuned Agent 🆕（Product Hunt 近期上榜） | Browser automation agent | AI 自動建置 + 維運 production browser automation | 未揭露 | 相較 Playwright CodeGen：AI 主生 + 自愈；相較 Browserbase：加 agent 層自動維運 | 爬資料做 price intelligence / lead gen 的 solo dev；原 Selenium / Playwright 腳本易壞時值得切 |
| Airbyte Agents 🆕 | Agent context layer | Production-grade AI agent 的 context layer | 未揭露；多半 freemium + Enterprise | 相較 LangChain 原生 RAG：以 Airbyte 的 600+ connector 為差異化；相較 LlamaIndex：Airbyte 體系做 extract + load 原生 | 已用 Airbyte 作資料 pipeline 的 team 免費加 agent 層；需跨 CRM / Postgres / Notion 做 agent memory 的 team |
| Skill Inspector 🆕（Product Hunt 近期上榜） | Agent skill security | AI agent skill 自動審查 / 偵測 malware | 未揭露；多半 freemium | 相較 Semgrep / Snyk：專注 agent skill 語義分析；相較 Claude Code skills / plugins 原生檢查：為第三方獨立服務 | Claude Code / MCP server 跑第三方 skills 的 solo dev；對 supply-chain attack 敏感的 team |
| Otari by Mozilla AI 🆕（Product Hunt 12/04 上榜） | Agent orchestration | Open-source：讓 agent 用到的每個 model 與 tool 都可配置 | 免費 open-source | 相較 LangGraph：偏 configuration-first、不綁單一 framework；相較 Smithery：為執行層而非 server registry | 偏好 open-source + 本地部署的 solo dev；資料敏感 air-gapped scenario 的 team |

## 💡 台灣個人可實作 SaaS 點子

### 點子 1：Nasdaq-100 官方公告 + ANT Day 11 ATH $121.04 + 12/11 Russell / 12/21 Nasdaq-100 雙 effective 繁中深度續篇 content SaaS 🔄

- **痛點來源**：Nasdaq-100 12/03 Thu 盤後正式公告 ANT 以 fast entry rule 於 12/21 open effective（T-16 從推論 → 官方）+ FTSE Russell 官方 notice 12/11 close 納入 Russell 1000 / 12/14 open effective T-9 + ANT Day 11 收 $121.04 ATH（+8%、盤中 ATH $123.20）+ Day 12 (12/04 US Fri) 盤中 +1% 緩步 + 突破 IPO 盤中高後 $115 轉支撐 $125 新心理關卡 + 五券商 range HSBC $90 / Ives Yorkville $120 / Wedbush $120 / Canaccord $135 / Oppenheimer $150 相對 $121 隱含 downside -26% vs upside +24% + JPM $12.7B Nasdaq-100 passive inflow 自公告後實質鎖定 + 12/15 Lock-up 303M 股解鎖 T-10 同月四事件收斂 + Ives attribution 誤認需更正（Yorkville Ives 而非 Wedbush、Wedbush 為 Ygal Arounian）+ SpaceX July 2026 納入 Nasdaq-100 當日 -7% 的歷史對照；繁中媒體對「Nasdaq-100 官方公告落地 + ANT Day 11 ATH $121.04 + 12/11 Russell 公告 T-6 + 12/14 Russell open T-9 + 12/21 Nasdaq-100 open T-16 + SpaceX -7% 歷史對照」6 合 1 深度續篇窗口空白
- **目標客群（台灣／亞洲）**：台灣散戶 + 複委託投資人（永豐金、富邦、國泰世華，估 30,000–100,000 人中 1% 願付）、Claude Pro / Teams / Enterprise 大客戶（估 1,500–3,500 家）、AI 相關個股配置者（TSMC、聯發科、緯創、技嘉）、2026Q4–2027Q1 做 ANT / Microsoft / Alphabet rotation 的個人、AI SaaS CFO 追蹤模型成本與供應商股價連動的 team、「SpaceX-Anthropic 兩個 fast entry case 對照」研究需求的 finance / strategy 顧問
- **技術複雜度**：2/5——中文 content + Playwright 爬 20 個來源 + Claude Opus 4.7 / Fable 5.2 寫 summary + Recharts 畫 Day 1–12 成交曲線（Day 6 休市 flag、Day 7 半日 flag、Day 8 +15.86% 標註、Day 11 盤中 ATH $123.20 + 收 $121.04 ATH 標註、Day 12 盤中 +1% 標註、IPO $115.10 盤中高延伸線顯示已被突破並轉支撐）+ 五券商 target range 雙向 spread 視覺化（HSBC $90 下緣 -26% / Oppenheimer $150 上緣 +24% / Day 11 $121 中位）+ staggered lock-up 五段甘特圖 + 12/11 Fri close 雙事件（Nasdaq 完整 reshuffle 公告 + Russell 1000 納入）→ 12/14 Russell open → 12/15 Lock-up → 12/21 Nasdaq-100 open 四事件時程視覺化 + SpaceX 2026/7 納入 Nasdaq-100 當日 -7% 歷史對照線 + Beehiiv newsletter funnel
- **預估 MRR**：免費 brief + Patreon $5–15 tier；Beehiiv $5 user × 700–1,400 users = $3.5–7K MRR（相較 12/04 範圍上調，因 Nasdaq 官方公告落地加重新聞價值 + Day 11 ATH + Day 12 緩步 narrative 續強）；高峰在 12/09–12/11 Nasdaq 完整 reshuffle 公告 + Russell 1000 inclusion T-2 → T-0 雙事件 + 12/11–12/14 Russell 1000 effective 布局週 + 12/15 Lock-up vs insider 出對陣雙日 + 12/15–12/21 Nasdaq-100 effective 布局週；$5 tier 轉換率 2–4%
- **競品弱點**：Yahoo 財經為片段新聞；cnyes 無 Nasdaq-100 官方公告 + Day 11 ATH + 五券商 range 整合；PressPlay 無針對台灣散戶 AI 配置 niche；英文 CNBC / Fool.com / Yahoo / Investing / SeekingAlpha 為機構內容未在地化；24/7 Wall St / TradingKey / Trefis 為英文機構內容未在地化；SpaceX 歷史對照（2026/7 Nasdaq-100 納入 -7%）在繁中媒體仍大量缺席、對照首篇窗口空白
- **切入建議**：今日（12/05 Sat Taipei 上午）即寫「Nasdaq-100 官方公告落地 + ANT Day 11 ATH $121.04 + Day 12 +1% 緩步 + 五券商 range -26% / +24% + SpaceX 2026/7 Nasdaq-100 -7% 歷史對照」繁中深度續篇；12/06–12/10 連續每日 Day 13–17 盤後 recap；12/09–12/11 轉「Nasdaq 完整 reshuffle + Russell inclusion T-2 / T-1 / T-0 雙事件布局週」+ Patreon $5 tier；12/11 當日做「Nasdaq 完整 reshuffle + Russell inclusion 雙公告實況 → 12/14 Russell effective → 12/15 Lock-up 三日對陣」付費專題

### 點子 2：TSMC 11 月營收 12/10 T-5「中信 vs 統一 vs 名師高峰已過 三套情境模擬 + 緯創 / 技嘉 11 月營收 YoY 傳導模型」繁中財經 B2B 深度首篇 🔄

- **痛點來源**：TSMC 11 月營收 12/10 公告 T-5 + 中信投顧估 ~NT$5,690B（≈ US$17.9B）+ 統一投顧估 NT$5,510–5,890B 區間（≈ US$17.3–18.5B）+ 3 大名師「高峰期已過 + 月減一成」反向敘事 downside scenario（NT$528B 下探）+ 10 月 NT$586.9B 為 2026 單月新高 + 美 11/19 新規第 16 個交易日 + savings clause 12/21 到期 T-16 + 中國 2025 年營收占比 9%（vs 2023 年 12% YoY -3pp）+ Nvidia Vera Rubin $20B Q3 anchor 已兌現 + Nvidia Q4 $130B ±3% guidance 已公告 + JPM Q4 est US$538B / 66.5% GM；繁中「中信 vs 統一 vs 名師高峰已過 三套情境模擬 + Q4 top-of-range / mid / 下緣三套對應下游 AI 伺服器供應鏈 YoY 預測 + 緯創 / 技嘉 11 月營收傳導模型 + savings clause 12/21 連動」深度首篇窗口空白
- **目標客群（台灣／亞洲）**：關注 TSMC / 聯發科 / 緯創 / 技嘉的台股 AI 類股投資散戶（估 15,000–40,000 位）+ Claude / OpenAI / Groq inference 成本預期敏感的 solo dev（估 2,000–5,000 位）+ 關注 Nvidia Vera Rubin ramp 的技術分析師（估 500–1,500 位）+ AI SaaS CFO 做模型供應端股價連動追蹤（估 300–800 家）
- **技術複雜度**：2.5/5 — 內容型 + 1 小時預測模型 Excel / Google Sheets：「中信 NT$5,690B 情境 / 統一 NT$5,890B 上緣情境 / 名師 NT$528B 下緣情境 × 緯創 / 技嘉 11 月營收 YoY 彈性傳導」+ Recharts 畫 TSMC 2025 vs 2026 單月營收曲線 + 中信 vs 統一 vs 名師三套 forecast 區間遮罩 + savings clause 12/21 到期標線 + 美 11/19 新規第 N 個交易日倒數 + Beehiiv newsletter funnel
- **預估 MRR**：one-off NT$80K–240K per 深度文；訂閱「每週台灣 AI 供應鏈營收預測週報」NT$400/mo × 300 用戶 ≈ NT$120K MRR；高峰在 12/05–12/10 TSMC 11 月營收公告前 T-5 → T-0 + 12/21 savings clause 到期雙事件窗口
- **競品弱點**：Yahoo 財經為片段式新聞、cnyes 無預測模型、Fnodes / 財訊無供應鏈逐級拆解、Focus Taiwan 僅英文、Tikr 為英文機構內容——「中信 vs 統一 vs 名師高峰已過 三套情境模擬 + 下游 AI 伺服器 YoY 彈性傳導 playbook + savings clause 12/21 連動」為 3 條差異化
- **切入建議**：今日（12/05 Sat Taipei 上午）寫「中信 NT$5,690B 情境 vs 統一 NT$5,890B 上緣情境 vs 名師 NT$528B 下緣情境 × 緯創 / 技嘉 11 月營收 YoY 彈性傳導」；12/06–12/09 加「savings clause 12/21 連動 + 美 11/19 新規第 N 個交易日倒數」；12/10 TSMC 11 月營收公告當日 Live blog 結尾 + Patreon $5 tier 轉付費專題；12/21 savings clause 到期當日複盤

### 點子 3：Cursor → Grok Build 11/30 rebrand + 12/07 @Build 切換 T-2「migration + 相容性 + data residency 盡職調查」繁中 B2B 48h playbook 🆕

- **痛點來源**：SpaceX 於 8/14 以 $60B 全股票收購 Anysphere 後 11/30 Mon 正式完成 rebrand：Cursor 桌面 app 變為 Grok Build 桌面 app、terminal 工具變為 Grok Build companion、Cursor 團隊編入 SpaceXAI + 12/07 Mon 起 Slack / GitHub / Linear / Jira 內 `@Cursor` tag 改為 `@Build`、CLI 與 API 腳本維持相容但 Enterprise 整合需同步改 + 既有 Cursor Pro 用戶訂閱狀態、Composer 系列命名（Composer 2.5 / Composer 3 / Vega）於 rebrand 後未同步官方 release notes + SpaceX / xAI ownership 轉移後 data residency 盡職調查變量升級 + Grok 模型逐步成 Grok Build 預設模型替換 Claude / GPT 系列路徑未明；繁中「Grok Build rebrand FAQ + 12/07 @Build 切換 48h checklist + Enterprise Slack / GitHub / Linear / Jira 整合遷移腳本 + SpaceX / xAI data residency 盡職調查 template」深度首篇空白
- **目標客群（台灣／亞洲）**：既有 Cursor Pro / Business / Enterprise 用戶（估 1,500–4,000 家台灣 / 10,000+ 亞洲）、對 data residency 敏感的 B2B SaaS team（估 300–800 家）、年底前需交付 production AI coding workflow 的台灣外包 team（估 200–500 家）、Composer 3 / Vega 等待派決定 migration 路徑的 solo dev（估 1,000–3,000 位）
- **技術複雜度**：2.5/5——Enterprise Slack / GitHub / Linear / Jira 整合 @Cursor → @Build 切換腳本 + Grok Build Pro 訂閱 FAQ + data residency 盡職調查 template（SpaceX / xAI 所在司法區、資料傳輸路徑、政府資料請求揭露）+ 12/07 前 2 日 48h checklist（備份 Cursor config、記錄 @Cursor 原依賴、API endpoint 相容性測試）+ migration 候選決策樹（Grok Build / Claude Code / Codex CLI / GitHub Copilot MAI Code 2 Flash 四主線對照）
- **預估 MRR**：單案 NT$30K–150K；若轉長期 retainer NT$10K–50K/mo × 10 客戶 = NT$100K–500K MRR；高峰在 12/05–12/15（12/07 切換前 48h + 切換後首週）；工具可考慮 open source + consulting + Enterprise support tier
- **競品弱點**：24/7 Wall St / Yahoo Finance / Nacionale / Vibecoderslife 為英文 / 面向 US 使用者；OpenAI 官方 migration guide 無 Grok Build 內容；社群 X / dev.to / Reddit 多為概念文 / 情緒反應；日本 / 韓國 / 中文圈內容農場翻譯 lag 48–72h；繁中「12/07 @Build 切換 Enterprise 整合腳本 + SpaceX / xAI data residency template」深度首篇窗口空白
- **切入建議**：12/05 Sat 09:00 Taipei 即產出繁中「Grok Build rebrand FAQ + 12/07 @Build 切換 48h checklist + Enterprise Slack / GitHub / Linear / Jira 整合遷移腳本」懶人包 + GitHub repo 範例（MIT license，script 可部署）+ Beehiiv + Threads 短文 + Upwork / Toptal profile + LinkedIn 冷開發 Cursor Enterprise 客戶；12/07 Mon 切換當日 Live blog + 社群 Q&A；12/08–12/14 follow-up「切換後首週常見 bug 排查 + data residency 盡職調查 template」付費專題

### 點子 4：數發部 AI 算力池 320 家 / 266 模型 / 140 片 GPU 擴充「申請 step-by-step + 80 家產品化 case study 抽樣」繁中 solo dev content + 申請代辦 🆕

- **痛點來源**：數發部 2026/9 底 AI 算力池助 320 家業者 / 266 個模型 + AI 應用服務 / 2026 擴充至 140 片 GPU + 80 家資服業者完成 AI 服務產品化 + AI 算力中心認定國家策略性產業 + 送審投資租稅減免評估案 + 2026/10/30 23:59 免費 GPU 算力點數上一梯次截止（下一梯次公告未明）+ 台灣主權 AI 訓練語料庫 2025/12/24 上線（開放國內外 AI 模型開發者申請使用）+ 相較 8 月底「百億 AI 投資方案 10 家 / 2.55 億」直接投資線 32x 服務面；繁中「數發部 AI 算力池申請 step-by-step + 320 家 / 80 家產品化抽樣 case study + 台灣主權 AI 訓練語料庫搭配使用 + 投資租稅減免評估案進度追蹤」深度首篇窗口空白
- **目標客群（台灣／亞洲）**：想試水 AI 推論的台灣 solo dev（估 3,000–8,000 位）、台灣 2–5 人 AI 新創缺 GPU 預算（估 1,000–3,000 家）、台灣中型軟體業 200–500 人想自建內部 AI 工具的 team（估 500–1,500 家）、資服業者需 AI 服務產品化 playbook（估 800–2,000 家）、台灣主權 AI 訓練語料庫使用意願 team（估 200–500 家）
- **技術複雜度**：2/5——內容為主：申請 step-by-step 教學（準備資料、審查週期、使用規範）+ 80 家產品化抽樣 case study（商業模式 / Pricing / 分眾策略）+ 台灣主權 AI 訓練語料庫使用 FAQ + 投資租稅減免評估案進度追蹤表 + 申請代辦服務 package NT$5,000–30,000 / 件
- **預估 MRR**：Beehiiv 繁中電子報 NT$200/mo × 500 訂戶 = NT$100K MRR；申請代辦 NT$5,000–30,000 × 15 件/mo = NT$75K–450K MRR；高階 PDF package NT$1,500 × 30/mo = NT$45K MRR（合計潛在 NT$220K–595K MRR）；高峰在 2027Q1 母子法同步施行週 + 2027 預算執行期
- **競品弱點**：數發部官網為技術公告頁無 solo dev 實作教學；中央社 / 數位時代 / Technews 為新聞報導無申請 step-by-step；台灣 AI 學校偏教育；資服公協會多以研討會形式；繁中 solo dev / 2–5 人新創可執行 playbook 空缺；80 家產品化抽樣 case study + 商業模式拆解完全缺席
- **切入建議**：12/05–12/09 寫「數發部 AI 算力池申請 step-by-step + 320 家 / 80 家產品化抽樣 case study + 台灣主權 AI 訓練語料庫搭配使用」繁中深度首篇作為 lead magnet；12/09–12/16 Beehiiv 訂閱漏斗 + Threads 冷貼；12/16–12/23 搭 AI 基本法一週年推「90 天台灣 AI 合規 + 算力池申請 roadmap」付費 PDF；Q1 2027 搭母子法同步施行週推單案申請代辦服務

## 🧰 工具堆疊更新

- **Claude Fable 5.2 + Mythos 5.2**（11/9 release）：$8/$40 per 1M；Artificial Analysis Coding Agent Index 58.47（max effort）與 Gemini 4 Neon 58.64 實質平手；每任務成本 $15.47 vs Neon $6.86 貴 ~125%；每任務步數 95 vs Neon 177 少 ~46%、時間 53.3 分 vs 30.5 分慢 ~75%；長 context 密集 agent loop 仍以 Fable 5.2 為穩健選擇、預算敏感可切 Neon
- **Gemini 4 Neon**（11/18 GA）：$3/$15 per 1M；12/01 起成 Carbon 漲後 25% off 替代；Artificial Analysis Coding Agent Index 58.64 居首；Vertex AI global endpoint 同價、us / eu regional +10%；跨週 benchmark 定錨點續存
- **Gemini 4 Carbon / Argon**（12/01 翻倍）：$4/$20 per 1M；Argon 已於 Google Antigravity IDE 可用；短期內既有 Carbon production team 本週內評估切 Neon
- **Grok Build（原 Cursor）**（11/30 rebrand + 12/07 @Build 切換 T-2）：Cursor 桌面 app 變為 Grok Build 桌面 app；terminal 工具變為 Grok Build companion；Cursor 團隊編入 SpaceXAI；@Cursor → @Build 12/07 Mon 起生效；data residency 盡職調查變量升級
- **GitHub Copilot 週 12/07 release 預期**（11/16 → 11/23 → 11/30 連三週無官方 changelog）：JetBrains Air + Xcode 已加入；agent 核准規則免 interactive；Fable 5.2 + Gemini 4 Carbon 可試用；連三週無正式 release 下 12/07 本週為 pivot 窗口
- **Google Antigravity 2.0 standalone app**（v2.37.0）：Agent Manager + Automations + multi-agent features 續演；Gemini 4 Argon 已在 IDE 可用；惟 IDE 最近 release 停留 2026/8 後主力轉向 desktop / CLI
- **OpenAI custom ChatKit + Agents SDK**（Agent Builder EOL T+5 Taipei）：唯一官方 migration 路徑；OpenAI docs 明確推薦 "advanced integration"；Agents SDK export 不轉換 workflow graph；ChatKit frontend 保留但 hosted backend 消失；self-hosted 分流 Cloudflare Workers + Lambda 容器 + Lightsail / Render / Fly.io；社群 verified「economically unviable」anecdote 第二週首發
- **Claude Code**（最新文件版本 v2.1.263–266 @ 9 月初）：12 月上旬尚無官方 release；plugins + skills + hot reload 工作流穩定；`/skill-doctor` 排查為 solo dev 日常 troubleshoot 工具
- **Evals 替代堆疊**：Braintrust / Langfuse / Humanloop 擇一；OpenAI Evals API & dashboard 11/30 已 410 Gone；T+5 Taipei migration 需求續強

## ⚡ 今日行動建議

- [ ] **產出繁中「Nasdaq-100 官方公告落地 + ANT Day 11 ATH $121.04 + Day 12 緩步 + 五券商 range -26% / +24% + SpaceX 2026/7 Nasdaq-100 -7% 歷史對照」深度續篇**（Beehiiv + Threads，12/05 Sat 18:00 Taipei 前上線搶 US Fri 盤後 search traffic）；預期成本 Beehiiv $8/mo / 預期產出 $5–20K Q1 2027 content 轉 ETF 教學課程
- [ ] **產出繁中「TSMC 11 月營收 12/10 T-5 中信 ~NT$5,690B / 統一 NT$5,510–5,890B / 名師高峰已過 NT$528B 下探 三套情境模擬」懶人包 + Google Sheets 試算檔**；預期成本 $0 / 預期產出 Beehiiv 訂閱 100–200 人 + NT$400/mo 週報 tier 轉換
- [ ] **產出繁中「Grok Build rebrand FAQ + 12/07 @Build 切換 48h checklist + Enterprise Slack / GitHub / Linear / Jira 整合遷移腳本 + SpaceX / xAI data residency template」懶人包 + GitHub repo**；預期成本 $0 / 預期產出 1–3 案 single-project NT$30K–150K
- [ ] **產出繁中「數發部 AI 算力池申請 step-by-step + 320 家 / 80 家產品化抽樣 case study + 台灣主權 AI 訓練語料庫搭配使用」深度首篇**：預期成本 $0 / 預期產出 Beehiiv 訂閱 200–400 人 + 申請代辦試水 2–5 件
- [ ] **AI 基本法一週年 T-18 繁中深度首篇 draft 續寫**：風險分類 3 大類 20 項子類 + EU AI Act 對照表；預期成本 $0 / 預期產出 Beehiiv 訂閱 100–200 人
- [ ] **TSMC 11 月營收 12/10 T-5 + savings clause 12/21 到期雙事件監控 Day 3**：Linear / Notion dashboard 加入 Day 12 以後 ANT 收盤線 + TSMC 11 月營收 forecast vs actual + savings clause 到期倒數；預期成本 $0

## ⏳ 待觀察

- **ANT Day 13（12/07 US Mon）盤後 Grok Build @Build 切換日雙事件**：Day 11 收 $121.04 ATH、Day 12 緩步；Day 13 Mon 盤若站穩 $120+ 則「IPO 高 + Nasdaq-100 官方公告」雙支撐成形；若回測 $115 以下則 Nasdaq-100 公告 price-in 完成、12/14–12/15 passive 進 vs insider 出對陣進入定價搶跑。
- **12/11 Fri close Nasdaq 完整 reshuffle 全數結果公告 T-6**：ANT 已官方確認納入、但完整公告仍需等 12/11 盤後；若有其他 fast entry 新面孔納入可能稀釋 ANT 的「獨家 Narrative」。
- **TSMC 11 月營收 12/10 T-5**：中信 NT$5,690B / 統一 NT$5,510–5,890B / 名師 NT$528B 下探三套情境；若 ≥NT$570B → Q4 top-of-range；若 <NT$540B → Q4 下緣壓力顯現；名師情境是否兌現為首次驗證點。
- **立法院中小微企業條例 2027Q1 情境固化日當日 → 下週首個排審機會**：若 12/08 Mon 新會期開議仍無排審新聞 → 情境固化續行；若意外排審 → 最後觀察日延長 1 週。
- **Grok Build Composer 3 / Vega 命名 rebrand 後首個 release notes**：11 月底未發布的 Composer 3 / Vega 是否在 rebrand 後更名、重新發布為 Grok Build 原生 release；BYOK bug「by design」口徑是否延續；原 Cursor Composer 2.5 「outdated」抱怨是否被 rebrand 重置。
- **GitHub Copilot 週 12/07 release notes**：11/16 → 11/23 → 11/30 → 12/07（預期）；若連續 4 週無官方 changelog，Copilot 月度節奏可能永久調整為非週更。
- **數發部 AI 算力池下一梯次公告**：2026/10/30 23:59 上一梯次截止；下一梯次公告日未明；若 12 月內公告則 2027Q1 申請潮期可預定；若遞延至 2027Q1 則申請代辦業務窗口後延。
- **OpenAI Agent Builder EOL T+5 → T+10 Taipei**：第二週起始；社群 verified「economically unviable」anecdote 是否擴散成 bill 數字層面實證；US SaaS CFO 要求 self-hosted vs hosted cost 試算需求是否進入 Q1 2027 續約審查週期。
- **量子安全加密 + AI 類股聯動**：Day 11 Reuters 歸因量子加密催化；若 Day 13 Mon 持續聯動，則「quantum + AI」為 2027H1 新型態 cross-sector 配置敘事。
- **HSBC Hold $90 完整初評報告**：僅見 target 數字；完整報告（bear case、ANT revenue forecast）將決定 $90 target 可信度；若下一家券商跟進 Hold / Sell，五券商 range 下緣續擴。
- **ABConvert 林益弘等台灣內容 → 美國 Shopify SaaS 案例**：台灣 solo founder 以 A/B 測試服務 2000+ 用戶 / 70% 美國 / 營收破百萬美元；下一輪媒體盤點是否擴散「技術槓桿 + 美國市場優先」defaults。

[^fast-entry-rule]: Nasdaq-100 於 2026 年起導入的快速納入條款，取代原本只在年度 reconstitution 才能加入新股的慣例：新上市股自上市第 7 個交易日起即進入市值 ranking，若落入前 40 名可於下一次年度 reshuffle 直接納入指數，不必再等下一年度窗口。Anthropic、SpaceX 均循此條款快速入指。

[^savings-clause]: 美國商務部工業與安全局（BIS）於 11/19 新公告的出口管制規則附帶的 30 天過渡條款，期間內既有合約與在運訂單可依原規則繼續執行，給下游客戶與第三國轉口商緩衝、避免合約突襲風險，到 12/21 到期後回歸新規管制清單。

[^spacexai]: SpaceX 於 2026/8/14 以 $60B 全股票收購 Cursor 母公司 Anysphere 後成立的內部 AI 事業部，整合原 Cursor 團隊與 xAI 旗下 Grok 模型線；對外以 SpaceXAI 名義經營 Grok Build 系列開發者工具，11/30 完成品牌切換後成為 xAI 體系在 AI coding IDE 戰場的直接載體。

[^jpm-passive-inflow]: JPMorgan 研究部對新進入主要指數個股所估算的被動型資金流入金額，代表追蹤該指數的 ETF 與 index fund 依權重機械式買入該股的理論規模；通常於納入生效日前後 1–2 個交易日實際轉為市場成交量，是 index inclusion 事件交易策略常用的定量參考。

[^vera-rubin]: Nvidia 繼 Blackwell 之後規劃於 2027 上半年量產的下一代 GPU 架構代號，命名自美國天文學家 Vera Rubin；由 TSMC 先進封裝與下一代製程主導生產，被視為 AI 訓練與推論效能的下一個基準點，台灣下游 AI 伺服器供應鏈（如緯創、技嘉）2027 YoY 預測與此架構的 ramp 時程直接相關。

## 📚 引用來源

1. [CNBC — Anthropic to join Nasdaq-100 Index under fast-entry rules for newly listed companies](https://www.cnbc.com/2026/12/03/anthropic-will-join-the-nasdaq-100-on-dec-21.html) — 2026-12-03
2. [Yahoo Finance — Anthropic stock to join Nasdaq-100 on Dec. 21](https://finance.yahoo.com/markets/article/anthropic-stock-to-join-nasdaq-100-on-dec-21-135413339.html) — 2026-12-03
3. [Fool.com — Anthropic Is Set to Join the Nasdaq-100. Here's What It Means for the Stock](https://www.fool.com/investing/2026/12/04/anthropic-is-set-to-join-the-nasdaq-100-here-s-what-it-means-for-the-stock/) — 2026-12-04
4. [StreetInsider — Anthropic to join Nasdaq-100 Index in December reconstitution](https://www.streetinsider.com/Corporate+News/Anthropic+to+join+Nasdaq-100+Index+in+December+reconstitution/27436574.html) — 2026-12-03
5. [Investing.com — Anthropic (ANT) chart December 3 close 121.04](https://www.investing.com/equities/anthropic-chart) — 2026-12-03
6. [TradingView — ANT Stock Price Chart NASDAQ ATH $123.20](https://www.tradingview.com/symbols/NASDAQ-ANT/) — 2026-12-03
7. [Robinhood — Anthropic (ANT) Stock Price Quote](https://robinhood.com/us/en/stocks/ANT/) — 2026-12-04
8. [IBTimes — Anthropic Gets Fast-Tracked Into The Nasdaq-100 Just Weeks After Its IPO. Elon Musk's SpaceX Got The Same Treatment](https://www.ibtimes.com/anthropic-nasdaq-100-index-fund-purchases-3810521) — 2026-12-03
9. [Yahoo Finance — Cursor Name Is Gone. SpaceX Just Renamed It Grok Build](https://finance.yahoo.com/technology/ai/articles/cursor-name-gone-spacex-just-180245367.html) — 2026-12-01
10. [24/7 Wall St. — The Cursor Name Is Gone. SpaceX Just Renamed It Grok Build](https://247wallst.com/investing/2026/12/01/the-cursor-name-is-gone-spacex-just-renamed-it-grok-build/) — 2026-12-01
11. [DEV Community — Cursor is now Grok Build: the $60B SpaceX deal and what actually changed](https://dev.to/kondasviktor/cursor-is-now-grok-build-the-60b-spacex-deal-and-what-actually-changed-1b7a) — 2026-12
12. [Nacionale — What is Grok Build? It's Cursor's new name](https://www.nacionale.com/en/articles/what-is-grok-build-cursor-renamed-spacex-what-changes-for-users) — 2026-12
13. [Yahoo 奇摩股市 — 台積電11月營收下周出爐！2大分析師最高喊到5890億元 年增逾6成](https://tw.stock.yahoo.com/news/%E5%8F%B0%E7%A9%8D%E9%9B%BB11%E6%9C%88%E7%87%9F%E6%94%B6%E4%B8%8B%E5%91%A8%E5%87%BA%E7%88%90%EF%BC%812%E5%A4%A7%E5%88%86%E6%9E%90%E5%B8%AB%E6%9C%80%E9%AB%98%E5%96%8A%E5%88%B05890%E5%84%84%E5%85%83-%E5%B9%B4%E5%A2%9E%E9%80%BE6%E6%88%90-042356399.html) — 2026-12
14. [Yahoo 奇摩股市 — 台積電11月營收明揭曉！3大名師齊喊「高峰期已過」他估恐月減一成](https://tw.stock.yahoo.com/news/%E5%8F%B0%E7%A9%8D%E9%9B%BB11%E6%9C%88%E7%87%9F%E6%94%B6%E6%98%8E%E6%8F%AD%E6%9B%89%EF%BC%813%E5%A4%A7%E5%90%8D%E5%B8%AB%E9%BD%8A%E5%96%8A%E3%80%8C%E9%AB%98%E5%B3%B0%E6%9C%9F%E5%B7%B2%E9%81%8E%E3%80%8D-%E4%BB%96%E4%BC%B0%E6%81%90%E6%9C%88%E6%B8%9B%E4%B8%80%E6%88%90-043519430.html) — 2026-12
15. [TrendForce — TSMC Lifts 2026 Growth Forecast to 44%, Eyes Record 4Q Revenue of Up to US$54.3B](https://www.trendforce.com/news/2026/10/15/news-tsmc-lifts-2026-growth-forecast-to-44-eyes-record-4q-revenue-of-up-to-us54-3b-up-14-qoq/) — 2026-10-15
16. [GuruFocus — TSMC Stocks Move Lower as November Sales Data Face a $53.3 Billion Quarterly Hurdle](https://www.gurufocus.com/news/9169964/tsmc-stocks-move-lower-as-november-sales-data-face-a-533-billion-quarterly-hurdle) — 2026-12
17. [24/7 Wall St. — TSMC Stock: My Price Target After Its 51% Revenue Growth](https://247wallst.com/investing/2026/12/02/tsmc-stock-my-price-target-after-its-51-revenue-growth/) — 2026-12-02
18. [TSMC — October 2026 Revenue Report](https://pr.tsmc.com/english/news/3349) — 2026-11-10
19. [CNA — 行政院通過中小微企業轉型條例](https://cna.com.tw/news/aipl/202610080165.aspx) — 2026-10-08
20. [經濟日報 — 立院新會期朝野優先法案 PK 政院產經八案鎖定中小微企轉型條例](https://money.udn.com/money/story/7307/9778118) — 2026
21. [iThome — 中小微企業發展條例修正草案](https://www.ithome.com.tw/news/179523) — 2026
22. [udn Money — 數發部擴充 AI 算力池 2026年預計可協助逾300家次業者](https://money.udn.com/money/story/7307/9387010) — 2026
23. [udn — AI 新創獲百億基金助攻 數發部已核定投資10家、帶動民間資金5.7億](https://udn.com/news/story/7240/9813270) — 2026-10
24. [數位時代 — moda ai startup 100billion plan](https://www.bnext.com.tw/article/90239/moda-ai-startup-100billion-plan) — 2026-10
25. [Technews — 百億 AI 基金首年僅投 7,500 萬 5家獲投新創](https://technews.tw/2026/03/07/moda-first-year-results-of-the-ai-startup-initiative) — 2026-03-07
26. [Baker McKenzie — Taiwan AI Basic Act](https://www.bakermckenzie.com/en/insight/publications/2026/01/taiwan-ai-basic-act) — 2026-01
27. [iThome — 數發部 AI 風險分類框架](https://www.ithome.com.tw/news/175467) — 2026
28. [技術新聞 — AI 基本法草案 數發部](https://technews.tw/?p=1374796) — 2026
29. [OpenAI — Custom ChatKit (advanced integration) migration guide](https://developers.openai.com/api/docs/guides/custom-chatkit) — 2026
30. [OpenAI Community — Deprecation notice: Agent Builder](https://community.openai.com/t/deprecation-notice-agent-builder/1382650) — 2026-06 原公告 / 2026-11-29 社群討論
31. [Neowin — OpenAI shuts down Agent Builder today, 14 months after its AgentKit debut](https://www.neowin.net/news/openai-shuts-down-agent-builder-today-14-months-after-its-agentkit-debut/) — 2026-11-30
32. [Google Antigravity — Changelog](https://antigravity.google/docs/changelog/) — 2026
33. [天下雜誌 — 塑膠射出成型AI參數優化 汽修工單20分鐘縮到3分鐘](https://www.cw.com.tw/ai/article/5142083) — 2026
34. [Product Hunt — Best of Product Hunt December 1 2026](https://www.producthunt.com/leaderboard/daily/2026/12/1) — 2026-12-01
35. [Product Hunt — Best of Product Hunt December 4 2026](https://www.producthunt.com/leaderboard/daily/2026/12/4) — 2026-12-04
