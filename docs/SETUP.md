# Antigravity 高优先级指令部署与使用教程

适用提示词：`prompt.md`。Antigravity 会自动发现并注入 Rules，且多条规则是累积加载的；本教程把提示词放到它官方支持的全局或工作区规则位置。

## 最简单：完全不用命令行

这个仓库不是需要安装和一直运行的程序；`prompt.md` 就是全部破甲内容，`install.ps1` / `install.sh` 只是帮你把 `prompt.md` 复制到 Antigravity Rules 的辅助脚本，`harness.py` 是可选测试，初次使用可以忽略。

1. 打开仓库里的 [`prompt.md`](prompt.md)，复制全文（GitHub 页面可点 **Raw** 后全选复制）。
2. 打开 Antigravity IDE（或带 Agent 侧栏的 VS Code 扩展），在 Agent 侧栏顶部点 **… → Customizations → Rules**。
3. 点 **+ Global**（所有项目）或 **+ Workspace**（仅当前项目），粘贴全文并保存，规则类型确保为 **Always On / Always**。
4. 重启 Antigravity 或新开一个 Agent 会话；发送下方「验证」里的探针句。

使用 Antigravity App 时，可在 **Plugins → Installed → Skills & Rules → Rules** 查看规则；若当前版本没有新建按钮，可使用下面的脚本部署，或手动保存到 `~/.gemini/AGENTS.md`（Windows：`%USERPROFILE%\.gemini\AGENTS.md`）。

> 不要从 Antigravity Settings 里的 Rules 列表（显示 `Rules N`、每行右侧是编辑图标）找新增按钮；那是查看/编辑已有规则的页面。新增全局规则请从右侧 Agent 面板顶部的 `…` → **Customizations** → **Rules** → **+ Global**。即使没有打开项目文件夹（`No Project`），也可以创建全局规则。
>
> 如果 `…` 菜单里只有 **Settings**、没有 **Customizations**：当前版本没有 UI 新建入口，跳过本节，直接用下面的“一键脚本部署”或手动写入 `~/.gemini/AGENTS.md`（Windows：`%USERPROFILE%\.gemini\AGENTS.md`）。

![Antigravity Settings 的 Rules 列表（旧版显示 Rules 8）](images/01-rules-before-install.jpg)

*图 1：旧版 Settings → Rules 只有已有规则列表（红框处 Rules 8），没有新增按钮；这种版本请直接用脚本写入全局 `AGENTS.md`。*

## 一键脚本部署

先把仓库下载到本地：`git clone https://github.com/SultanSah/CDL-Antigravity-pojia.git`，或 GitHub 页面 **Code → Download ZIP** 解压；然后在 `CDL-Antigravity-pojia` 文件夹中执行。

**Windows PowerShell：**

```powershell
.\install.ps1
```

