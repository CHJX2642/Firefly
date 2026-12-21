---
title: 给 AI Agent 装一个 PCB 工程师：pcb-design-workflow Skill 使用指南
published: 2026-12-21
tags:
  - AI Agent
  - Agent Skill
  - 嘉立创EDA
  - PCB
  - Claude Code
  - 硬件设计
category: 技术教程
description: 从安装到上手，完整介绍我做的 PCB 设计与复核 Agent Skill：联合安装官方 easyeda-api、连接嘉立创 EDA 专业版 CLI，让 Claude Code / Codex / Cursor 等 Agent 按「只读诊断 → 保全现场 → 规则计算 → 布局布线 → 保存回读 → 交付验收」的流程改板，附带离线几何检查脚本 pcb_audit.py。
pinned: false
comment: true
image: images/pcb-design-workflow-cover.png
---

# 给 AI Agent 装一个 PCB 工程师：pcb-design-workflow Skill 使用指南

> 让 AI 改 PCB，最怕的不是它不会画线，而是它**看似改完了、实际漏存了、旧泪滴还留着、DRC 也说不清依据**。
>
> 这两天我把自己做板时的流程——从规则核对、几何返修到保存回读、验收——整理成了一个独立的 Agent Skill：`pcb-design-workflow`。它通过嘉立创 EDA 专业版的原生 CLI 操作客户端，配合官方 `easyeda-api` 查接口，指导 Agent 在授权范围内改板，并且每一步都要求用可复核的证据说话。
>
> 项目地址：
>
> - GitHub：<https://github.com/CHJX2642/pcb-design-workflow>
> - Gitee：<https://gitee.com/chjx2642/pcb-design-workflow>
>
> 当前版本 **v1.0.0**，仓库的 Releases 页面提供 `pcb-design-workflow-skill.zip` 和对应的 `.sha256` 校验文件。

## 一、为什么要做这个 Skill

现在让大模型直接“帮我改一下 PCB”，一般会遇到几类问题：

| 问题 | 典型表现 |
|------|----------|
| 没有边界 | 你只说“把这条线对齐”，它顺手把覆铜、泪滴、别的网络都改了 |
| 不懂规则 | 不知道要查**当前板上实际生效的**规则表，拍脑袋用 6 mil |
| 不会算几何 | 看到两个焊盘间距 0.5 mm 就跑线，没算 10 mil 线宽 + 20 mil 间距根本放不下 |
| 改完不验证 | API 返回成功就当完了，不重新读回，不知道线有没有漏存 |
| 不懂派生铜 | 删了走线，绑定它的泪滴还在；覆铜没重铺 |
| 报告含糊 | “已完成”三个字，不说改了哪块板、哪些是实测值、哪些没验证 |

PCB 设计是一个强约束、强验证的工程活动，正好适合用 Skill 把**流程和判据**固化下来。模型负责判断和规划，Skill 负责规定：

1. 什么请求只是只读诊断，什么请求才允许写入；
2. 改之前要记录哪些基线、怎么备份现场；
3. 线宽、间距、孔到焊盘这些数值怎么算；
4. 写入必须分小批、可撤回，写完必须保存并独立回读；
5. 交付报告必须区分“设计完成”“制造资料复核”“实物安全放行”。

## 二、它是什么

