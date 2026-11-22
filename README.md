# Background Check Report Skill

候选人背景调查报告生成 Skill，支持普通员工「背景调查表」和管理岗「背调沟通记录」。

## 内容

- `background-check-report/SKILL.md`：Skill 入口。
- `background-check-report/references/report-structure.md`：两类报告的结构与格式。
- `background-check-report/references/question-bank.md`：背调题库。
- `background-check-report/references/style-guide.md`：问答及归纳文字的写法。

## 来源与状态

来源：用户于 2026-11-22 提供的 `background-check-report (1).zip`。四份原始文件保持原样；单独提供的 `report-structure.md` 与包内文件内容一致。

当前完成范围为安装与归档，尚未使用真实背调材料验证报告生成效果。Word 文档生成能力和文中提到的 wenmai-zh 为外部能力，不包含在此包中；公司 logo 和原始 Word 模板未随包提供。

## 使用约束

原始参考文件含有“AI 听记听不清时默认勾属实”的规则。它与用户“不确定就标待核实、禁止猜测”的要求冲突。实际使用时必须以用户要求为准：听不清、未问到或缺少证据的项目标为待核实或未核实，不自动判断属实。

原文件中的示例不应作为新报告的候选人事实使用。输入材料和最终报告可能包含个人信息，不应提交到本仓库。

此仓库用于私有保存 Skill 原文及参考资料。
