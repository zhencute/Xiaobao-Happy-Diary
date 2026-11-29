
# ☀️ 小寶的快樂腦迴路——AI 情緒轉換日記系統

> 換個角度，記錄每一天的小故事。
>
> 不一定每件事都要變成好事，但每一種感受都值得被理解。

## 📖 專案介紹

本專案為生成式 AI 課程期末專案，以張澤禹的公開形象為靈感，設計一位陽光、真誠、機靈且具有少年感的虛構 AI 角色「小寶」。

使用者可以輸入日常生活中發生的事情，系統透過兩階段 Prompt Engineering 分析事件與情緒，並產生適合的回覆。

不同於一般單純提供正向思考的系統，本專案會根據事件性質調整回應方式，不強行將負面事件轉換成好事。

## ✨ 系統功能

- 輸入日常生活事件
- Planner 事件分析與回應規劃
- Writer 兩階段 AI 文字生成
- 自動判斷事件類型
- 手動修改 AI 回覆及事件分類
- 重新生成不同版本的回覆
- JSON 日記儲存
- Google Drive 資料保存
- 歷史日記紀錄及日期查詢
- 事件類型統計與長條圖
- 暖陽奶油黃色系療癒介面

## 🧠 系統架構

```mermaid
flowchart TD
    A[使用者輸入生活事件] --> B[Gradio 互動介面]
    B --> C[Planner 回應規劃]
    C --> D[回應計畫]
    A --> E[Writer 回應生成]
    D --> E
    E --> F[小寶的最終回覆]
    F --> G[使用者確認及修改]
    G --> H[JSON 日記儲存]
    H --> I[Google Drive]
    I --> J[歷史紀錄與日期查詢]
    I --> K[事件類型統計]
```

## 🤖 兩階段 AI 生成設計

### 第一階段：Planner

使用 SYSTEM_PROMPT 與 PLANNER_PROMPT，分析原始事件、判斷情緒，並規劃適合的回應方式。

### 第二階段：Writer

使用 SYSTEM_PROMPT 與 WRITER_PROMPT，同時接收原始事件及 Planner 回應計畫，再產生符合小寶角色特色的最終文字。

Writer 會重新核對原始事件，降低事件內容偏離及不適當回應的可能性。

## 🛠️ 使用技術

| 技術 | 用途 |
| --- | --- |
| Google Colab | 程式開發與執行 |
| Python | 系統流程及資料處理 |
| Gradio | 網頁互動介面 |
| Groq API | 生成式 AI 呼叫 |
| GPT-OSS 120B | 事件分析與文字生成 |
| Prompt Engineering | 角色設定與兩階段 AI 設計 |
| JSON | 日記資料儲存 |
| Google Drive | 日記資料保存 |
| Pandas | 事件類型統計 |
| HTML、CSS | 網頁介面美化 |

## 🚀 開啟專案

[查看完整 Colab 程式](./xiaobao_diary.ipynb)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/zhencute/Xiaobao-Happy-Diary/blob/main/xiaobao_diary.ipynb)

### 執行方式

1. 使用 Google Colab 開啟筆記本。
2. 在 Colab Secrets 新增名為 Groq 的 API Key。
3. 開啟筆記本存取權。
4. 安裝所需的 Python 套件。
5. 執行角色設定、Planner、Writer 及相關函式。
6. 授權連接自己的 Google Drive。
7. 執行最終版 Gradio 網頁啟動程式。
8. 設定測試網頁登入密碼。
9. 開啟 Gradio 產生的網址。

## 📝 系統操作方式

1. 輸入今天發生的事情。
2. 點擊「讓小寶換個角度想想」。
3. 查看 Planner 分析結果。
4. 閱讀 Writer 產生的 AI 回覆。
5. 確認或修改回覆及事件類型。
6. 點擊「收藏今天的日記」。
7. 切換至歷史日記紀錄或心情統計頁籤。

## 🌻 專案特色

- 具有專屬個性的虛構 AI 角色。
- 使用 Planner 與 Writer 兩階段生成。
- 根據不同事件調整回應策略。
- 真誠理解優先於刻意幽默。
- 使用者保有最終內容的修改及決定權。
- 結合 AI 文字生成、日記管理及資料視覺化。

## 📌 系統限制

- AI 可能產生情緒誤判或不符合預期的回覆。
- 系統執行需要網路及有效的 Groq API Key。
- Gradio 測試網址並非永久部署網址。
- 目前為單人使用的期末專案版本。
- 事件類型統計不代表心理健康評估。

## 🔒 隱私與安全

- API Key 透過 Colab Secrets 管理。
- 不公開使用者的日記資料及登入密碼。
- 日記必須經由使用者確認後主動儲存。
- 小寶為虛構 AI 角色，並非張澤禹本人。
- 本系統不提供心理診斷，也不取代專業心理協助。

## ☀️ 結語

希望透過生成式 AI，讓每一天發生的事情都能被好好記錄，並在尊重真實情緒的前提下，找到適合自己的生活觀點。

**每一天，都值得被溫柔地記下來。**

