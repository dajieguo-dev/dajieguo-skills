# Dajieguo Skills · 大结果社区技能

技能以 `skills/<名称>/SKILL.md` 独立存放。首个示例 [change-review](skills/change-review/SKILL.md) 引导 Agent 只读审查补丁、给出复现条件和证据。技能内容是模型指令，会影响模型行为，安装前请先审阅。

## 安装单个技能

将 `skills/change-review` 整个目录复制到目标项目的 `.dajieguo/skills/` 下。若已有同名项，先核对来源并避免覆盖。目录结构应为 `<项目>/.dajieguo/skills/change-review/SKILL.md`。重新打开项目，在设置 → 技能中检查名称和简介。

可在临时项目中试用这条请求。通过真实模型运行可能产生费用。

> 用 change-review 审查这处变更。原规则是购买金额满 50 元免运费，判断条件从 `amount >= 50` 改为 `amount > 50`。

预期指出金额恰好等于 50 时的回归，并建议覆盖 49、50 和 51。没有实际运行测试时应注明。停用可在设置中禁用技能，或移除自己复制的目录。

## 贡献

每项技能使用唯一的短名称。目录名与文件开头的 `name` 一致。`description` 用单行描述适用任务，正文写清使用条件、操作步骤、授权边界与验收标准。附一条不含私有数据的测试请求和预期结果。避免同名遮蔽、硬编码本机路径和凭据，不隐式要求联网或执行脚本。

[MIT License](LICENSE)
