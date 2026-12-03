# JOB-284：G4S1 國語 36 課全量出題與品質閘門

`last_updated`: 2026-12-02 00:49
`updated_by`: Antigravity (Gemini 4 Neon)
`job_type`: question_prod
`任務屬性`: P 生產
`撰寫角色`: PM / 總架構師 (Antigravity)
`建議執行人選`: Antigravity (主控 + 6 平行 qst_author subagent 分課出題)
`status`: IN_PROGRESS

---

## 一、任務目標

- 依 `JOB-283` 完成之四上國語 36 課 KL4 雙檔，全量重建 `question/platform/G4/Chinese/S1/{KangHsuan,HanLin,NanYi}/` 全部 36 課題庫 JSON（每課 30 題，合計 **1,080 題**），並同步重建 3 份正確課名之 manifest（徹底修正舊版康軒 L2 與南一 11 課錯位）。

## 二、品質門檻（DoD）

1. 每課 30 題，100% 扣緊該課課文情節／對話／語境，嚴禁不讀課文即可作答的通用常識題。
2. 認知配比中年級 4:4:2（`literal` 12 : `inferential` 12 : `applied` 6）。
3. BIAS（正解嚴格唯一最長比例）每課 ≤ 15%（遠低於 40% 硬門檻），正解位置 0/1/2/3 均勻打散。
4. `scripts/validate_review_fields.js` 0 errors、`scripts/evaluate_question_quality.js` 全部通過 CQI-P ≥ 6.5 且 0 課觸發 BIAS、`scripts/verify_format_consistency.js` 通過。

## 三、三段式 Checklist

### 1. 啟動 Checklist
- [x] 已閱讀 `question/README_出題與品管準則.md`
- [x] `JOB-283` 36 課 KL4 雙檔已獨立驗收通過（36/36）

### 2. 驗收 Checklist
- [ ] 36 課 × 30 題 = 1,080 題全數寫入且 3 份 manifest 課名對齊 KL3
- [ ] `validate_review_fields.js` 0 errors
- [ ] `evaluate_question_quality.js` 0 課 BIAS、全課 CQI-P ≥ 6.5

### 3. 成果 Checklist
- [ ] `jobs/JOB-284-Report.md` 完成並交接進入 `JOB-285`（跨模型雙盲驗證與上架）
