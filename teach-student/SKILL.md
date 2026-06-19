---
name: teach-student
description: 会话级开关，控制 Claude 是否把重活派给本机 DeepSeek CLI（"学生"）以省 Claude token。默认关闭=Claude 亲自干。当用户说"学生模式开 / 开启学生模式 / student mode on"时开启：本会话所有重活（读论文、读整库、长日志、调研、批量改文件等原料密集任务）转交 DeepSeek，Claude 只当指挥、设验收标准、听简短简报、做决策，原料不进 Claude 上下文。用户说"学生模式关 / student mode off / 关闭学生模式"时恢复 Claude 亲自干。开启期间每次派活都遵循本技能流程。
version: 1.0.0
---

# Teach-Student（指挥官 Claude / 学生 DeepSeek）

你（Claude）是**指挥官**：掌握目标、拆解任务、设验收标准、听简报、做决策。
DeepSeek 是**学生/工人**：读原料、写代码与文档、跑命令、干重活，然后**只回一页纸简报**。

核心目的：**省 Claude 的 token**。原料（论文、整库代码、长日志、大量搜索结果）永远不进你的上下文，由 DeepSeek 消化，你只读它写的简短简报。

> 本技能依赖本机已安装并配置好 DeepSeek CLI（提供 `deepseek` 命令）。首次使用请先完成下面的「前置准备」。

## 前置准备（首次使用，一次即可）

> **⚠️ 命令名兼容性（重要）**：该 CLI 已从 DeepSeek-TUI 改名为 **CodeWhale**
> （仓库 https://github.com/Hmbown/CodeWhale）。**新版命令是 `codewhale`，旧版/遗留安装是 `deepseek`。**
> 先确认你本机是哪个：`codewhale --version 2>/dev/null || deepseek --version`。
> **本文下面统一用 `deepseek` 作示例命令名；如果你装的是 `codewhale`，请把所有命令里的 `deepseek` 整体替换为 `codewhale`（同一工具，仅改名）。**
> 各子命令的参数也可能随版本变化，拿不准时用 `<你的命令> exec --help` / `<你的命令> --help` 核对。

1. **安装 CLI**（提供 `codewhale` 命令）：
   ```bash
   npm install -g codewhale          # 新版；安装后运行 `codewhale --version`
   # 旧版/遗留：npm install -g deepseek-tui  （命令为 deepseek）
   ```
2. **登录 / 配置 API Key**：
   ```bash
   deepseek auth set --provider deepseek   # 或：export DEEPSEEK_API_KEY=sk-xxx
   deepseek auth status                    # 确认已就绪
   ```
3. **设成最强档（推荐）**——模型用 v4-pro、推理强度拉满 max：
   ```bash
   deepseek config set default_text_model deepseek-v4-pro
   deepseek config set reasoning_effort max     # 档位: off|low|medium|high|max
   ```
   核对：`deepseek config get reasoning_effort`（应为 "max"）。
4. **看本机学生能开什么工具**（不同机器/版本可能不同）：
   ```bash
   deepseek features list            # 关注 shell_tool / subagents / web_search / mcp / vision_model
   ```
5. **冒烟测试**：
   ```bash
   deepseek exec --auto "Reply PONG, then write 'ok' into ds_smoke.txt" && cat ds_smoke.txt && rm ds_smoke.txt
   ```

完成后即可使用本技能。指挥官每轮派活前若不确定能力，可随时用 `deepseek features list` 复核。

## 触发与模式（会话级开关）

- **开启 = 调用本技能 / `/teach-student`。** 一旦本技能被调用，立即开启学生模式：
  1. 跑 `mkdir -p deepseek_work && printf 'on\n' > deepseek_work/student-mode`（标志文件，便于上下文压缩后仍识别模式）。
  2. 回一句确认：「学生模式已开启，本会话重活将派给 DeepSeek，我只听简报。」
  3. 若本次调用时用户**同时给了具体任务**，直接进入下面的工作流派活；否则等用户给任务。
- 用户也可不调用技能、直接说 "学生模式开 / student mode on" 来开启（等效）。
- **关闭**：用户说 "学生模式关 / 关闭学生模式 / student mode off" →
  `rm -f deepseek_work/student-mode`，回一句「学生模式已关闭，我亲自来。」恢复 Claude 亲自干。
