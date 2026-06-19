# teach-student — 让 Claude 当指挥官，DeepSeek 当学生干活

一个 [Claude Code](https://claude.com/claude-code) 技能（skill）：把"读论文、读整库、长日志、全网调研、批量改文件"这类**原料密集、烧 token** 的重活，派给本机的 **DeepSeek CLI**（"学生"）去干；Claude（"指挥官"）只设目标、定验收标准、**听一页纸简报**、做决策。原料永远不进 Claude 的上下文，从而**大幅省 Claude 的 token**。

## 它解决什么问题

直接让 Claude 读大量原料，token 消耗高、花钱多。本技能把信息流拆成三条：

| 信息流 | 去向 | Claude 读吗 |
|---|---|---|
| 详细成果（代码/文档/消化） | 工作区文件 + `deepseek_work/digest-*.md` | 否，仅按需读某节 |
| 啰嗦运行日志 | `deepseek_work/log.txt`（重定向） | 否，仅出错时 |
| 给 Claude 的简报 | `deepseek_work/briefing.md`（强制模板，≤25 行） | **是，只读这个** |

## 前置准备

> **⚠️ 命令名**：该 CLI 已从 DeepSeek-TUI 改名为 **[CodeWhale](https://github.com/Hmbown/CodeWhale)**。
> 新版命令是 `codewhale`，旧版/遗留安装是 `deepseek`。先 `codewhale --version 2>/dev/null || deepseek --version` 看你是哪个；
> **本仓库技能与示例统一用 `deepseek` 作命令名，装新版的请整体替换为 `codewhale`**（同一工具，仅改名）。
> 各子命令参数也可能随版本变化，拿不准用 `<你的命令> exec --help` 核对。

1. **安装 CLI**（提供 `codewhale` 命令）：
   ```bash
   npm install -g codewhale          # 新版
   codewhale --version
   # 旧版/遗留：npm install -g deepseek-tui  （命令为 deepseek）
   ```
2. **登录**：
   ```bash
   deepseek auth set --provider deepseek    # 或 export DEEPSEEK_API_KEY=sk-xxx
   deepseek auth status
   ```
3. **设成最强档（推荐）**：
   ```bash
   deepseek config set default_text_model deepseek-v4-pro
   deepseek config set reasoning_effort max
   ```
4. **看本机学生能开哪些工具**（不同机器/版本不同）：
   ```bash
   deepseek features list   # shell_tool / subagents / web_search / mcp / vision_model
   ```

## 安装本技能

把 `teach-student/` 目录复制到你的 Claude 技能目录：

```bash
cp -r teach-student ~/.claude/skills/
```

（项目级也可放到 `<你的项目>/.claude/skills/`。）

## 怎么用

- **开启**：调用 `/teach-student`，或直接说「学生模式开 / student mode on」。
- 之后把任何重活交给 Claude，它会自动派给 DeepSeek、只回你简报。
- **关闭**：说「学生模式关 / student mode off」，恢复 Claude 亲自干。

学生的所有产出都落在当前目录的 `deepseek_work/` 文件夹里（`briefing.md` / `digest-*.md` / `log.txt`）。

## 核心设计

- **会话级开关**：默认关（Claude 亲自干），显式开启才进入派活模式。
- **强制简报模板**：学生每次只回 ≤25 行简报，详细内容写文件，Claude 不读原料。
- **指挥官纪律**：派活前设验收标准、要证据、不脑补、廉价抽查、不达标就打回。
- **迭代不断片**：每轮打回时自动把"原始目标 + 已有产出文件 + 不满意点"交接给学生（靠产出文件传上下文，不靠会话续接）。
- **多智能体并行**：大活让学生用自带 `delegate` 技能开子智能体并行；子体把发现写成文件、父体合并（稳健回收）。
- **成本分档**：默认 `deepseek-v4-pro + max` 最强；机械活可降到 `deepseek-v4-flash` 省钱。
- **能力边界**：看图/视觉类任务留给 Claude（学生通常无视觉）。

## 注意事项

- 路径里的 `~/.claude/skills/...` 在传给 DeepSeek 当参数时，建议换成实际主目录的绝对路径。
- 别用 `deepseek exec --continue` 续接会话（默认无保存会话会空跑）；上下文靠 `deepseek_work/` 里的文件传递。
- `deepseek exec --auto` 的 `--auto` 是"开启工具/agent 模式"，**不是**弱推理档；推理强度由 `reasoning_effort` 配置控制。

## 许可

MIT
