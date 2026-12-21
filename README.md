# Leo Lee (李品憲)

**數位行銷顧問 × AI 應用與商業模式規劃**  
*Taipei / Taoyuan, Taiwan*

> 「把行銷問題看清楚，把商業模式與 AI 應用一步步做出來。」  
> 背景橫跨輔仁大學商管與元智大學機械工程。比起誇大的口號，我更在意定位是否清楚、數據是否確實、AI 能不能真正省下時間，以及產品本身能不能形成可持續的商業循環。

[![GENSHU](https://img.shields.io/badge/Main%20Project-genshu.app-3A6D66?style=flat-square)](https://www.genshu.app/)
[![Aidea:Med](https://img.shields.io/badge/Healthcare%20SEO-aideamed.com-E62733?style=flat-square)](https://www.aideamed.com/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-leo--lee-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/leo-lee-5472699b/)
[![Email](https://img.shields.io/badge/Email-orzjzt%40gmail.com-555555?style=flat-square&logo=gmail)](mailto:orzjzt@gmail.com)

---

## 主要專案網站｜[GENSHU · 玄樞](https://www.genshu.app/)

**[https://www.genshu.app/](https://www.genshu.app/)** ｜ [GitHub Repo (`AioliaKnight/GENSHU`)](https://github.com/AioliaKnight/GENSHU) ｜ `695+ commits`

> **「一陽一陰謂之道，去繁存真謂之樞。」**  
> *在喧囂的日常裡，留一面真正懂你的安靜明鏡。* — The Human Operating Manual

`GEN` 代表出生原點與新世代（Generation），`SHU` 音同「書」（百科參考）而字落「樞」（整合中樞）。這是我投入最深的長期專案，從**品牌定位、內容行銷、AI 應用邊界、商業模式設計到全端開發**皆獨立規劃與持續迭代：

- **市場觀察與品牌定位**：市面上的命理內容常過於晦澀、宿命，或只挑好聽的話說，較難建立長期的理性信任。因此刻意不把它定位成算命網站，而是「自我覺察與人生參照工具」——輸入一次生辰，以較客觀的方式對照東西方十種系統（東方偏重外在時機與環境節奏，西方偏重內在性格與情緒變化），優點與盲點皆誠實呈現。
- **視覺與內容行銷（SEO / GEO）**：視覺採低飽和的宋代汝窯青瓷（`#3A6D66`）與侘寂留白，讓閱讀體驗保持平靜。站內整理 **108 份古典參考資料**與 **160 條術語百科**（⌘K 速查）、雙軌閱讀視角（白話生活敘事／結構資料），並拆分獨立塔羅學習子站 `/tarot-app`（78 張靜態牌典頁與測驗學院）；技術端透過統一的 SEO/GEO 架構，將頁面同步至 `sitemap.xml`、`/llms.txt` 與 `/llms-full.txt`，搭配三靈獸陪伴打卡培養自然回訪。
- **AI 應用的務實邊界**：曆法換算與排盤若交給生成式 AI 自由生成，容易出現幻覺誤差與持續的 Token 成本。因此底層計算完全採用純確定性程式與天文星曆（零 AI 猜測），同時保留 `/api/mcp` 結構化輸出介面，讓需要延伸討論的使用者能帶著準確資料與 AI 工具安全協作。
- **商業模式設計**：以免費層降低體驗門檻並累積自然流量，逐步規劃四條延伸方向：**進階訂閱**（深度內容與報告）、**認證顧問媒合**（真人一對一諮詢）、**工具導流實體選物**（水晶／命名冊／典藏印製）與**品牌聯名合作**。
- **技術與隱私架構**：Next.js 16（App Router / Turbopack）、React 19、TypeScript 5.8（strict）、Tailwind CSS v4、Framer Motion 15、Recharts 3、Three.js、Supabase（Auth / PostgreSQL / RLS），預設本機 `IndexedDB + localStorage` 雙軌離線儲存並支援永久刪除帳號合規 API。

---

## 其他公開專案與實作｜Selected Public Projects

| 專案 / 網站 | 定位與重點內容 | 技術與方法 | 連結 |
| :--- | :--- | :--- | :--- |
| **[Aidea:Med 醫療行銷顧問](https://www.aideamed.com/)** | 醫療行銷顧問商業官網與 SEO 內容矩陣（37 個索引頁面、**25 篇 SEO 專欄＋1 篇專題新聞**，涵蓋牙醫行銷、醫療廣告法規合規、Meta AI 廣告與病患決策旅程） | Next.js · PWA · Technical SEO · GA4 · 多搜尋引擎驗證 | [aideamed.com](https://www.aideamed.com/) |
| **[阿福醫師 drfuku](https://github.com/AioliaKnight/drfuku)** | 大腸直腸外科專科醫師品牌與 SEO 內容站（21 篇型別安全衛教文章管線、JSON-LD 結構化資料、動態 OG 圖、PWA 與手機端預約動線） | Next.js 16 · React 19 · Velite MDX · Zod · Tailwind v4 | [drfuku.com](https://drfuku.com/) |
| **[FixMaster 維修大師](https://github.com/AioliaKnight/FixMaster)** | 在地 Apple IRP 認證維修轉換型官網（互動式維修估價器、評價信任模組、Local SEO 與轉換追蹤） | Next.js 16 · React 19 · Tailwind v4 · Framer Motion | [fix-master.vercel.app](https://fix-master.vercel.app/) |
| **[TopBana AI](https://github.com/AioliaKnight/banana_test)** | 多模態 AI 影像分析原型（串接 `/api/analyze` 辨識流程與前端 Canvas 結果圖合成） | Next.js · Google Cloud Vision · Gemini API · Canvas | [Live Demo](https://banana-test-two.vercel.app/) |
| **[ExoYouth](https://github.com/AioliaKnight/exoyouth_241104)** | 外泌體保養品品牌官網暨內建 CMS 管理後台（產品／圖庫／富文本編輯器與頁面內容管理、關鍵渲染路徑優化） | React 18 · Vite · TypeScript · Zustand · TanStack Query | [GitHub Pages](https://aioliaknight.github.io/exoyouth_241104/) |
| **[心⁺牙醫聯盟](https://github.com/AioliaKnight/citta-plus-dental)** | 全齡口腔照護品牌官網（分齡需求導覽與自費療程諮詢架構） | Next.js · TypeScript · Tailwind CSS | [Live Demo](https://citta-plus-dental.vercel.app/) |

---

## 內部與本機練習專案｜Private & Local Work

- **AideaMed CRM（私有）**：牙醫行銷顧問團隊使用的 B2B 客戶關係管理原型（Next.js 14 · Prisma 6 · PostgreSQL · Radix UI · Zod），整理診所資料、服務模板、報價轉合約與活動紀錄流程。
- **ServerlessWP（私有）**：基於開源 ServerlessWP（PHP 8.3 · WordPress 6.8 · Vercel Serverless）之無伺服器內容站部署測試。
- **Binance Quantitative Trading Engine v2.0（本機 Python 練習）**：將分散腳本整併為單一守護進程（Unified Daemon），練習保證金率、曝險、槓桿與每日回撤熔斷及動態移動止盈規則。

---

## 關注領域｜Focus Areas

- **行銷與內容策略**：品牌定位、全漏斗轉換動線、SEO / GEO（`sitemap.xml` / `/llms.txt` / JSON-LD）、私域社群經營、醫療廣告法規合規
- **商業模式顧問**：需求診斷、Freemium 分層規劃、顧問媒合與工具導流變現、數據追蹤（GA4 / GTM / CAPI / UTM）
- **AI 應用與產品實作**：確定性系統與生成式 AI 協作邊界（`/api/mcp`）、LLM 與影像生成工作流、Next.js / React / TypeScript / Supabase / Prisma

---

*歡迎針對行銷策略、AI 應用落地或商業模式規劃交流： [genshu.app](https://www.genshu.app/) · [orzjzt@gmail.com](mailto:orzjzt@gmail.com)*