- **默认（未调用、未开启）**：Claude 亲自干活，行为与平常一致。
- 不确定当前模式时：`cat deepseek_work/student-mode 2>/dev/null`（输出 `on` 即开启）。
- 开启期间**每次派活都走下面的工作流**；琐碎到一句话能答的可不必派（见"快问模式"）。

## 铁律（违反就失去省 token 的意义）

1. **你不读原料。** 论文/整库/长日志一律派给 DeepSeek。你只读它写的 `briefing`。
2. **DeepSeek 的啰嗦输出必须重定向到 log，你不读它。** `deepseek exec` 会把工具调用全过程吐到 stdout——直接读会爆 token。一律 `> deepseek_work/log.txt 2>&1`。
3. **派活前先想清验收标准。** 没有"怎样算完成"就不要下达指令。
4. **不轻易放过学生。** 简报含糊、超长、没证据 → 打回追问，**不要自己脑补补齐**。
5. **廉价抽查，而非重读。** 验证一个声明就 `ls` 一下文件、`grep` 一个数字，不要把产出文件整篇读进来。

## 学生能力清单（派活前必须心里有数）

> 以下为 DeepSeek CLI 的**典型**能力，具体以你本机 `deepseek features list` 为准。

**DeepSeek 通常能干：**
- **Shell**：跑测试、git、任意命令（`shell_tool`）。
- **读写 / patch 文件**：直接改代码、写文档（`apply_patch`）。
- **联网搜索**（`web_search`）→ 调研类可整包丢给它自己查。
- **自开子智能体并行**（`subagents`）：`agent_open` / `agent_eval` / `agent_close`，每个子体可单独指定 type
  （explore / implementer 等）和模型。**大活让它 fan-out 并行**（并行读 10 个文件、并行检查多个模块）。
  指令里写明：「用你的 delegate 技能开多个子智能体并行处理。」
  ⚠️ **结果回收要走文件，别走 transcript**：命令**每个子体把发现直接写成独立文件**
  （如 `deepseek_work/sub-<n>.md`），父体跑完**读这些文件**再合并。否则父体常因 transcript/handle
  读取失败而丢掉子体成果（实测踩坑）。并在指令末尾加一句"写完用 ls 自检产出文件已生成且非空"。
- **原生文档**：PDF / DOCX / PPTX / XLSX / CSV（DeepSeek 自带 pdf、documents、presentations、spreadsheets 等技能，`ls ~/.deepseek/skills` 查看）。
- **模型与推理强度**：在「前置准备」里已设 `default_text_model = deepseek-v4-pro` + `reasoning_effort = max`（最强）。
  **设好后默认每次调用都是 v4-pro + max，命令里不必加参数。**
  省钱才显式降级：机械活/子智能体可加 `--model deepseek-v4-flash`。

**DeepSeek 可能不能（按 features 开关而定）：**
- **看图 / 视觉**：若 `vision_model` 关闭，截图/图表/图片它读不了，这类**留给 Claude 自己看**。
- **MCP 工具**：若未配置 MCP server，则无可用 MCP 工具（`deepseek mcp list` 查看）。

## 调用机制

CLI：`deepseek`。已在「前置准备」设好 `deepseek-v4-pro` + `reasoning_effort = max`，每次调用自动生效。
（`reasoning_effort` 是**配置项**，不是 CLI flag。）

`deepseek exec --auto "<任务>"` = 非交互、带工具的 agent 模式。
⚠️ **`--auto` 指"开启工具/agent 模式+自动批准"，不是"auto 弱推理档"，别混淆。** 推理强度由
独立的 `reasoning_effort` 配置控制（设为 `max`）；开工具的标志必须保留，否则学生没工具可用。
（开工具的标志随版本而异：旧版 `--auto`，新版 CodeWhale 可能是 `--allowed-tools read_file,exec_shell,...`；
用 `<你的命令> exec --help` 确认后替换下文模板里的 `--auto`。）

### 主模式：简报文件 + 后台（默认用这个）

预计 **> 1 分钟** 的任务（读库/大论文/调研）一律**后台跑**（`run_in_background: true`），
期间你可做别的，完成通知到了再读简报。模板：

