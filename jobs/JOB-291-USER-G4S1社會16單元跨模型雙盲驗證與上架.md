# JOB-291：G4S1 社會 16 單元跨模型雙盲驗證與上架同步

`last_updated`: 2026-12-03 21:34
`updated_by`: Antigravity (Gemini 4 Neon)
`job_type`: question_verify
`任務屬性`: V 驗證 / E 工程
`撰寫角色`: PM / 總架構師 (Antigravity)
`建議執行人選`: Antigravity 主控 + 3 組獨立 `flash` 模型 `blind_verifier`
`status`: IN_PROGRESS

---

## 一、任務目標

1. 對 `JOB-290` 產出之四上社會 16 單元 **480 題進行 100% 跨模型獨立雙盲驗證**（出題 `gemini-4-neon` vs 盲測 `gemini-flash`）。
2. 執行交叉比對、覆核任何 Mismatch 題，回寫 QL4 與 `cqi_score`，重生成 `libraryStats.json` 並同步前台鏡像，執行 `tsc` / `vitest` / `vite build` 全站驗證。
