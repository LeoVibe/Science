# JOB-287：G4S1 自然 12 單元全量出題與品質閘門

`last_updated`: 2026-12-02 15:00
`updated_by`: Antigravity (Gemini 4 Neon)
`job_type`: question_prod
`任務屬性`: P 生產
`撰寫角色`: PM / 總架構師 (Antigravity)
`建議執行人選`: Antigravity 主控 + 3 組平行 qst_author
`status`: IN_PROGRESS

---

## 一、任務目標

- 依 `JOB-286` 完成之四上自然 12 單元 KL4 雙檔，全量重建 `question/platform/G4/Science/S1/{KangHsuan,HanLin,NanYi}/` 全部 12 單元題庫 JSON（每單元 **40 題**，合計 **480 題**）與 3 份正確單元名稱之 manifest。

## 二、品質門檻（DoD）

1. 每單元 40 題，認知配比 4:4:2（`literal` 16 : `inferential` 16 : `applied` 8）。
2. 文字完全自足、嚴禁依賴未附圖片的純看圖題；實驗題明確交代操作與控制變因。
3. 每單元 BIAS ≤ 15%（遠低於 40% 硬門檻）、`answer_index` 均勻打散（0/1/2/3 各 10 題）。
4. `evaluate_question_quality.js` 12/12 單元皆達 QL3、0 單元 BIAS、欄位驗證 0 errors。