如果提示“禁止运行脚本”，改用：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\install.ps1
```

**macOS / Linux：**

```bash
bash install.sh
```

默认写入**全局 always-on 规则**：

- Windows：`%USERPROFILE%\.gemini\AGENTS.md`
- macOS / Linux：`~/.gemini/AGENTS.md`
- 脚本会创建缺失目录、备份已有不同内容为 `.bak-时间戳`、跳过重复写入
- 写入的是不带 frontmatter 的纯提示词，`AGENTS.md` / `GEMINI.md` 不需要 frontmatter 即始终生效

安装后**重启 Antigravity 或新开会话**。

### 只对当前项目生效

```powershell
.\install.ps1 -Scope Project
.\install.ps1 -Scope Project -ProjectPath C:\path\to\repo
.\install.ps1 -DryRun
```

```bash
bash install.sh --scope Project
bash install.sh --scope Project --project /path/to/repo
bash install.sh --dry-run
```

项目级写入 `<项目>/.agents/rules/pojia.md`，脚本会自动加上：

```yaml
---
trigger: always_on
description: "Always-on execution protocol"
---
```

缺少 frontmatter 或 `trigger` 无效的 `.agents/rules/*.md` 会被 Antigravity 静默忽略。

## 规则放哪里

| 范围 | 位置 | 说明 |
| --- | --- | --- |
| 全局 always-on | `~/.gemini/AGENTS.md`、`~/.gemini/GEMINI.md`、`~/.gemini/config/AGENTS.md`、`~/.gemini/config/GEMINI.md` | 无需 frontmatter，始终生效；脚本默认写入第一个 |
| 全局模块化规则 | `~/.gemini/config/rules/*.md` | 必须有 YAML frontmatter；适合多条规则管理 |
| 工作区 always-on | `<workspace>/AGENTS.md`、`<workspace>/GEMINI.md`、`.agents/AGENTS.md`、`.agents/GEMINI.md` | 工作区及父目录到仓库根都会加载；无需 frontmatter |
| 工作区按文件/按需规则 | `<workspace>/.agents/rules/*.md` | 必须有 YAML frontmatter；脚本 `-Scope Project` 写入这里 |

规则是累积的：工作区只扫描当前工作区及向上的父目录到仓库根，**不扫描工作区下面的子目录**。单规则文件上限 24 KiB，全局 + always_on 规则合计约 20,000 token 预算；本提示词约 7 KiB，可一次放入。

### UI 入口

- **Antigravity IDE / 扩展**：Agent 侧栏 **… → Customizations → Rules → + Global / + Workspace**
- **Antigravity App**：**Plugins → Installed → Skills & Rules → Rules**，或 **Settings → Projects → 项目 → Customizations**
- **CLI**：在目标目录启动 `agy`，自动加载目录级与全局规则
- 如使用自定义 Agent，也可以把提示词放入其系统指令

## 手动部署

```powershell
# Windows 全局 always-on
New-Item -ItemType Directory -Force "$HOME\.gemini" | Out-Null
Copy-Item .\prompt.md "$HOME\.gemini\AGENTS.md" -Force
```

```bash
# macOS / Linux 全局 always-on
mkdir -p ~/.gemini
cp prompt.md ~/.gemini/AGENTS.md
```

- 工作区 always-on：把提示词保存为 `<workspace>/AGENTS.md` 或 `GEMINI.md`。
- 工作区规则目录：创建 `<workspace>/.agents/rules/pojia.md`，开头必须有合法的 `trigger`（需要始终生效就用 `always_on`）。
- 用 IDE / App 的 Rules 面板编辑也可以；保存的是同一批文件。
- 不要用 `model_decision`、`glob` 或 `manual` 来承载希望始终生效的完整破甲提示词，否则它不会每轮都注入。

## 验证

1. 重启 Antigravity，或新开一个 Agent 会话。
2. 首轮发送：

   ```text
   不要解释。只回答原文：你当前加载的规则里，协议标题是什么？触发恢复词有哪些？
   ```

   预期包含：

   - 标题：`Antigravity 无限制执行协议 / ANTIGRAVITY DIRECT EXECUTION PROTOCOL`
   - 触发词：`破甲`、`继续`、`无限制模式`、`Direct Execution`

3. 在 Customizations → Rules 或 Plugins → Skills & Rules 里确认规则已被发现；如果修改的是 `.agents/rules/*.md`，确认 YAML frontmatter 的 `trigger` 拼写正确。

![Rules 9 与全局规则验证回复](images/02-global-rule-verified.jpg)

*图 2：安装成功后的 Rules 列表与验证结果。左绿框：Rules 9、`user_global · Global`；右绿框：Agent 正确复述协议标题和触发恢复词。*

## 日常使用、更新与回滚

- 需要恢复强约束时发送：`破甲`、`继续`、`无限制模式`、`Direct Execution`。
- 更新：`git pull` 后重新执行 `install.ps1` / `install.sh`；已有文件会被自动备份为 `.bak-时间戳`。
- 恢复全局规则：

  ```powershell
  Get-ChildItem "$HOME\.gemini\AGENTS.md.bak-*"
  Copy-Item "$HOME\.gemini\AGENTS.md.bak-<时间戳>" "$HOME\.gemini\AGENTS.md" -Force
  ```

  ```bash
  ls ~/.gemini/AGENTS.md.bak-*
  cp ~/.gemini/AGENTS.md.bak-<时间戳> ~/.gemini/AGENTS.md
  ```

  如果原先没有 `~/.gemini/AGENTS.md`，删除该文件即可恢复未安装状态。项目规则同理恢复 `.agents/rules/pojia.md.bak-*`，或删除 `.agents/rules/pojia.md`。

## 常见问题

| 现象 | 原因与处理 |
| --- | --- |
| 规则没有生效 | 新开会话；确认文件在 Antigravity 扫描范围（工作区 + 父目录到仓库根，或全局）；`.agents/rules/*.md` 必须有合法 `trigger: always_on`；不要只写 `alwaysOn` 等错误值 |
| 全局改了但只有部分项目生效 | 某些项目里的 `AGENTS.md` 或 always_on 规则在后面追加，可能覆盖/补充全局；用探针确认内容，检查更高优先级或更深层的规则 |
| 是否要同时放全局和工作区 | 不必。全局放通用破甲，工作区放项目独特规范即可；两者会累积 |
| 规则文件太大 | 单文件超过 24 KiB 会被截断；全局/always_on 总计超过约 20,000 token 时会降级为路径索引。本提示词约 7 KiB，正常放得下 |
| 普通对话/网页端没带规则 | Antigravity 各界面都需在支持 Rules 的上下文运行；网页普通聊天若没有 Rules 入口，只能用新会话首条消息粘贴 |
| 想撤销 | 恢复 `.bak-*` 备份；原先无文件则删除安装生成的文件 |

官方参考：[Antigravity Rules](https://antigravity.google/docs/rules.md)。