`pcb-design-workflow` 是一个遵循 [Agent Skills 目录约定](https://agentskills.io/specification) 的独立技能包，核心入口是 `SKILL.md`。它做两件事：

- **流程指导**：把 PCB 任务拆成“定位目标 → 保全现场 → 约束可行性 → 布局 → 布线 → 收尾 → 保存验证 → 交付”的固定顺序；
- **具体判据**：把规则核对、几何返修、验证对比、离线检查的方法写成可执行的步骤和公式。

当前主要适配 **嘉立创 EDA 专业版**，通过客户端自带的 `lceda-pro` CLI 调用 `eda` API；接口查询交给官方 Skill [easyeda-api](https://github.com/easyeda/easyeda-api-skill)。安装器会把两个 Skill 一起装好。

需要分清的一点：**这个 Skill 不安装 EDA 软件，也不包含任何板卡源文件、API 离线包或跨平台写板驱动。** 真正要改板，本机必须装有嘉立创 EDA 专业版客户端（本案例验证的版本是 4.1.128），并且客户端处于可用状态。

## 三、仓库里有什么

| 路径 | 作用 |
|------|------|
| `SKILL.md` | 技能入口：动作边界、执行顺序、按需读取的参考页 |
| `INSTALL.md` | 给 Agent 看的安装步骤，包括宿主选择和校验 |
| `install.py` | 安装器，只依赖 Python 标准库，支持 `--plan` / `--check` / `--ensure-api` / `--skip-cli` 等 |
| `install.cmd` | Windows 下的安装入口 |
| `references/easyeda.md` | 嘉立创 EDA 专业版接入：CLI 探测、选板、数据采集、异常分支 |
| `references/layout.md` | 设计规则、布局、扇出、回流、丝印、覆铜、泪滴 |
| `references/verification.md` | 保存、重开、比对、恢复与交付判定 |
| `references/audit.md` | 离线快照检查工具 `pcb_audit.py` 的用法和字段约定 |
| `references/case-study.md` | 一块双层采样板的 17 步返修记录 |
| `references/portability.md` | 跨 Agent / 跨 EDA 的装载与能力映射 |
| `scripts/pcb_audit.py` | 无写板能力的离线几何检查脚本，读 JSON、打印 JSON |
| `assets/job.md` / `assets/report.md` | 任务记录模板和验收交接模板 |
| `scripts/pack.py` | 打包脚本，生成发行 ZIP 与 SHA-256 |
| `.github/workflows/release.yml` | 推送标签时自动测试、打包并创建 Release |

## 四、安装

### 4.1 安装前准备

| 条件 | 说明 |
|------|------|
| 一个能读写本地文件、能跑命令的 Agent | Claude Code、Codex、Cursor、OpenCode、Gemini CLI 等 |
| Python 3.9+ | 安装器只使用标准库；Linux / macOS 用 `python3` |
| 嘉立创 EDA 专业版 | 仅“连接真实工程”时需要；只安装 Skill 或不改板时可以没有 |
| 网络 | 首次安装缺少 `easyeda-api` 时，需要从 GitHub 官方 Release 下载 |

> 本包内的 `install.py` 会安装 `pcb-design-workflow` 和 `easyeda-api` 两个 Skill。缺少 `easyeda-api` 时，它从官方最新发布包 `easyeda-api-skill.zip` 获取，并在输出中显示实际版本和 SHA-256 供记录。

### 4.2 一句话安装（推荐）

把仓库链接发给能操作你电脑的 Agent，然后发送：

```text
帮我把这个 PCB Skill 全局安装到你当前使用的工具里。按 INSTALL.md 自动补装官方 easyeda-api，验证立创 CLI，告诉我安装位置，不要改动工程。
```

Agent 会做这几步：

1. 读取仓库，确认技能名 `pcb-design-workflow`；
2. 根据自身身份选择用户级 skills 目录，先用 `--plan` 预览安装路径（这一步不写入、不联网、不启动客户端）；
3. 执行安装，自动补齐 `easyeda-api`；
4. 用临时空白会话测试 `lceda-pro` CLI，测试完关闭该临时会话；
5. 报告两个 Skill 的安装位置、API 版本和 CLI 测试结果，然后停止，不碰你的工程。

如果当前工具缓存了技能列表，安装完记得**重新加载** Agent 或新开一个会话，让 Skill 生效。

### 4.3 手动安装

从 Releases 下载 `pcb-design-workflow-skill.zip` 和 `.sha256`，核对校验值后解压，得到 `pcb-design-workflow/` 目录（也可以直接使用仓库源码）。在该目录中按正在使用的工具运行一条命令：

```text
python install.py --agent codex
python install.py --agent claude
python install.py --agent cursor
python install.py --agent opencode
python install.py --agent gemini
```

Windows 下也可以把 `python install.py ...` 换成 `.\install.cmd`。支持的宿主和默认用户级目录如下：

| 当前工具 | 参数 | 默认位置 |
|----------|------|----------|
| Codex | `--agent codex` | `~/.agents/skills`，并复用已有的 `~/.codex/skills/...` 或 `CODEX_HOME` 下的技能目录 |
| Claude Code | `--agent claude` | `~/.claude/skills`，支持 `CLAUDE_CONFIG_DIR` |
| Cursor | `--agent cursor` | `~/.cursor/skills` |
| OpenCode | `--agent opencode` | `~/.config/opencode/skills`，支持 `XDG_CONFIG_HOME` |
| Gemini CLI | `--agent gemini` | `~/.gemini/skills` |
| 共享目录 | `--agent shared` | `~/.agents/skills` |

其他宿主可以显式指定技能父目录（例如不在上表里的 DeepSeek Harness / DSH，就安装到它自己的用户级技能目录 `~/.dsh/skills`）：

```text
python install.py --skills-dir "~/.agents/skills"
python install.py --skills-dir "~/.claude/skills" --skip-cli
python install.py --skills-dir "~/.dsh/skills"
```

常用参数：

| 参数 | 作用 |
|------|------|
| `--plan` | 只列出目标路径，不写入、不联网、不调用 CLI |
| `--check` | 只测试 CLI，不安装、不写技能目录；可用 `--session <会话ID>` 只读探测现有会话 |
| `--ensure-api` | 只检查或补装同目录的 `easyeda-api`（手动复制目录后使用） |
| `--cli <完整路径>` | 指定 `lceda-pro` 可执行文件，例如 `"D:\Program Files\lceda-pro\lceda-pro.exe"` |
| `--skip-cli` | 只安装、不探测 CLI |
| `--session <ID>` | 配合 `--check`，只读测试一个现有会话，不新建、不关闭 |

手动复制整个文件夹到 skills 目录也可以，但之后要在**已安装的目录**里运行：

```text
python -B install.py --ensure-api
```

在仓库里操作时的常见组合：

```text
python -B install.py --agent claude --plan
python -B install.py --agent claude
python -B install.py --check
python -B install.py --check --cli "D:\Program Files\lceda-pro\lceda-pro.exe"
```

退出码约定：`0` 表示所选步骤成功；`1` 表示安装未完成；`2` 表示参数错误或 CLI 未通过验证。安装成功但 CLI 没测过的文件会保留。

## 五、安装后验证

### 5.1 确认两个 Skill 都在

Claude Code 默认位置：

```text
C:\Users\<你的用户名>\.claude\skills\pcb-design-workflow\SKILL.md
C:\Users\<你的用户名>\.claude\skills\easyeda-api\SKILL.md
```

两个目录都要有 `SKILL.md`，且技能名分别是 `pcb-design-workflow` 和 `easyeda-api`。

### 5.2 检查 `lceda-pro` CLI

在 Windows PowerShell 中做只读探测：

```powershell
Get-Command lceda-pro
lceda-pro --help | Out-String
lceda-pro doctor | Out-String
lceda-pro session list | Out-String
lceda-pro invoke --help | Out-String
lceda-pro doc api --help | Out-String
```

说明：

- 安装器会依次检查 `--cli` 参数、环境变量 `LCEDA_CLI`、`PATH` 和 Windows 常用安装目录；
- `doctor` 返回 `connected=false` 不一定代表客户端不能用，可能是当前没有打开的会话；
- 真实操作前要用窗口标题、会话来源、工程路径和板级标识核对目标，**不要直接选 `session list` 的第一项**。

### 5.3 只读读取当前活动标签

下面的代码通过 `lceda-pro invoke` 在已核验的会话里执行一段 JS，读取当前活动文档信息：

```powershell
if (-not $sessionId) { throw '缺少已核验的会话 ID' }
$code = 'return await eda.dmt_SelectControl.getCurrentDocumentInfo()'
$reply = lceda-pro invoke --session $sessionId --code $code --timeout 30000 | Out-String | ConvertFrom-Json
if (-not $reply.ok) { throw ($reply.error | ConvertTo-Json) }
$reply.value | Select-Object documentType, parentProjectUuid, uuid, tabId
```

返回的 `parentProjectUuid`、`uuid`、`tabId`、`documentType` 就是后续每批写入前用来校验“目标没被切走”的依据。

### 5.4 实测：在 Codex 和 DSH 里一句话安装

把上面的安装话术连着 Gitee 链接发给 Agent，实际效果如下。

**Codex**：Agent 自动选择 `~/.codex/skills`，安装 `pcb-design-workflow` 1.0.0 和官方 `easyeda-api` 1.1.105，并完成 CLI 验证（嘉立创 EDA 专业版 4.1.128，文档接口与 PCB 接口均可用，临时测试会话已关闭）。由于默认共享目录下存在无法读取的同名文件夹，Agent 改用了 Codex 专用全局目录并保留了原文件夹：

![Codex 中全局安装 PCB Skill 的结果](images/pcb-skill-install-codex.png)

**DeepSeek Harness（DSH）**：Agent 识别到自己的用户级技能目录是 `~/.dsh/skills`，用 `--skills-dir` 完成安装，核对 19 个文件与仓库 `main` 分支（v1.0.0 / `a23f23a`）一致，自动下载 `easyeda-api` v1.1.105 并输出了 SHA-256，同样验证了 `lceda-pro` CLI 和临时会话，未改任何工程文件：

![DSH 中安装 PCB Skill 的结果](images/pcb-skill-install-dsh.png)

两次安装使用的都是同一句话术，全程没有手动指定路径，也没有打开或修改任何 PCB 工程。

## 六、它能怎么用：常用提示词

Skill 安装后，直接用自然语言描述任务即可。下面是仓库 README 中的示例，以及几个推荐场景。

### 6.1 只读审查（不写板）

```text
先只读检查当前 PCB 的生效规则、同网线宽和过孔到焊盘的距离，按网络列出问题。
```

```text
查一下当前板哪些网络的线宽不一致，哪些过孔没有接在线上，哪些焊盘的出线没有对准中心。只诊断，不要修改。
```

### 6.2 局部返修

```text
把圈出的走线对齐到焊盘中心，不动接口和板框。保存后独立回读，给出偏移量、飞线和 DRC 的前后对比。
```

```text
把 U1 的 1 脚到 R3 的走线统一改成 10 mil，其他网络不要动。改完重铺相关覆铜，保存并重开验证。
```

```text
排针 J1 的丝印脚序和网络对不上，按实际脚号和网络重新生成顶面、底面丝印，不要改走线。
```

### 6.3 完整收尾

```text
按“能打板的版本”处理这块板：先看规则和遗留飞线，完成允许范围内的连接、覆铜、泪滴和复核，最后按验收模板给我一份报告。不要下单。
```

### 6.4 控制动作范围

Skill 会按你的最新决定收缩边界，常用说法：

- “先别动覆铜和飞线，只改线宽”；
- “只改圈出来的这一段，超出范围的只列出来，别动”；
- “先停，我刚改过原理图”，Agent 应停止写入并按新网表重建基线；
- “不用打包”，就只保存复查，不导出制造包。

## 七、核心工作流：Skill 要求 Agent 怎么干活

`SKILL.md` 规定的八步顺序是：

1. **定位目标和工具**：核对工程、板、文档、当前标签、版本以及本轮是只读还是可写；嘉立创接入按 `references/easyeda.md`，其他 EDA 按 `references/portability.md`。
2. **保全现场**：读取当前画布，识别未保存改动、锁定对象和相关文件；记录网表、规则、板框、层叠、飞线、违规项，不用旧交付包覆盖新画布。
3. **约束与可行性**：用 `assets/job.md` 区分硬限制、偏好、例外、冻结范围和待确认项；算清楚密脚、隔离是否可行，写入规则后再回读生效值。
4. **布局**：先固定接口、孔槽和安全边界，按功能聚类，优先安排电源、回流和关键器件，再整理重复电路与丝印对齐。
5. **布线**：先关键网络和换层，逐网检查线宽、回流、异网间距和同网工艺距离；检查焊盘中心轴出线和过孔用途。
6. **收尾**：核对排针脚序与方向；按最终几何重建泪滴；更新相关覆铜。
7. **保存与验证**：每批写入前重查目标；写后比对实际几何和连通性，跑完整 DRC；确认保存成功后独立回读或安全重开，发现差异按 `references/verification.md` 修复。
8. **交付**：只导出当前复验版；按 `assets/report.md` 填写验收记录；没跑的检查明确写“未执行”。

### 7.1 一个关键的工程原则

Skill 反复强调三件事：

- **提问不等于授权改板**。“为什么”“现在什么规则”“帮我看看”这类请求只做只读诊断，给出网络、层、坐标、规则来源或实测值。
- **证据必须来自当前版本**。任何一次后续编辑，都会让之前基于旧几何的验证结果过期。
- **CAD 通过不等于安全放行**。DRC 通过只说明通过了软件里启用的检查，不能推出电气安全、量产可行或可以通电。

### 7.2 写入保护

在 `references/easyeda.md` 中给出了最小目标保护逻辑：每一批写入前，调用 `getCurrentDocumentInfo()` 比对 `parentProjectUuid`、`uuid`、`tabId`、`documentType`，只要有一个和预期不一致就立刻退出当前批次。

```js
async function assertTarget(eda, expected) {
  const doc = await eda.dmt_SelectControl.getCurrentDocumentInfo()
  for (const key of ['parentProjectUuid', 'uuid', 'tabId', 'documentType']) {
    if (expected[key] == null || doc?.[key] !== expected[key]) {
      throw Error('活动板与预期目标不一致')
    }
  }
}
```

这能防止“切了个标签，命令还在往另一块板上写”的事故。批量操作使用 `beginCommandGroup` / `commitCommandGroup` / `rollbackCommandGroup` 包裹，即使回滚返回成功也要重新读取几何确认。

## 八、几条实用的几何判据

`references/layout.md` 把这些计算方法写成了固定步骤，Agent 每次都要按公式算，而不是凭感觉。

### 8.1 平行走线间距

两条平行直线，中心距为 `p`，线宽分别为 `w₁`、`w₂`，名义铜边间距：

```text
gap = p − (w₁ + w₂) / 2
```

例如两个并排焊盘中心距 0.50 mm、线宽 10 mil、间距要求 20 mil，可以算出大约只剩 9.69 mil 的间隙，根本放不下 20 mil 的要求。此时应该优先调整扇出方向、分层或布局；实在不行才提出**有边界的局部例外**，而不是偷偷把线宽降到 6 mil。

### 8.2 走线是否对准焊盘中心

对焊盘中心 `C` 和线段 `AB`：

```text
t = clamp(((C − A) · (B − A)) / |B − A|², 0, 1)
最近点 = A + t(B − A)
```

工具会分别报告：

- 焊盘中心到有限线段的距离（`finite`）；
- 到线段延长线的垂距（`lateral`）。

如果前者非零、后者接近零，说明线在轴线方向上是对的，但端点没到中心，还停在焊盘里。另外还要检查出线角度和焊盘长轴，避免“线过了中心但斜穿焊盘”。

### 8.3 过孔到焊盘

圆孔环外半径为 `r`，另一圆焊盘外半径为 `R`，铜边间距为“中心距 − r − R”。孔壁距离、孔心距离、铜边间距是三个不同的指标，报告时要分开写。同网络的过孔和焊盘也要查，尤其是焊盘旁的开窗过孔。

### 8.4 规则与例外

- 先读**当前实际启用**的规则：全局表、网络类、单网、区域及优先级，区分出厂默认、名字叫 default 的配置和被修改的活动表；
- 修改规则后要回读生效值，并用板上已知的临界位置检验；
- 例外必须写明对象、层、闭合边界、网络、放宽项、仍保持的约束和批准依据，范围只限必要扇出区域。

## 九、17 步返修案例

`references/case-study.md` 记录了一块双层采样板的真实返修顺序，隐去了项目标识、坐标和电气数值。它非常适合用来理解整个流程是怎么串起来的：

| 步骤 | 内容 | 关键检查 |
|------|------|----------|
| 1 | 接入 | 核对工程、板、当前标签 |
| 2 | 分区 | 采样侧、可触及侧、跨区器件 |
| 3 | 初次布通 | 封装、引脚、未连接脚、混合封装钢网开口 |
| 4 | 孔盘距离 | 先改生效间距表，再移孔 |
| 5 | 孔心对线 | 消除偏离主线的短支路，复核另一面 |
| 6 | 用户改图 | 暂停原操作，重新取网表和几何 |
| 7 | 统一线宽 | 分网络、分层、分分支统计 |
| 8 | 整理布局与删孔 | 识别缝合孔，检查回流和铜岛 |
| 9 | 补全连通 | 找出仍断开的旁路电容，补分支后重铺 |
| 10 | 排针丝印 | 按实际脚序和网络生成，正反面分别看 |
| 11 | 复核生效规则 | 用节距减半宽之和判断密脚区 |
| 12 | 局部例外 | 限定扇出边界，检查长线离开边界后的间距 |
| 13 | 发现漏存 | 重开后出现新飞线，按层/网络/宽度比较铜线覆盖 |
| 14 | 导线居中 | 分别算线段距离和延长线垂距 |
| 15 | 处理回滚 | 客户端可能合并线段，回滚后也要重读确认 |
| 16 | 残留泪滴 | 按层和对象类型确认选区，重建后复查引用 |
| 17 | 独立回读 | 规则、几何、连接、丝印、DRC 全部复验 |

其中第 13 步和第 16 步最值得注意：

- **漏存**：保存操作返回不代表内容一定持久化。重开后出现新飞线，要拿保存前的快照做双向几何差分，区分共线拆分和真正的缺口。
- **旧泪滴残留**：绑定走线的泪滴可能因为换 ID 或自动合并失去引用。某个 API 返回空不等于图形已删除，要在安全保存后重开，按坐标和层框选，用属性面板的对象类型过滤，确认数量和授权后再处理。

## 十、离线检查工具 `pcb_audit.py`

即使不启动 EDA，也可以用 Python 标准库对规范化 JSON 快照做检查。从 Skill 根目录运行：

```text
python -B scripts/test_audit.py
python -B scripts/pcb_audit.py after.json --reference before.json --unit mil
python -B scripts/pcb_audit.py reopened.json --unit mil --uniform --min-mil 10 --via endpoint --center U1.1
```

第一条运行内置的合成测试；第二条把 `after.json` 和预期几何 `before.json` 做双向比较；第三条演示同网线宽、最小线宽、过孔端点和对齐检查。

最小输入示例：

```json
{
  "unit": "mil",
  "Line": [
    {"primitiveId":"L1","net":"SIG","layer":1,"lineWidth":10,"startX":10,"startY":20,"endX":70,"endY":20}
  ],
  "Via": [{"net":"SIG","x":70,"y":20}],
  "p": {"U1":[{"net":"SIG","layer":1,"padNumber":"1","x":10,"y":20}]},
  "q": {"state":"passed","totalCount":0,"failedItems":0,"violations":[]},
  "rat": {"total":0},
  "Teardrop": [{"refs":["L1","PAD1"]}]
}
```

字段约定和参数：

| 字段 / 参数 | 说明 |
|-------------|------|
| `unit` | `mil` 或 `mm`，也可用 `--unit` 显式声明；缺少或冲突时拒绝猜测 |
| `Line` | 已布线直线数组，含 `net`、`layer`、`lineWidth`、起止坐标；线宽归一到小数点后六位 |
| `Via` | 过孔数组，允许为空；孔位保留五位小数 |
| `p` | 按位号分组的器件引脚全局坐标列表 |
| `q` / `rat` | 原生 DRC 与飞线结果 |
| `--reference` | 双向比较同网、同层、同宽直线段覆盖，可识别反向和共线拆分；同时查引脚网络集合和过孔位置 |
| `--tol-mil` | 几何容差，默认 `0.001` |
| `--uniform` | 检查同一网络是否只有一种线宽 |
| `--min-mil` | 对所有直线生效的最小线宽 |
| `--via report\|direct\|endpoint` | 过孔检查模式：仅统计 / 接受同网线端或中段 / 要求存在同网线端 |
| `--center U1.1` | 检查指定焊盘中心与最近同层同网有限线段的距离和延长线垂距，可重复 |

退出码含义：

- `0`：已执行项目未发现异常；
- `1`：发现差异或违规；
- `2`：参数或输入错误；
- `3`：没有异常，但部分证据缺失。

注意先看输出里的 `issue_counts`、`unavailable`、`reference_checked`，**不能把 0 当作完整制板放行**。这个脚本不计算完整铜皮、阻抗、安规、外形和全板间距，也不替代 EDA、CAM、网表或实物检查。

## 十一、跨 Agent 与跨 EDA

`references/portability.md` 定义了如何把任务映射到其他宿主和 EDA：

| 宿主能力 | 能做什么 |
|----------|----------|
| 只读图像 | 定位可疑点、描述测量方法；无法验证隐藏铜层或真实间距 |
| 只读文件 | 查能读取的几何和网络，明确哪些检查缺失 |
| 可编辑文件 | 生成候选修订，在独立载入后比较，不擅自覆盖并行编辑 |
| 在线 API 或 CLI | 在活动目标上分批编辑，记录每批预期与实际结果 |
| 图形界面 | 补足 API 缺失功能，操作前后读实时状态 |

适配 KiCad、Altium 等其他工具时，只使用当前环境支持的接口，不能照搬嘉立创的层号、命令或对象 ID。Skill 本身不安装 EDA、不启动服务，也不提供跨平台写板驱动。

如果 Agent 只能读取文件提示，可以把 `SKILL.md` 作为任务说明载入，并允许它按相对路径读取其他参考页。

## 十二、自己维护和发布

仓库已配置 GitHub Actions（`.github/workflows/release.yml`）：推送分支或 PR 时，在 Ubuntu 和 Windows 上运行测试并试打包；推送 `v*` 标签时自动创建 Release，上传发行 ZIP 和 `.sha256`。

本地发布前执行：

```text
python -B -X utf8 -m unittest discover -s scripts
python -B -X utf8 scripts/pack.py
```

`pack.py` 只收录 `install.py` 中 `FILES` 清单里的文件，生成 `dist/pcb-design-workflow-skill.zip` 与校验文件，解压后只有一个 `pcb-design-workflow/` 目录，其下直接包含 `SKILL.md`。发布包不包含 CI 配置、打包工具、实际工程或 API 离线包。

## 十三、注意事项与局限

1. **许可证不是 OSI 开源许可**。项目采用 [PolyForm Noncommercial License 1.0.0](https://github.com/CHJX2642/pcb-design-workflow/blob/main/LICENSE)：仅限非商业用途，允许附带许可条款修改和再分发，商业使用需另行取得权利人许可。Gitee 等平台可能把它显示成“其他”或自定义许可。
2. **不包含 EDA 与 API 离线包**。`easyeda-api` 需要联网从官方 Release 下载；没有客户端时只能用 `--skip-cli` 安装，Skip 掉的 CLI 验证要在报告里说明。
3. **涉及市电、可触及接口或安全功能时**，Skill 要求先识别一次侧、可触及侧、保护接地、功能地和跨隔离器件，记录电气间隙、爬电距离和绝缘要求。缺少安全依据时保留安全分区、标记未知，不会给出安全放行结论。
4. **不要把真实工程的网表、会话标识或凭据发到外部**。快照保存在工程私有工作区；通用 Skill 里也不应包含私有工程数据。
5. **AI 改板仍需人复核**。下厂、下单、通电之前，制造资料、实物装配和功能验证都要各自独立确认。

## 十四、总结

`pcb-design-workflow` 想解决的不是“让 AI 替你画板”，而是**让 AI 按一个可审计的工程流程协助改板**：

- 先读规则、算可行性，再动工具；
- 只改被授权的对象，小批次提交，随时能退；
- 每次改动都用保存后重开的实际几何验证；
- 报告里写清楚改了哪块板、证据来自哪个版本、还有什么没验证。

项目地址（欢迎试用和提 Issue）：

- GitHub：<https://github.com/CHJX2642/pcb-design-workflow>
- Gitee：<https://gitee.com/chjx2642/pcb-design-workflow>

如果你也在用 Claude Code，可以先看之前的 [Windows 安装 Claude Code 完整教程](/posts/install-claude-code-windows/)，安装好后再让 Agent 按这篇的方式把这个 Skill 装上即可。
