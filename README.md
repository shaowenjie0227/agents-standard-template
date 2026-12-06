# Agents Standard Template

一个用于生成和维护 `AGENTS.md` 的 Codex Skill。它根据项目的技术栈、目录结构和实际命令整理工程约定，让后续协作有一份可核对的项目说明。

- **新建项目**　先确认项目用途和首版需求，再推荐技术栈、目录结构和初始化位置。你确认方案后，Skill 才会初始化项目并生成根目录的 `AGENTS.md`。
- **已有项目**　先读取现有 `AGENTS.md` 和实际配置，保留项目规则，补齐缺失且适用的通用约定。Skill 会展示拟议差异，等你确认后再写入。

## 安装

使用能够加载本地 Skill 的 Codex 桌面端、CLI 或 IDE 扩展。安装包内含 Skill 说明、通用模板和 MIT 许可证。 [Codex Skill 文档](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

从本仓库复制 [`agents-standard-template` 目录](.agents/skills/agents-standard-template)，或直接下载并解压 [最新 Release 的 ZIP 安装包](https://github.com/shaowenjie0227/agents-standard-template/releases/latest/download/agents-standard-template.zip)。将完整目录放到以下任一位置。

| 使用范围 | `SKILL.md` 所在位置 |
| --- | --- |
| 个人的所有项目 | `~/.agents/skills/agents-standard-template/SKILL.md` |
| 指定项目 | `<项目根目录>/.agents/skills/agents-standard-template/SKILL.md` |

`~` 指当前用户的主目录。目录内的 `assets/AGENTS.template.md` 需要一同复制。如果安装后找不到 Skill，可以重启 Codex。 [本地 Skill 加载说明](https://learn.chatgpt.com/docs/build-skills#create-a-skill)

## 使用

在 Codex 中打开目标工作区，在输入框键入 `$` 并选择 Agents Standard Template（`agents-standard-template`），再说明任务。涉及多个候选项目时，Skill 会列出相关项目并给出选择建议。 [桌面端调用方式](https://learn.chatgpt.com/docs/reference/slash-commands) · [CLI 和 IDE 调用方式](https://learn.chatgpt.com/docs/build-skills#how-chatgpt-and-codex-use-skills)

**已有项目**

```text
$agents-standard-template 检查当前仓库的 AGENTS.md 和实际配置，给我一份补充草案。保留项目已有规则，等我确认后再更新。
```

**新建项目**

```text
$agents-standard-template 我想做一个个人记账工具。先帮我明确首版需求，再推荐技术栈和目录结构，等我确认后初始化并生成 AGENTS.md。
```

也可以单独使用 [通用模板](AGENTS.template.md)。复制到目标项目根目录，命名为 `AGENTS.md`，填入实际目录、技术栈和命令，再删除占位项和不适用的章节。

## 文件与贡献

- [`SKILL.md`](.agents/skills/agents-standard-template/SKILL.md) 定义 Skill 的适用场景和工作流程。
- [内置模板](.agents/skills/agents-standard-template/assets/AGENTS.template.md) 提供生成和补充项目规则的内容。
- [独立模板](AGENTS.template.md) 提供手动使用的版本。

欢迎通过 Issue 提交使用问题，或通过 Pull Request 改进流程与模板。报告问题时，请说明使用场景、预期结果和实际结果。改动通用模板时，请同步内置版本和独立版本。

## 发布版本

从要发布的提交创建 `vX.Y.Z` 格式的标签并推送。以下以 `v1.1.0` 为例。

```sh
git tag v1.1.0
git push origin v1.1.0
```

[发布工作流](.github/workflows/release.yml) 会从标签对应的提交打包 Skill 和根目录的 `LICENSE`，创建 GitHub Release，并上传固定名称的 `agents-standard-template.zip`。安装章节的链接会指向 GitHub 标记为 Latest 的 Release 附件。

## 许可证

本项目采用 MIT 许可证。复制或分发本项目的全部或实质性部分时，须保留版权声明和许可声明。 [LICENSE](LICENSE)
