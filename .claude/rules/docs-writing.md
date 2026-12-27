---
paths:
  - "README.md"
  - "docs/**/*.md"
---

# 文件撰寫規則

（只在 Claude 讀取 README 或 docs 文件時載入。）

1. 一律使用繁體中文；說明簡潔，先講結論。
2. 外部資料（新聞、文獻）要附來源網址；無法讀取或無法驗證的內容要明說，不可推測後當成事實。
3. README 參考課程根目錄 `.agents/rules/04-homework-documentation.md` 的作業文件規則撰寫；HW3 格式待老師公布，公布後再調整。
4. PDF 不提交到 git（`.gitignore` 已忽略 `*.pdf`）。
5. 規格書每完成一步標 ✅ 與日期；待辦備忘錄完成一項就把 `[ ]` 改成 `[x]`。
6. 網站截圖放 `docs/網站製作文件/screenshots/`（簡報用圖放 `reports/screenshots/`，不上傳），README 引用時用相對路徑。
