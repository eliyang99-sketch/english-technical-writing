# Technical conventions and translation decisions

Use product conventions first. These defaults draw on [Google procedures](https://developers.google.com/style/procedures), [Google UI elements](https://developers.google.com/style/ui-elements), [Microsoft instructions](https://learn.microsoft.com/en-us/style-guide/procedures-instructions/writing-step-by-step-instructions) and [Microsoft concise prose](https://learn.microsoft.com/en-us/style-guide/word-choice/use-simple-words-concise-sentences). Apply one consistent convention when guides differ.

## Instructions and interface text

Use task headings in sentence case. Give required roles, starting location, prerequisites and warnings before the action they govern. Retain warning severity, affected object, consequence and prevention. Number ordered actions. Use bullets for independent options. Mark optional steps and keep alternative methods separate. For a single action use one sentence.

Start with a location or condition if needed, then an imperative. Prefer one meaningful action per step. Follow it with the observed result when it helps the next action. Provide verification or recovery only from evidence. Avoid direction or color alone. Use the exact UI label in bold, including capitalization. Use **Select** as a label only when that is its actual name. In prose choose select for an input-neutral action, click for a mouse-specific instruction, tap for touch and press for a key. Mark commands and literal values as code. Use words for navigation if a path separator would confuse the reader.

Example source: “在 Network 页，选择 Fast Mode。单击 Save & Apply。状态显示 Ready。无需重启。”
1. On the **Network** page, select **Fast Mode**.
2. Click **Save & Apply**. The status changes to **Ready**.

No restart is required. This does not establish persistence after a restart.

## Terms, scope and specifications

For long documents keep a working glossary of source term, English term, context, version and exact label. Distinguish save/apply, restart/reset, enable/activate, available/enabled and supported/tested. Define unfamiliar abbreviations on first use when the expansion is known. Leave ambiguous acronyms intact until verified.

| Source | Decision |
|---|---|
| 必须 / 禁止 / 无需 | must / must not / is not required. Absence of a requirement grants no prohibition. |
| 应 / 建议 | Determine whether 应 is normative from the governing spec. Use should for recommendations. Preserve defined SHALL, MUST, SHOULD and MAY exactly. |
| 可 / 可能 / 预计 | can for capability, may for permission, might for possibility, expect for a forecast. Clarify if permission and capability lead to different actions. |
| 只有 A 才 B / 如果 A 则 B | B only if A makes A necessary. If A, B makes A sufficient. Never add the converse. |
| 超过 / 不低于 / 不超过 / 低于 | above / at least / at most / below. Test equality explicitly. Preserve continuous versus cumulative time. |
| 提升至 / 提升了 | increased to / increased by. Distinguish percent from percentage points. Keep original units and decimal precision. |
| 支持配置 / 默认开启 | supports configuration / enabled by default. One does not imply the other. |

Write a testable requirement with the component, trigger, response, timing and exception where supplied. For proposals separate current behavior, proposed change, rationale, trade-offs, exclusions and decision needed. Keep unresolved items outside settled requirements.

Example: “仅当温度超过 80 °C 且持续 30 秒时才触发告警。” → “The alarm triggers only if the temperature stays above 80 °C for 30 seconds.” Exactly 80 °C does not qualify. The statement alone does not prove that an alarm always follows.

## Evidence and customer communication

- Test plan — identify build, environment, preconditions, action, expected observation and criterion. Never fill actual results from expectations.
- POC report — keep scope, sample, method, expected, observed, verdict and limitations distinct. Reconcile totals only for mutually exclusive categories. Identify the denominator and test window. Never compare a mean to a percentile threshold. No overall verdict without applicable criteria and evidence.
- Defect — give reproduction conditions, expected and actual behavior, frequency and exact diagnostic text. Separate suspected cause from confirmed cause. Retain any established workaround and its limitations.
- Release note — name the affected component, version, change, compatibility impact and required action when known. Separate fixes from known issues.
- Customer update — lead with impact or result. State remaining scope and next action. Include a date, owner or commitment only if supplied. Keep polite requests and deadlines.

Example: “v3.2.0 共 12 项，9 项通过，3 项因环境未就绪而未执行，预计周五恢复测试。” → “Nine of the 12 tests passed on v3.2.0. We could not run the remaining three because the environment was not ready. We expect to resume testing on Friday.” Avoid reporting full coverage, three failures or a guaranteed Friday finish.
