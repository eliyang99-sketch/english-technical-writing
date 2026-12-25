# English Technical Writing V2.0

一个面向中文技术团队的 Codex Skill。用中文提供操作步骤、测试记录或英文初稿，即可生成面向海外客户的英文手册、部署指南、技术规格和 POC 报告。默认用英文交付正文，用中文解释关键修改。

例如，原文中的“超过”和“持续”都会影响告警条件。

| | 内容 |
| --- | --- |
| 中文原文 | 仅当温度超过 80 °C 且持续 30 秒时才触发告警。 |
| 英文示例 | The alarm triggers only if the temperature stays above 80 °C for 30 seconds. |

这里用 `above` 排除恰好 80 °C 的情况，用 `stays above` 表示连续超温。`only if` 保留了必要条件，避免把它写成满足条件就一定触发告警。

## 功能

| 场景 | Skill 会做什么 |
| --- | --- |
| 手册与部署指南 | 把前提和警告放在相关操作之前，区分用户动作与系统响应，保留界面标签、命令和错误信息。 |
| 技术规格与中译英 | 统一术语，区分强制要求、建议、许可和能力，核对否定、例外、单位、版本与数值边界。 |
| 英文润色 | 按 18 条写作原则和 26 类文风检查项审校，精简中式表达、宣传用语和重复铺垫，保留必要的限定词。 |
| 测试与 POC 报告 | 区分预期、实测和验收结论，核对统计口径，分别说明失败、阻塞和未执行的用例。 |
| 长文协作与读者测试 | 按读者任务组织章节，检查前后矛盾和隐含前提。获得授权且环境支持时，可由独立读者复核，否则明确标注为自查。 |

## 安装到 Codex

写作规则和参考资料已包含在仓库中，无需另装上游 Skill。仓库为私有时，请先确认当前 Git 账号有读取权限。

如果 Codex 已能找到 `$english-technical-writing`，可以直接跳到[使用示例](#使用示例)。如果已经安装在 `~/.codex/skills/english-technical-writing`，请保留现有安装，避免同名技能出现两次。

### 用 Git 安装

按 [Codex 技能目录说明](https://developers.openai.com/codex/skills/)，以下命令安装到用户目录，所有项目均可使用。Windows PowerShell、macOS 和 Linux 终端均可使用同一条命令。

```sh
git clone https://github.com/eliyang99-sketch/english-technical-writing.git "$HOME/.agents/skills/english-technical-writing"
```

如果只想在一个项目里使用，请在项目根目录执行上述命令，并将最后一个参数替换为 `".agents/skills/english-technical-writing"`。

### 手动安装

1. 在 GitHub 仓库首页选择 **Code → Download ZIP**，解压下载的文件。
2. 将直接包含 `SKILL.md` 的目录重命名为 `english-technical-writing`，连同 `agents` 和 `references` 一起放入用户主目录下的 `.agents/skills/`。
3. 确认文件路径为 `~/.agents/skills/english-technical-writing/SKILL.md`，中间没有多余的 `-main` 目录。

### 验证与更新

在 Codex 新会话里输入 `$english-technical-writing`，确认能选到 **English Technical Writing V2.0**。如果没有出现，检查目录层级后重启 Codex。

通过上述 Git 命令安装的用户级副本可以这样更新。手动解压的副本没有 Git 历史，请先备份本地修改，再下载新版。

```sh
git -C "$HOME/.agents/skills/english-technical-writing" pull --ff-only
```

## 使用示例

### 1. 将中文步骤翻译成英文手册

```text
$english-technical-writing 请翻译成面向现场工程师的英文操作说明，只给英文正文。
在 Network 页勾选 Fast Mode，然后单击 Save & Apply。无需重启。
```

**输出示例**

> 1. On the **Network** page, select the **Fast Mode** checkbox.
> 2. Click **Save & Apply**.
>
> No restart is required.

### 2. 润色英文并解释修改

```text
$english-technical-writing 请审校以下两句英文。
按“位置、原文、建议英文、修改原因”输出表格，用中文区分语法错误和风格建议。
1. The device supports to configure VLANs.
2. In order to view the logs, please click Logs.
```

### 3. 根据测试记录写客户进展

```text
$english-technical-writing 请用英文写一段简短的客户 POC 进展。
v4.0.2 计划测试 15 项，12 项通过，1 项失败，2 项因缺少设备而阻塞。
平均响应时间为 190 ms。验收要求为 p95 ≤ 200 ms，目前没有 p95 数据。
暂定周一复测。请说明能否判定性能达标。
```

**输出示例**

> Of the 15 tests planned for v4.0.2, 12 passed and 1 failed. Two tests were blocked because the required devices were unavailable.
>
> The mean response time was 190 ms. We need the 95th percentile (p95) to determine whether response time met the 200 ms limit. We tentatively plan to retest on Monday.

### 4. 从海外客户视角审查长文

```text
$english-technical-writing 请审阅我附上的英文部署指南，暂不修改原文件。
以首次部署的客户为读者，检查前置条件、关键步骤、成功标志和异常处理。
请列出读者可能问的问题、能从原文找到的答案、对应章节和仍缺少的信息。
```

## 文件与飞书修订

只要求审校时，Skill 会给出建议并保留原文件。直接修改飞书文档需要另行配置飞书 CLI、相关业务技能和文档权限。当前版本约定保留原文，对变更内容同时使用紫色字体和删除线，并标明原文与建议稿。无法同时呈现两种格式时，改为单独提供修改对照表。

## 仓库内容

- [SKILL.md](SKILL.md) — 任务选择、技术信息保护与交付规则
- [agents/openai.yaml](agents/openai.yaml) — Codex 显示名称与默认提示词
- [技术写作规范](references/technical.md) — 操作步骤、术语、验收条件和客户沟通
- [英文审校规则](references/editing.md) — 英文表达、文风检查和改写复核
- [文档协作与读者测试](references/coauthoring.md) — 章节规划、迭代修改和读者验证
