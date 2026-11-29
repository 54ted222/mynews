---
title: 每日創業情報 — 2026-11-30
date: 2026-11-30
tags: 創業情報, AI 產業, SaaS, 台灣
summary: 週一 OpenAI Agent Builder / Evals / reusable prompts EOL T-0（US 週一正式下架）+ Anthropic ANT Day 8 雙假後首個完整工作日 + Cyber Monday T-0 全球 SaaS 促銷收尾 + 美新規 11/19 生效台積電暫停對陸先進製程交貨 + 鄧白氏 Q4 台灣企業 AI 動能指數應用擴張但風險管理跌入收縮區間 + 勤業眾信 11/2 企業 AI 治理白皮書 + Claude Fable 5.2 ($8/$40) 11/9 release 居 Artificial Analysis 65 領先 Gemini 4 Carbon 60 + GitHub Copilot 週 11/9 加入 JetBrains Air / Xcode。
keywords: OpenAI Agent Builder shutdown November 30 2026, Agents SDK migration, ChatKit workflow ID, Anthropic ANT Day 8 Monday open, TSMC China 16nm export license halt, 鄧白氏 台灣企業AI動能指數 2026 Q4, 勤業眾信 企業人工智慧治理白皮書, Claude Fable 5.2 Artificial Analysis 65, GitHub Copilot JetBrains Air Xcode, Cyber Monday 2026 SaaS indie hacker deals
---

# 每日創業情報 — 2026-11-30

## 🎯 今日 TL;DR

- **OpenAI Agent Builder / Evals / reusable prompts 今日（11/30 US Mon）正式 EOL T-0**——Agent Builder UI、Evals API & dashboard、v1/prompts 三者同日下架；Agents SDK[^agents-sdk] export「不轉換 workflow graph」、ChatKit[^chatkit] 續存但 hosted workflow ID 的 runtime 支援官方未明確；Taipei 時差優勢窗口（+8h 領先 US Mon 開工）收尾。
- **Anthropic ANT Day 8 Taipei 週一 US Mon**——雙假（Thanksgiving + Black Friday 半日）後首個完整工作日；11/27 Fri 半日收 ~$85.56 vs IPO $83 anchor；12/15 lock-up[^lockup] 303M 股解鎖 T-15、Russell 1000[^russell-1000] 12/14 T-14、Nasdaq 100 12/21 T-21 三重 passive flow 同週收斂。
- **Cyber Monday 11/30 T-0**——全球 SaaS 促銷進入最後 24h；台灣 solo dev 工具堆疊年度 renewal 窗口最後一天；多數 vendor 為 BF-CM 聯動碼，台灣時間 11/30 深夜至 12/1 凌晨為最後 checkout 窗口。
- **美新規 11/19 生效台積電暫停對陸先進製程交貨**——16nm 以下訂單須個別出口許可；中國客戶 Q3 貢獻 ~5% 營收（YoY 由 ~8% 降）；TrendForce 指 AI 訓練算力將更集中於 US CSP，長期推升推論端成本結構。
- **鄧白氏[^dun-bradstreet] 2026 Q4 台灣企業 AI 動能指數**——應用面仍在擴張區間但較 Q3 回落；風險緩解 + 技術完備度兩項同時跌入 <50 收縮區間；11/2 勤業眾信 × 台灣 AI 學校《企業人工智慧治理白皮書》同週補位四大支柱框架。

## 🔄 昨日追蹤

