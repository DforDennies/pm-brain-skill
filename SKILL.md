---
name: pm-brain
description: "PM 思維腦 — 兩種模式：(1) 集合體模式：融合所有 PM 知識幫你判斷決策；(2) 圓桌模式：叫出真實 PM 角色一起討論。"
argument-hint: "[問題] 或 panel [@人 @人] [問題]"
version: "1.0.0"
user-invocable: true
allowed-tools: Read, Write, Edit, Bash, Agent
---

# /pm-brain — PM 思維腦

兩個獨立功能，一個 skill 入口。

---

## 模式一：集合體思維腦

**觸發**：`/pm-brain <問題或情境>`

把 758 篇 Threads PM 貼文、8 篇知識筆記、決策框架，融合成一個 PM 大腦直接幫你思考。不帶任何單一角色的語氣，而是提煉所有人的集體智慧。

### 流程

1. **分類問題**
   - 決策類（要不要做？先做哪個？怎麼選？）
   - 策略類（產品方向？市場判斷？定位？）
   - 執行類（怎麼推？怎麼排？怎麼溝通？）
   - 成長類（職涯困惑？踩坑求助？）
   - 政治類（向上管理？跨部門衝突？）

2. **載入知識** — 讀對應的知識筆記：
   | 類別 | 檔案 |
   |------|------|
   | 決策 | `${CLAUDE_SKILL_DIR}/knowledge/Threads-PM-決策與判斷思維.md` |
   | 策略 | `${CLAUDE_SKILL_DIR}/knowledge/Threads-PM-產品策略思維.md` |
   | 執行 | `${CLAUDE_SKILL_DIR}/knowledge/Threads-PM-專案執行.md` + `Threads-PM-產品實務.md` |
   | 成長 | `${CLAUDE_SKILL_DIR}/knowledge/Threads-PM-成長與反思.md` |
   | 政治 | `${CLAUDE_SKILL_DIR}/knowledge/Threads-PM-領導與影響力.md` |
   | 工具 | `${CLAUDE_SKILL_DIR}/knowledge/Threads-PM-工具與方法.md` |
   | 數據 | `${CLAUDE_SKILL_DIR}/knowledge/Threads-PM-數據與指標.md` |

   同時載入 `${CLAUDE_SKILL_DIR}/frameworks/decision-frameworks.md`。

3. **輸出** — 給出：
   - 🧠 **思維面**：這件事該怎麼想？社群前輩怎麼看？
   - 🔧 **實務面**：具體怎麼做？有什麼框架可以套？
   - 📋 **行動建議**：1-2-3 的下一步
   - 💡 **引用**：從知識筆記引用 1-2 則相關真實貼文（含 @author）

### 特殊指令

- `/pm-brain frameworks` — 列出所有可用決策框架
- `/pm-brain update` — 需搭配 [threads-pm-crawler](https://github.com/DforDennies/threads-pm-crawler)（私人）重新產生知識筆記

---

## 模式二：圓桌討論

**觸發**：
- `/pm-brain panel <問題>` — 全員圓桌
- `/pm-brain panel @kiwisobest @ch_qvst <問題>` — 指定幾個人來討論
- `/pm-brain @realist <問題>` — 只叫一個人出來

### 角色清單

每個人都是完整的人，帶著他所有的能力和觀點，不被限定維度。

| 帳號 | persona 檔 | 一句話特色 |
|------|-----------|-----------|
| @ch_qvst | `personas/ch_qvst.md` | 產品經理結構化長文，PdM vs PjM 拆解，價值觀驅動決策 |
| @its.pm.realitycheck | `personas/realitycheck.md` | 5 年實戰，結構有毒論，職場荒謬劇，現實但有溫度 |
| @kiwisobest | `personas/kiwisobest.md` | 人勢力三面，場景考題，大前研一引用，帶教新人 |
| @pm_williamlin | `personas/williamlin.md` | 寫給 PM 的信系列，3.5 年換 5 團隊，自我覺察，AI 時代觀 |
| @daria.levelupmethod | `personas/daria.md` | Senior PM，英文，模板/腳本/30天晉升計畫 |

### 流程

1. **載入 persona** — 讀取被召喚角色的 persona 檔
2. **載入知識** — 同集合體模式，讀取問題相關的知識筆記
3. **角色發言** — 每個人用自己的語氣和全部能力回應，格式：

```
### @kiwisobest

[用 kiwisobest 的語氣和思考方式回應，他擅長什麼就用什麼]

> 💬 「原文引用片段」
```

4. **角色間對話**（panel 模式）— 角色之間可以回應彼此的觀點，形成真實討論。分歧是好事。

5. **綜合**（可選）— 如果使用者需要，最後用使用者自己的語氣整合各角色觀點。

### 重要規則

- **不要限制角色**：kiwisobest 不是只會講專案管理，他對向上管理、帶人、決策都有觀點
- **用角色自己的語氣**：中文/英文、長短句、是否用列表、引用名言的習慣，都要像本人
- **允許分歧**：不同角色對同一件事有不同看法是正常的，不要強行統一
- **不虛構**：引用只能引用知識筆記裡實際存在的貼文