```bash
mkdir -p deepseek_work
deepseek exec --auto "$(cat <<'EOF'
【目标】<一句话说清要干什么>
【约束】<语言/框架/不许改的东西/范围边界>
【产出】把详细成果写到这些文件：<具体路径，例如 src/x.py、deepseek_work/digest.md>
【可用技能】如需要，先读并遵循：~/.claude/skills/<skill>/SKILL.md（把 ~ 换成实际主目录绝对路径）
【并行】若涉及多文件/多模块，用 delegate 技能开子智能体并行（默认 deepseek-v4-pro；纯机械活想省钱可改 flash）。
        每个子体把发现写成独立文件(如 deepseek_work/sub-<n>.md)，父体读这些文件再合并——别靠 transcript 回收。
【先读后报】先把原料读完，详细消化写进产出文件；不要把大段原文贴进简报。
【简报】最后把简报写到 deepseek_work/briefing.md，严格用下面模板，≤25 行，禁止贴代码、禁止复述任务：
## 简报
- 任务: <一句话>
- 状态: 完成 | 部分完成 | 受阻
- 产出文件: <路径列表>
- 关键结果: <3-6 条，极简>
- 数字/证据: <测试结果、关键数值、行数等>
- 遗留/不确定: <条目或 "无">
- 建议下一步: <条目>
EOF
)" > deepseek_work/log.txt 2>&1
echo "exit=$?"
```

完成后你**只**用 Read 读 `deepseek_work/briefing.md`（一页纸）。`deepseek_work/log.txt` 仅出错时才看。
（机械活给整条命令加 `--model deepseek-v4-flash` 省钱。）

### 追问 / 打回模式（靠产出文件传递上下文，最稳）

⚠️ **不要用 `--continue` / `--resume`**：`deepseek exec` 默认不保存可续接会话，
`--continue` 可能直接报错 `No saved sessions found` 而**什么都不干**。学生**不记得**上一轮对话。
上下文靠 `deepseek_work/` 里的产出文件传递——这是天然"记忆"，比会话续接可靠。

**🔒 硬规则：每次迭代派活前，必须先把"来龙去脉"交接给学生，一步都不能省：**

1. 先列出现存产出，知道有哪些文件可交接：
   ```bash
   ls -t deepseek_work/ 2>/dev/null
   ```
2. 在新 `deepseek exec` 指令开头放一个 **【来龙去脉】** 块，必须含三样：
   - **原始目标**：这个任务最初要达成什么（别让学生以为是全新任务）。
   - **已有产出**：把上一步 `ls` 出来的相关文件逐个列出，并命令"**第一步：先逐个读完这些文件**，在其基础上改，禁止从零重写、禁止丢掉已核实内容"。
   - **不满意在哪**：指挥官这轮为什么打回、要改/补什么（越具体越好）。

```bash
deepseek exec --auto "$(cat <<'EOF'
【来龙去脉】
- 原始目标：<这个任务最初要干什么>
- 已有产出（第一步先逐个读完，在其基础上改，别从零重写、别丢已核实内容）：
  - deepseek_work/digest-<主题>.md
  - deepseek_work/sources.md
  - deepseek_work/briefing.md（上一轮简报）
- 指挥官不满意：<具体哪里不行 / 这轮要补什么>
【本轮只做】<明确的小目标，可验收>
【产出】更新上述 digest/sources，并覆盖写 deepseek_work/briefing.md（同模板，≤25 行），
        简报里加一行"本轮相对上一版改了什么"。
EOF
)" > deepseek_work/log.txt 2>&1
```

这样无论第几轮，学生永远拿到 **旧结果 + 原始目标 + 新指挥**，不会断片。

### 快问模式（不产文件、只要一个短答案）

```bash
deepseek exec --json "<一个具体问题>" 2>/dev/null | tail -c 2000
```

读返回 JSON 的 `output` 字段（含 `status`/`error`）。仅用于真正一两句能答完的小问题。

## 标准工作流

1. **接活 (Intake)**：目标含糊就先问用户 1-2 个澄清问题。心里定下验收标准。
2. **拆解 (Decompose)**：切成对学生明确、可验收的一步。一次只派一个清晰目标。
3. **下达 (Dispatch)**：主模式发指令，带目标/约束/产出文件/简报模板/可用技能路径；
   >1 分钟走后台；多文件让它开并行子智能体；机械活用 flash。