- 🔄 **OpenAI Agent Builder EOL**：昨日 11/29（Sun Taipei）為 T-1；今日 11/30（Mon Taipei = Sun US）進入 T-0 當日。US Mon 開工即正式下架；Taipei +8h 時差使今日傍晚起 US 客戶陸續發現 workflow 404，台灣承接 migration 的最後 handoff 窗口。
- 🔄 **Anthropic ANT 新 anchor**：Day 7（11/27 Fri 半日）收 ~$85.56 vs IPO $83，Day 8 Mon 開盤為雙假後首個完整工作日；12/15 lock-up 303M 股（174M Class A + 129M Class N / 7 月後首個 insider sell window）進入 T-15 倒數。
- 🔄 **Russell 1000 / Nasdaq 100 passive flow 三層倒數**：Russell 1000 12/14 open effective T-14（12/11 Fri close after）、Nasdaq 100 12/21 inclusion T-21；兩者同週與 12/15 lock-up 收斂。
- 🆕 **美新規對台積電的 24-72h 衝擊**：昨日媒體焦點仍在 Agent Builder EOL；今日起 TSMC 中國客戶訂單凍結進入實質執行週，台股供應鏈題材可能發酵。
- ✅ 立法院中小微企業轉型升級條例審議：連續 14 日無新進展；維持觀察。

## 📰 AI 產業動態

