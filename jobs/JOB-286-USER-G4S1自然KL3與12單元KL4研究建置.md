# JOB-286：G4S1 自然 KL3 總綱與 12 單元 KL4 雙檔研究建置

`last_updated`: 2026-12-02 14:51
`updated_by`: Antigravity (Gemini 4 Neon)
`job_type`: research
`任務屬性`: R 研究 / P 生產
`撰寫角色`: PM / 總架構師 (Antigravity)
`建議執行人選`: Antigravity 主控 + 3 組平行 subagent 分版本建置
`status`: IN_PROGRESS

---

## 一、任務目標

- 依據 Google Drive 下載並轉檔完成之 164 份四上自然 MD（93 份高品質純文字橫排考卷），核實 112～113 學年度康軒／翰林／南一三大出版社現行四上自然 12 單元結構（修正舊 manifest 翰林 L3/L4 重複與南一缺水域單元的錯位）。
- 建置 `knowledge/1_課綱研究/自然/KL3_四上_自然_研究總綱.md` 與三版本 12 單元 × 2 檔 = **24 份 KL4 正式檔**（`單課研究紀錄.md` ＋ `考古題與討論.md`），全數達 RM3（實證考古題＋完整知識點與迷思守衛點）。

## 二、DoD 與三段式 Checklist

### 1. 啟動 Checklist
- [x] 已確認磁碟空間 44 GiB（≥10 GB）並完成 331 份四上自然原始檔轉 MD
- [x] 已從 111～113 年真實考卷核實三版本現行 12 單元結構

### 2. 驗收 Checklist
- [ ] `KL3_四上_自然_研究總綱.md` 完成建置
- [ ] 24 份 KL4 正式檔全部就位且可被 `evaluate_question_quality.js` 辨識（`hasResearch: true, hasExam: true`）
- [ ] 所有引用考卷來源皆來自實測存在的 MD 檔，0 虛構來源

### 3. 成果 Checklist
- [ ] `jobs/JOB-286-Report.md` 完成並交接進入 `JOB-287`（四上自然 12 單元全量出題）
