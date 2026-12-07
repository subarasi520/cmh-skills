# Changelog / 更新日志

## v1.1.0 (2026-12-07)

Wider scope: the skill is for any research in the humanities and social sciences that reads large
amounts of text, not only linguistics and social science. 扩大适用范围：凡是人文学科和社会科学里需要大批量处理语料的研究都适用，不再只限于语言学和社会科学。

- README: the "Example studies" section is replaced by "How to use it": what to prepare, the steps
  with requests to give your agent, and uses across disciplines (history, literature, linguistics,
  art history, religious studies, intellectual history, legal history, media studies, translation
  studies, sociology, economic history). README 的“研究示例”改为“使用方法”：要准备什么、每一步对智能体说什么、各学科的用法。
- `SKILL.md` description and "When to use", `references/scenarios`, `references/workflow`: examples
  and wording no longer limited to linguistics and social science. 中英两版同步修改。
- No change to the scripts' behaviour. 脚本行为没有变化。

## v1.0.0 (2026-11-06)

First public version. 首个公开版本。

- Skill `cmh-corpus-verification` in the Agent Skills format (`SKILL.md`), with a Chinese version
  of the skill and of every reference. 采用 Agent Skills 格式，skill 本体和全部参考文件都有中文版。
- References: workflow, scenarios, evidence, human annotation, statistics, failure patterns, glossary.
  参考文件：工作流程、适用场景、证据、人工标注、统计方法、常见失误、术语表。
- Templates: protocol, judge / audit / coding prompts, configurations, triage rules, table checks,
  number registry, annotator guide. 模板：协议、提示词、配置、分流规则、结论表核对、数字登记表、标注说明。
- Scripts (Python 3.11+, standard library only): `cmh_protocol`, `cmh_judge`, `cmh_aggregate`,
  `cmh_triage`, `cmh_sheet`, `cmh_agreement`, `cmh_evaluate`, `cmh_check`, `cmh_numbers`.
  脚本只用 Python 标准库。
- Synthetic end-to-end example and tests. 合成数据的端到端示例与测试。