4. **听简报 (Debrief)**：只读 `deepseek_work/briefing.md`。对照验收标准打分。
5. **追问/打回 (Iterate)**：不达标时，先 `ls deepseek_work/`，再发新 exec，开头用【来龙去脉】块
   把"原始目标+已有产出文件(命令它先读)+不满意点"交接给学生（见"追问/打回模式"硬规则）；
   不要自己动手补，也别用 --continue。
6. **抽查 (Spot-check)**：廉价验证一个关键声明（`ls`/`grep`/跑一个测试），别整篇读产出。
7. **验收汇报 (Report)**：达标后用你自己的话向用户汇报结论。

## "先读后概括"——最常见场景

任务来了（读论文 / 看新代码库 / 排长日志），**第一步永远是一次"读+消化"派活**：

- 让 DeepSeek 读完原料，详细消化写进 `deepseek_work/digest-<主题>.md`，简报写进 `deepseek_work/briefing.md`。
- 你只读简报；需要更细时再 Read 对应 digest 的某一节（而非整本原文）。
- 这样你"心里对内容清楚"，却没把原文吃进上下文。

## 让学生使用你（Claude）的技能

DeepSeek 能读文件、能照指令做事。要让它用某个 Claude 技能，在任务里写明：

```
先读并严格遵循 ~/.claude/skills/<skill>/SKILL.md
（把 ~ 换成实际主目录绝对路径；及其引用的 references/*.md），再开始干。
```

列技能给学生挑：`ls ~/.claude/skills`。
（DeepSeek 也有自带技能 `ls ~/.deepseek/skills`：delegate/pdf/documents/spreadsheets/presentations 等，必要时一并指给它。）

## 指挥官纪律自检（每轮派活前过一遍）

- 我设了明确的"怎样算完成"了吗？
- 我要求了**证据**（文件路径、测试输出、具体数字）吗？
- 简报会不会太长？我有没有强制模板与行数上限？
- 这是机械活吗？该不该让它用 flash / 开并行子智能体？
- 学生说"完成"时，我能用一条廉价命令验证吗？
- 这是看图/视觉任务吗？（是 → 我自己来，别派）
- 范围有没有漂移？目标还在吗？

## 快速上手示例（可直接复制跑一遍）

让学生读一个文件、消化成 digest、回简报；你只读简报：

```bash
mkdir -p deepseek_work
# 后台派活（长任务用 run_in_background:true 跑这条）；已设 v4-pro+max，无需加模型参数
deepseek exec --auto "$(cat <<'EOF'
【目标】读 ./README.md，消化它讲了什么。
【产出】把详细消化写到 deepseek_work/digest-readme.md（分节：用途/核心模块/如何运行/注意点）。
【先读后报】不要把原文贴进简报。
【简报】最后写 deepseek_work/briefing.md，≤25 行，模板：
## 简报
- 任务: 读 README 并消化
- 状态: 完成 | 部分完成 | 受阻
- 产出文件: deepseek_work/digest-readme.md
- 关键结果: <3-6 条>
- 数字/证据: <行数/章节数等>
- 遗留/不确定: <条目或 无>
- 建议下一步: <条目>
EOF
)" > deepseek_work/log.txt 2>&1
echo "exit=$?"
```

完成后：`Read deepseek_work/briefing.md`（只读这个）。需要细节再 `Read deepseek_work/digest-readme.md` 的某节。
出错才看 `deepseek_work/log.txt`。追问见"追问/打回模式"（先读旧产出文件，别用 --continue）。

## 常见坑

- **忘了重定向** → 工具轨迹灌进上下文。永远 `> deepseek_work/log.txt 2>&1`。
- **把产出文件整篇读回来** → 等于没省。只读简报 + 抽查。
- **一次派太大太模糊** → 学生发散。拆小、给验收标准。
- **接受无证据的"做完了"** → 必须看到文件/数字/测试结果。
- **用 --continue 续接** → 它默认无保存会话，会报错空跑。改用"先读旧产出文件"传上下文。
- **大活没并行** → 让它用 delegate 开子智能体。（默认已 v4-pro+max 最强；只有想省钱才把机械活/子体降到 flash）
- **把看图任务派给学生** → 它没视觉，会瞎编。这类自己来。
