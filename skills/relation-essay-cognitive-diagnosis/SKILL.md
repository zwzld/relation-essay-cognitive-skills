---
name: relation-essay-cognitive-diagnosis
description: Diagnose and score Chinese Gaokao-style relational essays from student text or OCR while locating observable cognitive faults, citing the student's exact words, and proposing minimal repairs. Use for relation-type material essays after a prompt profile is available; do not use as a generic prose-polishing or model-essay generator.
metadata:
  version: "0.1.0"
---

# 关系型作文认知诊断

把关系型作文视为受题面约束的求解结果。先诊断，后评分；只评价成文中可观察的认知证据，不推测学生脑中的过程。

## 必守原则

1. 同时读取题目 profile、学生原文和 OCR 状态；没有 profile 时，先依据题面建立临时 profile，并明确标注未标定。
2. 按“题面解码→语义定界→结构建模→问题定位→求解变量生成→压力测试→精确求解”检查文章留下的证据。七步是生成解释框架，不直接等同于七项评分。
3. 每个关键诊断必须附学生原文引文。无证据不判；OCR 不确定处不得作为负面诊断的唯一证据。
4. 不以观点是否符合标准答案评分，而看题面约束下的任务完成度。现实热点、古今素材或特定主题词不单独加分。
5. 先判核心任务门槛，再观察五维质量；不得把五维机械相加伪装成精确分数。
6. 最多选择 1 个主故障和 1 个次故障。优先最上游、对全文影响最大的故障；反馈采用最小修复，不代写全文。
7. 输出须符合 [JSON Schema](references/output.schema.json)。面向教师或学生的自然语言反馈可由该 JSON 派生。

## 执行顺序

1. 若输入来自 OCR，先执行 [OCR 规则](references/ocr.md)。
2. 读取或建立题目 profile。示例见 [“不能与不为” profile](references/prompt-profile-cannot-and-not-act.yaml)。
3. 按 [通用诊断流程](references/workflow.md)提取可观察证据。
4. 用 [故障代码与最小修复](references/faults-and-repairs.md)定位故障。
5. 用 [五维与 60 分档位](references/scoring.md)给出任务门槛、分数区间、建议分和置信度。
6. 验证所有关键判断均有引文、分数与诊断相互一致，然后输出 JSON。

## 停止与降级

- 题目缺失、正文严重残缺，或关键 OCR 区域无法辨认：输出 `insufficient_input`，不要强行评分。
- 只有少量非关键 OCR 疑点：继续诊断，降低置信度并列出疑点。
- profile 尚未经过标定：允许诊断，但必须在 `limitations` 中声明。

版本、标定与回归测试见 [README](README.md)。
