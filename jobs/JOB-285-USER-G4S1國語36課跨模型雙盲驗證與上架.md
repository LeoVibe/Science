# JOB-285：G4S1 國語 36 課跨模型雙盲驗證與開放上架

`last_updated`: 2026-12-02 01:08
`updated_by`: Antigravity (Gemini 4 Neon)
`job_type`: question_verify
`任務屬性`: V 驗證 / E 工程
`撰寫角色`: PM / 總架構師 (Antigravity)
`建議執行人選`: Antigravity 主控 + 6 組獨立 `flash` 模型 `blind_verifier` 跨模型雙盲
`status`: IN_PROGRESS

---

## 一、任務目標

1. 對 `JOB-284` 產出之四上國語 36 課 **1,080 題進行 100% 全覆蓋跨模型雙盲驗證**（出題模型：`gemini-4-neon`；盲測模型：獨立 `flash` 模型，嚴格只讀剝離答案的盲題檔＋KL4 課文全文）。
2. 執行交叉比對：Match 題直接回寫 `blind_evaluation: true`、`is_publishable: true`、`quality_level: "QL4"`、`review_status: "confirmed"`；Mismatch 題逐題覆核（若原題瑕疵即刻修正並重驗；若屬高鑑別合理誘答則人工複核確認），確保 36/36 課皆達 `is_publishable ≥ 25` 上架門檻。
3. 在 `scripts/generate_library_stats.js` 開放 `G4_S1`、重生成 `libraryStats.json` 與同步前台 `apps/v3_eidos/public/`，並跑完 `vitest`、`tsc --noEmit` 與 `npm run build` 全站驗證。

## 二、三段式 Checklist

### 1. 啟動 Checklist
- [x] 已閱讀 `question/README_驗證與盲測準則.md`
- [x] 已產出 36 份嚴格剝離答案之盲測輸入檔（1,080 題）

### 2. 驗收 Checklist
- [ ] 1,080/1,080 題完成 100% 跨模型獨立盲測（0 遺漏）
- [ ] Mismatch 題全數覆核處理完成，36/36 課 `is_publishable ≥ 25` 且 0 課 BIAS 超標
- [ ] `G4_S1` 已開放、`libraryStats.json` 與前台鏡像同步完成、`vitest` / `tsc` / `build` 全綠

### 3. 成果 Checklist
- [ ] `jobs/JOB-285-Report.md`、`docs/進度彙整_題庫研發與產出.md`、`docs/README_專案發展紀錄.md` 同步完成