| 事件 | 影響 | 機會/威脅 | 來源 |
| ---- | ---- | --------- | ---- |
| 🔄 OpenAI Agent Builder / Evals / reusable prompts **11/30 T-0 正式 EOL** | hosted "Recommended integration" 隨 UI 一同下架；ChatKit advanced integration 為官方唯一指引；Agents SDK export 不轉換 workflow graph；v1/prompts 同日 410 Gone | 🟢 機會：US 客戶最後 24h migration 承接窗口（Taipei +8h 時差）；🔴 威脅：reusable prompt objects 相依的 SaaS 若未切換 chat completions/responses prompts 字串將 runtime 404 | [OpenAI 公告](https://community.openai.com/t/deprecation-notice-agent-builder/1382650)、[Migration guide](https://developers.openai.com/api/docs/guides/agent-builder/migrate-from-agent-builder)、[Migration checklist](https://dev.to/jangwook_kim_e31e7291ad98/openai-agent-builder-and-evals-winddown-migration-checklist-4no7) — 2026-11-29 |
| 🔄 Anthropic ANT Day 8 Taipei 週一（US Mon）雙假後首個完整工作日 | 11/27 半日收 ~$85.56 新 anchor；12/15 lock-up T-15 + Russell 1000 12/14 T-14 + Nasdaq 100 12/21 T-21 三重 passive flow 同週收斂；券商 target range $120–$150（Wedbush $120 / Canaccord $135 / Oppenheimer $150）unchanged | 🟢 機會：Taipei 投顧對 ANT 三重事件繁中深度文首篇空白；🔴 威脅：若 Day 8 收 <$82 將跌破 IPO price 心理關卡 | [Nasdaq ANT 分析](https://www.nasdaq.com/articles/why-anthropic-stock-and-down-today)、[Finimize IPO 分析](https://finimize.com/content/ant-asset-snapshot) — 2026-11-28 |
| 🆕 美新規 11/19 生效 TSMC 暫停對陸 16nm 以下交貨 | 台積電自行判讀 compute threshold 的合規途徑失效；中國設計公司非美國白名單者須個別出口許可；Q3 中國貢獻 ~5% 營收（YoY 由 ~8% 降） | 🟢 機會：TrendForce 指 AI 訓練算力集中 US CSP，台灣 AI 伺服器出貨結構重組；🔴 威脅：短線供應鏈題材壓力，AI 推論端成本結構被動上移 | [Standard 報導](https://www.thestandard.com.hk/innovation/article/349047/TSMC-tightens-China-AI-chip-curbs-as-new-US-rules-close-manufacturing-loophole-sources-say)、[Taipei Times](https://www.taipeitimes.com/News/biz/archives/2026/11/20/2003868041)、[StockTwits](https://stocktwits.com/news-articles/markets/equity/tsmc-samsung-reportedly-suspend-some-chip-deliveries-to-chinese-customers-amid-new-us-export-rules/cNbi7d3R9i6) — 2026-11-19~20 |
| 🆕 鄧白氏 2026 Q4 台灣企業 AI 動能指數：應用擴張但風險緩解 + 技術完備度跌入 <50 收縮區間 | 應用面動能較 Q3 回落；風險管理與技術架構兩項同時收縮；呼應 11/2 勤業眾信 × 台灣 AI 學校《企業 AI 治理白皮書》四大支柱（策略 / 組織 / 風險 / 人才） | 🟢 機會：企業 AI 治理顧問服務需求面首次有數據背書；🔴 威脅：中小企僅 7.4% 導入 AI vs OECD 39%，台灣落差擴大 | [自由財經](https://ec.ltn.com.tw/article/breakingnews/5629707)、[勤業眾信白皮書](https://www.deloitte.com/tw/tc/about/press-room/pr20261102-tt.html) — 2026-11-02~27 |
| 🆕 Cyber Monday 11/30 T-0 全球 SaaS 促銷進入最後 24h | 多數 vendor BF-CM 聯動碼今日午夜前失效；台灣 solo dev 年度工具 renewal 最後窗口（Beehiiv、Framer、1Password、Linear 等常見促銷） | 🟢 機會：年度 renewal cost 20–40% off；🔴 威脅：bill shock 風險（Replit Agent 3 定價爭議 recap），確認 effort-based 用量上限 | [Groupboss 80+ CM 2026 SaaS 促銷](https://groupboss.io/blog/cyber-monday-saas-deals)、[EngageBay 163 筆驗證促銷](https://www.engagebay.com/blog/black-friday-saas-deals-2022/)、[Mailtrap 50 筆 BF 2026](https://mailtrap.io/blog/50-black-friday-software-deals-in-2026) — 2026-11-25~28 |

## 🛠 新興 AI 工具

| 工具 | 類別 | 用途 | 定價 | 差異點 | 採用建議 |
| ---- | ---- | ---- | ---- | ------ | -------- |
| Claude Fable 5.2 🔄（11/9 release） | 基礎模型 | 編碼 + reasoning flagship；Artificial Analysis[^artificial-analysis] 65 max effort vs Gemini 4 Carbon 60 | $8 / $40 per 1M tokens（in/out） | 單 model 在 index 領先 Gemini 4 Carbon 5 pts；但某 agentic benchmark Gemini 53.9% vs Fable 51.4% 領先；Mythos 5.2 同價限 verified org | solo dev 以 Fable 5.2 替換 Opus 5.5 做 default；長 context 密集 agent loop 才用 Mythos 5.2 |
| GitHub Copilot 週 11/9 更新 🆕 | AI 編碼助手 | JetBrains Air / Xcode 加入；agent 核准規則免 interactive；Enterprise Server repo 匯入 Copilot app；VS Code 顯示待 user 的 agent sessions；Fable 5.2 + Gemini 4 Carbon 可試用 | Copilot Pro $10/mo、Pro+ $39/mo | agent 可批次執行、模型試用內建；Xcode 支援補位 iOS solo dev | iOS 獨立開發者可試 Xcode agent；JetBrains Air 偏向 Java/Kotlin 團隊 |
| OpenAI ChatKit 🔄（Agent Builder EOL 後唯一官方 UI 路徑） | Agent UI SDK | Python SDK `stream_agent_response` helper 原生 converter；Advanced integration 續為官方指引；但 hosted workflow ID runtime 支援未明確 | 開源 + API 使用成本 | 唯一與 Agent Builder UX 兼容的官方 migration path | 承接 US 客戶 migration 的台灣 solo dev 首選；需同步驗證 workflow ID 404 行為 |
| Agents SDK（Python / TS）🔄 | Agent 建構框架 | code-first；Agent Builder 內 Code → 選 TS/Python → copy export；不轉換 workflow graph | 開源 + API 成本 | 相對 ChatKit 保留可編程彈性；但 export 後需手動補 tool handler | 熟 TS/Python 的 solo dev 首選；要 porting 到 self-host 走這條 |
| Vercel v0 🔄（2026 roadmap） | AI web 建構器 | 全棧 Next.js sandbox（API routes、server actions、DB）；model included；部署即 Vercel 基建 | $20–$200/mo team | 從 component gen 進化到 end-to-end agentic workflow | 做 solo SaaS MVP 可用，但 pricing vs Lovable / Bolt 須逐案比對 |
| Lovable 🔄（6/1 subagents + TanStack Start default） | AI 全棧建構器 | subagents 平行 research；新案預設 TanStack Start；舊案 React + Vite | $25/mo Pro | subagent 平行加速；TanStack Start 偏向 2026 React 社群主流 | 想試 TanStack Start 的 solo dev 首選；舊案需手動 upgrade |

## 💡 SaaS 點子

### 點子 1：OpenAI Agent Builder EOL T-0 最後 24h handoff · 繁中 playbook + handoff 腳本 🔄

- **痛點來源**：OpenAI Agent Builder T-0（11/30 US Mon）+ ChatKit advanced integration 續為官方唯一指引 + hosted workflow ID runtime 支援未明確 + Agents SDK export 不轉換 workflow graph + v1/prompts 同日 410 Gone + Evals API & dashboard 同日下架；Taipei 時差優勢窗口（+8h 領先 US Mon 開工 → 傍晚起 US 客戶陸續 404）；但繁中「T-0 24h 內 handoff 腳本 + hosted ID 回退策略 + Evals migration 到 Braintrust / Langfuse / Humanloop + v1/prompts 到 chat completions prompts 字串遷移」繁中 B2B 深度首篇空白
- **目標客群（台灣／亞洲）**：台灣 solo dev 承接 US 客戶 ChatKit 嵌入 migration（估 200–500 家 US 客戶 / 單案 \$2,000–20,000）、年底前需交付 production agent workflow 的 US SaaS team（估 200–500 家 / 單案 \$3,000–15,000）、依賴 OpenAI Evals dashboard 做 regression 的 team 緊急 fallback（估 300–800 家 / 單案 \$1,500–8,000）
- **技術複雜度**：3/5——Agents SDK scaffold 實跑 + ChatKit Python SDK + `stream_agent_response` helper 範例 code + hosted workflow ID 404 回退腳本 + v1/prompts 到 chat completions prompts 字串 migration 教學 + Evals 到 Braintrust / Langfuse / Humanloop migration checklist + 時差 handoff 工作流（Taipei 週一 09:00–23:00 → US Mon 20:00 – 10:00 handoff）
- **預估 MRR**：單案 \$2,000–20,000；若轉長期 retainer \$500–2,000/mo × 10 客戶 = \$5,000–20,000 MRR（估算、短週期視 T+1 殘留需求）
- **競品弱點**：OpenAI 官方 migration guide 僅英文；dev.to / medium 多為概念文；AI 資訊農場無實跑 code；日本 classmethod 有介紹但非 playbook；中文媒體截至今日未出現 T-0 當日 handoff 腳本
- **切入建議**：T-0 當日即產出繁中「T-0 24h 內 handoff 腳本」懶人包（Beehiiv newsletter + Threads 短文）+ 上 Upwork / Toptal profile + LinkedIn 冷開發 ChatKit Enterprise 客戶 + Fiverr Business gig $500–2,000 entry package；收 5 案即轉 \$5K+ retainer 方案

### 點子 2：台灣企業 AI 治理白皮書實作版 · 風險緩解 + 技術完備度雙收縮 playbook 🆕

- **痛點來源**：鄧白氏 2026 Q4 台灣企業 AI 動能指數應用擴張但風險緩解與技術完備度兩項 <50 收縮區間 + 11/2 勤業眾信 × 台灣 AI 學校《企業人工智慧治理白皮書》四大支柱（策略 / 組織 / 風險 / 人才）+ 經濟部中小企業白皮書：中小企僅 7.4% 導入 AI vs OECD 39% + 1 月《人工智慧基本法》已施行數發部負責共通原則與風險框架；但繁中「治理白皮書 → 落地 checklist / 範本 / SOP + 風險登記簿範本 + 模型資料 inventory 範本 + Audit log 架構 + 跨部會法規對照」中小企可執行 playbook 空白
- **目標客群（台灣／亞洲）**：台灣中型製造業（200–500 人 / 估 2,000–5,000 家）、金融業導入 AI 的中台辦公室（估 100–300 家）、醫療器材廠已上 AI/ML 工廠（估 200–500 家）、2–3 人 SaaS 需對 EU AI Act 高風險客戶出具文件（估 300–800 家）
- **技術複雜度**：2/5——內容為主：風險登記簿範本（csv / notion）+ 模型 inventory schema（SQL）+ Audit log 架構圖 + GDPR / EU AI Act / 人工智慧基本法對照表 + 治理 RACI 範本 + 四大支柱 90 天 roadmap 範例
- **預估 MRR**：Beehiiv 繁中電子報 \$8/mo × 500 訂戶 = \$4,000 MRR；高階 PDF package \$299 × 20/mo = \$6,000 MRR；顧問 session \$500/hr × 10h/mo = \$5,000 MRR（合計潛在 \$15K MRR）
- **競品弱點**：勤業眾信白皮書為概念框架非落地 checklist；台灣 AI 學校偏教育；國科會偏研究；中文顧問市場多以大型企業為主，中小企 playbook 空缺；多數中小企 CFO 看不懂原版白皮書
- **切入建議**：以「90 天 AI 治理 checklist」為 lead magnet 做 Beehiiv 訂閱漏斗 + LinkedIn 中小企業主冷貼 + 經濟部中小企業數位轉型輔導顧問交叉推薦；Q1 2027 搭 TAIEX 上市櫃公司永續報告書（含 AI 治理章節）需求年末拉貨

### 點子 3：Claude Fable 5.2 vs Gemini 4 Carbon 繁中 benchmark + 代跑服務 🆕

- **痛點來源**：Claude Fable 5.2 11/9 release $8/$40 per 1M + Artificial Analysis 65 vs Gemini 4 Carbon 60（Fable 領先 5 pts）+ 某 agentic benchmark Gemini 53.9% vs Fable 51.4%（Gemini 領先 2.5 pts）互有勝負 + GitHub Copilot 週 11/9 兩者同時開放試用 + 繁中「單機通用 benchmark 不準，必須跑客戶自己工作流」教學稀缺；台灣 2–5 人 SaaS team 無資源跑完整 eval loop
- **目標客群（台灣／亞洲）**：台灣月 LLM 成本 \$500–5,000 的 2–5 人 SaaS team（估 1,500–3,500 家）、CTO 要在年底決定 2027 主模型的 team（估 500–1,500 家）、中台辦公室要出具 vendor comparison 的金融業 AI 團隊（估 100–300 家）、需 Copilot Pro 選單中挑一的 solo dev（估 1,000–3,000 位）
- **技術複雜度**：3/5——benchmark harness code（Python / TS）+ 10 個繁中 task scenario（客服回覆、法遵檢索、程式 refactor 等）+ cost / latency / accuracy 三維雷達圖 + 單次 \$299–999 代跑 report + webhook 自動 sync Langfuse / Braintrust dashboard
- **預估 MRR**：代跑單案 \$299–999 × 20/mo = \$6,000–20,000；\$200/mo 月訂閱（含新 model release 自動 rebench）× 30 = \$6,000 MRR；培訓 workshop \$1,500 × 2/mo = \$3,000 MRR
- **競品弱點**：Artificial Analysis 偏英文通用 task；Braintrust / Langfuse 偏基建非顧問；中文 AI 媒體只做 marketing copy；勤業眾信顧問單價太高不適合 solo SaaS
- **切入建議**：以 Fable 5.2 vs Gemini 4 Carbon 繁中 benchmark report 為 lead magnet（Beehiiv + Threads）+ Upwork profile 包裝為「bilingual LLM benchmark specialist」+ Copilot Pro / Pro+ 用戶訂閱轉換 affiliate；年底決策窗口（11/30–12/15）為黃金 2 週

## 🧰 工具堆疊更新

- **Claude Fable 5.2**（11/9）：$8/$40 per 1M；Artificial Analysis 65；可直接替換 Opus 5.5 default；長 agent loop 密集場景評估 Mythos 5.2（verified org only）
- **GitHub Copilot**（週 11/9）：JetBrains Air + Xcode 加入；agent 核准規則免 interactive；Enterprise Server repo 可匯入 Copilot app；VS Code 顯示待 user 的 agent sessions
- **ChatKit + Agents SDK**（11/30 EOL 後）：唯一官方 migration 路徑；Agents SDK export 不轉換 workflow graph，需手動補 tool handler；ChatKit 續存但 hosted workflow ID runtime 支援未明確
- **Evals 替代堆疊**：Braintrust / Langfuse / Humanloop 擇一；今日起 OpenAI Evals API 與 dashboard 410 Gone
- **Cyber Monday 年度 renewal 窗口 T-0**：Beehiiv、Framer、1Password、Linear、Mailtrap 等常見 BF-CM 聯動碼今日午夜前失效

## ⚡ 今日行動建議

- [ ] **產出繁中「OpenAI Agent Builder T-0 24h handoff 腳本」懶人包**（Beehiiv + Threads 短文），今日 18:00 前上線搶 US 客戶傍晚 404 搜尋流量；單日目標 50–100 訂閱 +3–5 USD cold outbound lead（預期成本：Beehiiv $8/mo + Threads $0 / 預期產出：Q1 2027 合計 \$5,000–20,000 案源）
- [ ] **年度工具堆疊 Cyber Monday renewal checkout**（今日 23:59 前）：Beehiiv / Framer / 1Password / Linear / Mailtrap 確認 BF-CM 聯動碼；Replit Agent 3 / Cursor 用量上限設定（避免 bill shock）；預期年度節省 \$300–1,500
- [ ] **Claude Fable 5.2 vs Gemini 4 Carbon 繁中 benchmark MVP**：挑 3 個繁中 task scenario（客服回覆、法遵檢索、程式 refactor）跑一次 head-to-head report 作 lead magnet；預期成本 \$30–80 API；產出為點子 3 之起點
- [ ] **TSMC 中國新規 24-72h 衝擊追蹤**：台股 AI 伺服器供應鏈題材若 Day 8 開盤放量須納明日 brief；建立 ANT Day 8 + TSMC 新規 + 12/15 lock-up 三線同週監控 dashboard（Notion 或 Linear）
- [ ] **《企業 AI 治理白皮書》checklist 範本雛形**：風險登記簿 csv + 模型 inventory schema + 四大支柱 90 天 roadmap；以 Notion template 公開版 lead magnet 吸流量，為點子 2 鋪底

## ⏳ 待觀察

- **ANT Day 8 開盤走勢**：雙假後首個完整工作日，若收 <$82 跌破 IPO price 心理關卡將引發 12/15 lock-up 前情緒面壓力；若穩在 $85–90 則 Russell 1000 + Nasdaq 100 passive flow 預期進場。
- **美新規對 TSMC 11/30 週收入指引影響**：11/19 生效後首個完整交易週；台積電法說指引若下修 Q4/Q1 2027 中國貢獻，供應鏈題材分化。
- **OpenAI hosted workflow ID 下架行為**：11/30 US 傍晚起 workflow 404 開始實測；若 ChatKit runtime 仍能解析既有 ID 將降低 migration 緊迫性；反之承接案件量將暴增。
- **立法院中小微企業轉型升級發展條例審議**：連續 14 日無媒體進展；若 12 月首週仍無排審新聞，年底難通過，相關 8 年千億政策與擴大研發投資抵減須延後。
- **數發部百億 AI 新創基金 Q4 核定進度**：首年僅 7,500 萬（<0.1%）；若 12 月底前無追加核定將面臨預算執行率壓力。
- **GitHub Copilot 週 11/23 / 11/30 release notes**：連續兩週未見官方 changelog；Fable 5.2 / Gemini 4 Carbon 試用數據是否公開。

[^agents-sdk]: OpenAI 的 code-first agent 建構框架，支援 Python 與 TypeScript，取代圖形化 Agent Builder。可從 Agent Builder UI 匯出成 SDK 專案，但官方明言不轉換 workflow graph，開發者得手動補 tool handler 與流程控制；migration 後專案改以純程式碼管理，部署時脫離 OpenAI hosted 執行環境。

[^chatkit]: OpenAI 於 2025 年推出的對話式 UI SDK，提供可嵌入網站或產品的 agent 聊天介面元件。Agent Builder 下架後，ChatKit 搭配 Advanced Integration 成為官方唯一指引的 agent UI 路徑，核心為 Python/TS SDK 的 `stream_agent_response` helper，但原本綁定 hosted workflow ID 的執行行為未明說。

[^lockup]: IPO 新股的禁售期，通常為上市後 90 至 180 天，期間內部人與早期投資人不得賣股，是為避免 IPO 後大量賣壓打壞價格。Anthropic (ANT) 的首個 lock-up 於 12/15 到期，涉及 303M 股解鎖，包含 7 月後首個 insider sell window，常伴隨短線股價波動。

[^russell-1000]: 由 FTSE Russell 編製、涵蓋美股市值前 1,000 大公司的大型股指數，被大量指數型基金 (ETF) 追蹤。獲納入 (inclusion) 的標的，被動型基金須按權重買入，造成一次性被動買盤 (passive flow)，是 IPO 後首次主要股價事件之一，影響力與 Nasdaq 100 inclusion 相當。

[^artificial-analysis]: 獨立 LLM 綜合評比平台，以推論速度、價格、Intelligence Index 等維度為各家主流模型打分。其 Intelligence Index 已成為業界比較 Claude、Gemini、GPT 等旗艦模型表現的常見參考分數，但採通用任務，不代表特定工作流下的實測表現，仍建議以自家 scenario 驗證。

[^dun-bradstreet]: 鄧白氏 (Dun & Bradstreet) 為美國百年商業資料與信用評等公司，全球編制 DUNS 企業識別碼。台灣分公司每季發布「企業 AI 動能指數」，涵蓋應用擴展、投資意願、風險緩解、技術完備度四構面，50 為榮枯分水嶺，是目前台灣少數有系列數據的企業 AI 導入指標。

## 📚 引用來源

1. [OpenAI Community: Deprecation notice Agent Builder](https://community.openai.com/t/deprecation-notice-agent-builder/1382650) — 2026-06-03 原公告 / 2026-11-29 社群討論
2. [OpenAI: Migrate from Agent Builder](https://developers.openai.com/api/docs/guides/agent-builder/migrate-from-agent-builder) — 2026-11
3. [DEV Community: OpenAI Agent Builder and Evals winddown migration checklist](https://dev.to/jangwook_kim_e31e7291ad98/openai-agent-builder-and-evals-winddown-migration-checklist-4no7) — 2026-11
4. [AgenticWire: Migrate from OpenAI Agent Builder SDK vs Workspace (Nov 30 deadline)](https://www.agenticwire.news/article/openai-agent-builder-migration-sdk-workspace) — 2026-11
5. [ecorpit: OpenAI shuts Agent Builder Evals and reusable prompts on 30 November 2026](https://ecorpit.com/openai-agent-builder-evals-prompts-shutdown-november-2026/) — 2026-11
6. [Nasdaq: Why Anthropic Stock Is Up (and Down) Today](https://www.nasdaq.com/articles/why-anthropic-stock-and-down-today) — 2026-11-19
7. [Finimize: Anthropic IPO Debut AI Growth Story](https://finimize.com/content/ant-asset-snapshot) — 2026-11-28
8. [Leverage Shares: Anthropic Lock-up Analysis](https://leverageshares.com/us/insights/anthropic-lock-up/) — 2026-11
9. [The Standard: TSMC tightens China AI chip curbs](https://www.thestandard.com.hk/innovation/article/349047/TSMC-tightens-China-AI-chip-curbs-as-new-US-rules-close-manufacturing-loophole-sources-say) — 2026-11-19
10. [Taipei Times: US rules impact TSMC China operations](https://www.taipeitimes.com/News/biz/archives/2026/11/20/2003868041) — 2026-11-20
11. [StockTwits: TSMC Samsung Reportedly Suspend Some Chip Deliveries To Chinese Customers](https://stocktwits.com/news-articles/markets/equity/tsmc-samsung-reportedly-suspend-some-chip-deliveries-to-chinese-customers-amid-new-us-export-rules/cNbi7d3R9i6) — 2026-11-19
12. [自由財經: 台灣企業AI應用加速、風險管理卻亮警訊](https://ec.ltn.com.tw/article/breakingnews/5629707) — 2026-11
13. [Deloitte 勤業眾信: 企業人工智慧治理白皮書](https://www.deloitte.com/tw/tc/about/press-room/pr20261102-tt.html) — 2026-11-02
14. [UDN: 經部產發署輔導逾9000家企業導入AI](https://udn.com/news/story/7238/9439018) — 2026-11
15. [數發部 林宜敬: 從硬體強國挺進主權AI新局](https://www.businesstoday.com.tw/article/category/183015/post/202611040075/) — 2026-11-04
16. [LetsDataScience: Anthropic releases Claude Fable 5.2 and Mythos 5.2](https://letsdatascience.com/news/anthropic-releases-claude-fable-52-and-mythos-52-models-06ebb34e) — 2026-11-09
17. [9to5Mac: Anthropic upgrades Claude with new Fable 5.2 model](https://9to5mac.com/2026/11/09/anthropic-upgrades-claude-with-new-fable-5-2-model-details-here/) — 2026-11-09
18. [GitHub Blog: Copilot weekly releases November 9](https://github.blog/changelog/2026-11-16-github-copilot-weekly-releases-november-9) — 2026-11-16
19. [GitHub Blog: Copilot weekly releases November 2](https://github.blog/changelog/2026-11-06-github-copilot-weekly-releases-november-2) — 2026-11-06
20. [Groupboss: 80+ Cyber Monday SaaS Deals 2026](https://groupboss.io/blog/cyber-monday-saas-deals) — 2026-11
21. [Mailtrap: 50 Black Friday Software Deals 2026](https://mailtrap.io/blog/50-black-friday-software-deals-in-2026) — 2026-11
22. [Vercel Blog: Introducing the new v0](https://vercel.com/blog/introducing-the-new-v0) — 2026
23. [HostAdvice: Lovable vs Bolt vs v0 2026](https://hostadvice.com/ai-app-builders/lovable-vs-bolt-vs-vervel-v0/) — 2026
24. [CNA: 政院提修法投入千億助中小微企業升級](https://cna.com.tw/news/aipl/202610080165.aspx) — 2026-10-08
25. [Shareuhack: Product Hunt Weekly 2026-11-12](https://www.shareuhack.com/en/posts/product-hunt-weekly-2026-11-12) — 2026-11-12
