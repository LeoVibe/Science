# JOB-290：G4S1 社會 16 單元全量出題與品質閘門

`last_updated`: 2026-12-03 21:17
`updated_by`: Antigravity (Gemini 4 Neon)
`job_type`: question_prod
`任務屬性`: P 生產
`撰寫角色`: PM / 總架構師 (Antigravity)
`建議執行人選`: Antigravity 主控 + 3 組平行 qst_author
`status`: IN_PROGRESS

---

## 一、任務目標

- 依 `JOB-289` 完成之四上社會 16 單元 KL4 雙檔，全量重建 `question/platform/G4/SocialStudies/S1/{KangHsuan,HanLin,NanYi}/` 全部 16 單元題庫 JSON（每單元 **30 題**，合計 **480 題**）與 3 份正確單元名稱之 manifest，並清除康軒舊版重複殘留檔 `L6`/`L8`。

## 二、品質門檻（DoD）

1. 每單元 30 題，認知配比 4:4:2（`literal` 12 : `inferential` 12 : `applied` 6）。
2. 文字完全自足、嚴禁依賴未附地圖或圖片的純看圖題；嚴守三家出版社版本邊界不混題。
3. 每單元 BIAS ≤ 15%（遠低於 40% 硬門檻）、`answer_index` 均勻打散（0/1/2/3 各 7～8 題）。
4. `evaluate_question_quality.js` 16/16 單元皆達 QL3、0 單元 BIAS、欄位驗證 0 errors。
