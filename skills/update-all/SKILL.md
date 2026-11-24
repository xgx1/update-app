---
name: update-all
description: 更新所有软件（源码项目 / 系统软件包 / 特殊配置与 DSH 插件源码）：调 update-app CLI（读取 applist.toml），读报错日志自动处理已知问题，需要用户拍板时停下询问并继续处理其他项，把新问题解法固化成 fixes.rules（下次 CLI 自愈，无需 AI）。支持 Arch Linux（pacman/yay + systemd）与 Windows（scoop + 计划任务）。触发词：更新所有软件、全部更新、跑一下 update all、更新一下所有东西、检查更新。
---

# update all —— 更新所有软件（源码项目 + 系统软件包 + 特殊配置/DSH 插件）· Arch Linux & Windows

## 何时使用

用户说「更新所有软件 / 全部更新 / 跑一下 update all / 更新一下所有东西 / 检查更新」等时使用。

## 平台分支（**先读这段**）

本技能同时支持 **Arch Linux** 与 **Windows**。正文以 Arch 为例；Windows 的每处差异集中在文末
的「[Windows 支持](#windows-支持)」整节。开始前先判定平台：

| 判定 | 平台 | 怎么读 |
|---|---|---|
| `uname -s` = `Linux`（含 WSL） | Arch Linux | 正文；文末有差异速记 |
| `$env:OS -eq 'Windows_NT'`（PowerShell）/ `process.platform === 'win32'` | Windows | 正文的**通用部分**（下方列出）+ 文末「Windows 支持」覆盖所有平台相关处 |

**两平台完全一致**（可直接照正文做）：CLI 子命令（`run` / `list` / `validate` / `self`，选项
`--config` / `--dry-run` / `--only` / `--timeout` / `--repo` / `--project`）；`applist.toml` 的
`[source.projects]` / `[special.items]` / `[fixes.rules]` 结构；status 语义
（`ok` / `fixed` / `skipped` / `needs_input` / `failed`）；标准流程「运行 → 读日志分类 → 处理
needs_input → 处理 failed → **固化 fixes.rules** → 汇总 → 收尾重启」。

**平台相关的只有五处**（Windows 的逐条替换见文末「Windows 支持」）：

| 主题 | Arch（正文） | Windows |
|---|---|---|
| 软件包管理 | pacman + yay（AUR）；`[scoop]` 关闭 | `scoop update *`（`[scoop] update_all = true`） |
| 路径根 | `~/projects/...` | `C:/Users/Admin/Project/...`（`~/projects` 是指向 `~\Project` 的 junction；该目录区分大小写） |
| CLI 入口 | `dotnet <current.json 里的 dll>` | 直接执行 `current.json` 里的 `.exe` |
| 命令 shell | `/bin/sh -lc` | `cmd.exe /d /c`（自定义 command 用 cmd 语法） |
| DSH 托管/重启 | systemd 用户服务 + 延时 `systemd-run` | 计划任务 `dsh-web` + `Stop/Start-ScheduledTask` |

## 配置从哪来：main 通用，windows / linux 各带一份 `applist.toml`

update-app 仓库（`github.com/xgx1/update-app`）**2026-10-15 起三分支**：

| 分支 | 内容 | 你在哪台机器用 |
|---|---|---|
| `main` | 通用部分：CLI + 本技能 + `scripts/` + 文档。**没有 `applist.toml`** | 改代码/技能/规则语义 |
| `windows` | `main` + Windows 版 `applist.toml`（scoop、`C:/Users/...`） | Windows：`git checkout windows` |
| `linux` | `main` + Arch 版 `applist.toml`（pacman/yay/uv、`/home/sx/...`） | Arch：`git checkout linux` |

**先确认自己在哪个分支**：`git -C <CLI 目录> branch --show-current` —— 不是 `windows`/`linux` 就
`git checkout <对应的那个>`，否则 `applist.toml` 根本不在工作区（`validate` 会报配置不存在）。
两个 OS 分支只比 `main` 多这一个文件，所以 `main` 的更新 `git merge main` 进自己分支永远不冲突。

## 一句话架构

**update-app** CLI（.NET 10）读取 `applist.toml`，执行三类更新并把逐项结果写成结构化 JSON；
本技能负责：跑 CLI → 读日志 → 分类处理 → 把新问题的解法固化成规则（下次 CLI 自己就能处理，
不再需要 AI）。CLI 位置：Arch `~/projects/update-app`；Windows `C:/Users/Admin/Project/update-app`。

## 更新逻辑（applist.toml 三类配置）

| 类别 | 配置 | 默认动作 |
|---|---|---|
| 源码型项目 | `[source.projects]`：本地源码目录 | `git -C <path> pull --ff-only`（可自定义 command / post_commands） |
| 系统/AUR 软件包 | Arch 没有 scoop；`[scoop]` 段保持 `update_all = false, apps = []`（无任务 no-op）。系统更新用 pacman、AUR 用 yay，推荐建模成 `[source.projects]` 自定义命令项（见「Arch 更新项模板」），或手动在终端执行 | `sudo pacman -Syu` / `yay -Sua`（模板见下） |
| 特殊配置 | `[special.items]`：如 DSH 插件源码（paths 单仓库或含多仓库的目录） | 逐路径 `git pull` + 可选后置命令（如同步技能到 `~/.dsh/skills`） |

## 前置检查

1. **配置文件**：`~/projects/update-app/applist.toml`（修改后请向用户确认再动）。
   该文件**已全部改为 Arch 路径**（2026-09-13 复核：表内 8 条路径全部存在），不再是 Windows 迁移残留。
2. **CLI 自举**：`~/projects/update-app/bin/current.json` 里的 `exe` 字段。
   - Arch 上 `exe` 指向的是 `update-app.dll`，运行方式为 `dotnet "<exe>" <命令>`（不是直接执行）。
   - 若 current.json 还是旧的 Windows `.exe` 路径（迁移残留），取 `bin/` 下最新时间戳目录里的 `update-app.dll`。
   - current.json 不存在或 dll 跑不动 → 按下方「自更新」重新发布一次。
3. **环境要点（本机实测）**：
   - **两份 dotnet 都带 SDK**：`~/.dotnet/dotnet`（**10.0.400**，dotnet-install 装的）与 `/usr/bin/dotnet`（10.0.112，pacman 的 `dotnet-sdk`）。
     `DotnetResolver` 在「PATH + `~/.dotnet/dotnet` + `/usr/bin/dotnet` + `/usr/share/dotnet/dotnet`」里挑 **SDK 版本最高** 的，
     所以落在 `~/.dotnet/dotnet`（`validate` 会显示 `[ok] dotnet: ~/.dotnet/dotnet`）。
     手动 `dotnet build/publish` 也用 `~/.dotnet/dotnet`，免得与 CLI 自己选中的那份不一致。
     ⚠ 2026-09-13 更正：本节原写「`/usr/bin/dotnet` 只有 runtime 没有 SDK」——pacman 装上 `dotnet-sdk` 后该判断已不成立。
   - update-app 用 `/bin/sh -lc` 执行所有配置命令（非交互、非常规 bash）：自定义命令**不要依赖别名/函数/交互提示**；
     `yay` 交互式确认在无 TTY 下会挂住直到超时 → 走 CLI 必须 `--noconfirm`，否则在终端手动跑。
   - 代理：clash-verge（mihomo）默认监听 `127.0.0.1:7897`；测连通用 `curl -x http://127.0.0.1:7897 -sI https://api.nuget.org` 之类。

## Arch 更新项模板（applist.toml，按需给用户确认后启用）

```toml
# scoop 段保持关闭：Arch 无 scoop，开着会报「scoop 不可用」
[scoop]
update_all = false
apps = []

# 系统更新（pacman）与 AUR 更新（yay）：锚点路径必须是真实存在的目录（CLI 会校验）
[[source.projects]]
name = "pacman 系统更新"
path = "/var/cache/pacman/pkg"
command = "sudo pacman -Syu --noconfirm"

[[source.projects]]
name = "yay AUR 更新"
path = "/var/cache/yay"
command = "yay -Sua --noconfirm"
```

- 把 pacman/yay 放进 applist.toml 后，一次 `run` 就能覆盖「系统 + AUR + 源码 + 特殊配置」，
  且失败仍走同一套 fixes.rules 自愈闭环；代价是 `--noconfirm` 不可见确认交互 → 建议启用前让用户拍板。
- 不想自动动系统包 → 保持模板不加，手动 `sudo pacman -Syu` / `yay -Sua` 即可（技能只负责源码与特殊配置）。

## 标准流程

### 1. 运行

```bash
BIN=~/projects/update-app/bin
DLL=$(jq -r .exe $BIN/current.json 2>/dev/null | grep '\.dll$')
[ -n "$DLL" ] || DLL=$(ls -1dt $BIN/2026*/ | head -1)update-app.dll
dotnet "$DLL" run --config ~/projects/update-app/applist.toml   # 可后台运行
```

常用子命令：`run`（执行）、`list`（看配置）、`validate`（校验路径/依赖）、`self`（自更新发布）；
选项：`--dry-run`（只预览）、`--only <关键字>`（只跑匹配项，如 `--only dsh` 只更新 DSH 插件源码）。

### 2. 读日志分类

结果在 `~/projects/update-app/logs/`：
- `latest.json` / `run-<时间戳>.json` —— 结构化摘要（`items[].status`）
- `latest.log` / `run-<时间戳>.log` —— 人类可读日志

逐项 status 语义：

| status | 含义 | 你的动作 |
|---|---|---|
| `ok` / `fixed` | 成功 / 规则自动修复成功 | 无需处理 |
| `skipped` | 已知问题按规则跳过 | 无需处理（可在汇总时提一句） |
| `needs_input` | 命中规则但需要用户拍板 | 提问，见第 3 步 |
| `failed` | 未命中规则，或修复后仍失败 | AI 处理，见第 4 步 |

### 3. 处理 needs_input

- 用 `ask_user_question` 一次问清（每题给选项，如「stash 后重试 / 跳过本次 / 手动处理」），
  **同时继续**处理其他 failed 项和整理剩余报告——不需要干等。
- 用户答复后按答复执行，再跑 `--only <name>` 验证该项变 ok/fixed。

### 4. 处理 failed（自动处理逻辑）

对每个 failed 项读它 Output：

1. **判断根因**：网络？路径？pacman/yay 包损坏？数据库锁？构建失败？git 冲突？WIP？
2. **可自动修 → 直接修**（例：网络设代理 `http://127.0.0.1:7897` 重试、清 pacman 锁 `sudo rm /var/lib/pacman/db.lck`、
   补依赖、清理锁文件），修完跑 `run --only <name>` 验证。验证通过后：
3. **固化规则（核心闭环）**：把解法写进 applist.toml 新增一条 `[[fixes.rules]]`：
   - `match` = 报错关键词正则（尽量精确到稳定子串）
   - `command` = 修复命令模板（可选，支持 `{name}` `{path}`；不写则只重试一次）
   - `retry = true`；需要拍板的语义用 `skip = true` 或 `ask_user = true` + `hint`
   - 再跑一次 CLI 确认该规则能把问题自动处理掉（fixed/skipped/needs_input），
     从此**这个软件的问题不再需要 AI 介入**。
4. **需要用户判断的** → 归入 needs_input 一起问。

### 5. update-app 自身出问题

- 现象：直接调 current.json 的 dll 报错/起不来；或 publish 失败。
- 处理：更新它本身 —— `git -C ~/projects/update-app pull`（有 remote 时），
  修代码 bug，然后 `dotnet "$DLL" self --repo ~/projects/update-app -c ~/projects/update-app/applist.toml`
  重新发布（会写入新的 current.json：Arch 上 `exe` 字段为 `update-app.dll` 路径），再重跑全流程。
- `self` 内部用 DotnetResolver 按「SDK 版本最高」自动选 dotnet（→ `~/.dotnet/dotnet` 10.0.400）；两份都没了才需重建，
  重建走 `sudo pacman -S dotnet-sdk`（extra 源）或用 dotnet-install 装回 `~/.dotnet`（后者版本更新，会被优先选中）。
- update-app 的 bug 修复记得 commit（有 remote 则 push）。

### 6. 汇总报告

按类别给出：成功/自动修复/skipped/待确认/失败 清单 + 下一步动作（哪些等用户回复、哪些建议调整配置）。

### 7. 收尾（标准动作）：重启 DSH 相关服务 —— 每次更新完成后都必须做

**重启是每次完整 run 的标准收尾，不是可选**：哪怕本次没有改 DSH 插件/MCP 配置，
源码仓库可能拉到了新代码（如 dsh-extensions）、pacman/yay 可能升级了服务的运行时依赖
（nodejs 等），重启服务才让这些更新真正生效。只有所有项的 needs_input/failed 都已按用户
拍板处理完、整体确认 OK 之后，才做这一步。**本流程只重启 DSH 相关 systemd 用户服务，
不要求重启系统**（内核等系统级更新后是否重启系统，由用户另行择机决定，与本次收尾无关）。

本机 DSH 由 **systemd 用户服务**托管（不是 PM2），服务在 `~/.config/systemd/user/`。
2026-09-30 实测清单（旧版只写「dsh-web + headroom-deepseek 两个」，已漂移，**别照抄旧清单**）：

| 单元 | 端口 | 说明 |
|---|---|---|
| `dsh-web.service` | :3080 | 生产页面（**当前对话就在这里**）→ 只能延时重启 |
| `dsh-web-dev.service` | :3081 | dev worktree 实例（`DSH_HOME=~/.dsh-dev`），2026-09-27 起重新上线 |
| `headroom-deepseek.service` | :8787 | **DSH 默认模型的流量就走这里**（`settings.yaml` 的 `baseURL`）→ 见下方重启注意 |
| `headroom-sensenova.service` | :8788 | SenseNova token-plan 代理 |
| `headroom-step.service` | :8789 | StepFun Step Plan 代理 |
| `laya-sidecar.service` | :8083 | 本地 Laya 决策模型（ROCm，约 7.8s 起，`/health` 应 200） |
| `codebase-memory.service` | :9749 | cbm 知识图谱 daemon（applist 的 uv 项自带重启它） |

已不存在：`headroom-scnet.service`、`headroom-siliconflow.service`、`:8790` 的 modelscope 实例
（SCNet 额度耗尽 HTTP 429 `Token Plan quota has been exceeded` 后连同代理一起清掉）。
语音输入（vinput）走 `headroom-deepseek` 的 :8787，链路与排障见技能 `fcitx-voice-input`。
核实命令：`systemctl --user list-units --type=service --state=running`。

顺序固定为「先体检 → 先撤走不受影响的 → 再发报告 → **最后才排程延时重启**」：

0. **先做一次缺库体检**（pacman 常出现「新依赖先装上、依赖它的包还没重建」，服务会在下次
   启动时炸在 `error while loading shared libraries`；详见下方「更新后缺库体检」）：
   ```bash
   systemctl --user --failed --no-pager          # 先看有没有服务在崩
   for f in /usr/bin/vinput-daemon /usr/bin/headroom ~/.local/bin/headroom \
            ~/.local/bin/codebase-memory-mcp ~/.dotnet/tools/find-work; do
     [ -e "$f" ] && { ldd "$f" 2>/dev/null | grep 'not found' && echo "^^ 缺库: $f"; }
   done
   ```
   （`~/.local/bin/python3`/venv 类入口自己带解释器，盯上面的 ELF 入口就够；2026-09-30 全绿。）
   有缺库就按「更新后缺库体检」节处置（只装重建版，**不要 `pacman -Sy`**）。
1. **再重启除 dsh-web 外的所有服务**并确认 active（不影响当前对话）：
   ```bash
   systemctl --user restart headroom-sensenova.service headroom-step.service laya-sidecar.service
   systemctl --user restart dsh-web-dev.service          # 先看 :3081 有无活跃连接（ss -tnp | grep :3081）
   systemctl --user restart headroom-deepseek.service    # ⚠ 见下，必须与健康检查同一条调用
   for u in headroom-deepseek headroom-sensenova headroom-step laya-sidecar dsh-web-dev; do
     printf '%-22s %s\n' "$u" "$(systemctl --user is-active $u.service)"; done
   curl -s http://127.0.0.1:8787/health | jq -c '{version,status,ready}'
   ```
   - **`:8787` 是本轮对话自己的模型通道**（`settings.yaml` 里 `agent-default-model.baseURL`），
     重启它会短暂切断模型请求。安全做法：把 `restart` 与「轮询 `/health` 直到就绪」放在**同一条
     阻塞的 bash 调用**里——bash 阻塞期间不会发出新的模型请求，等它恢复再继续，本轮就不会被打断。
     别把 restart 单独拆成一次调用、返回后再由模型决定下一步（下一个请求可能正好落在重启窗口里）。
     单元是 `Restart=on-failure`，起不来会自动重试；2026-09-30 实测 0.39.1 约 3s 就绪、本轮存活。
   - 升级 headroom 后按下方「headroom 手工冒烟」先验二进制，再动生产服务。
2. **再输出第 6 步汇总报告**——报告里必须写明：重启**已排程**、延迟多少秒、怎么取消、页面会
   自动恢复。
3. **最后排程 dsh-web 延时重启**（`<N>` 见下方选值）：
   ```bash
   systemd-run --user --collect --on-active=<N> --unit=dsh-restart-once \
     systemctl --user restart dsh-web.service
   ```

**为什么必须延时而不是同步重启**：`systemctl --user restart dsh-web.service` 是同步阻塞的，
执行的那一刻就把当前会话（含正在跑这条命令的 agent）一起杀掉——报告还没发出去就断线了。
`--on-active=<N>` 把重启交给一个**独立于本进程**的定时单元，延迟窗口内本进程照常工作。

**顺序是硬要求**：排程返回后，本流程**只剩一句话可说了**（即本轮最终回复）。重启后排程它的
agent 已经不存在，无法再补发任何内容。所以「报告完整发出 → 排程 → 结束本轮」是唯一安全顺序，
**排程后不要再发新一轮工具调用**（每个调用都在消耗延迟窗口）。

**`<N>` 怎么选**：给「排程返回 → 最终回复说完」留出余量。常规汇总报 **10** 秒足够；只有极短
的确认语时 5 秒也可以。别给 3 秒——长报告可能说到一半就被切断。

**排程后仍可取消**（实测可行，`--collect` 不影响取消）：
```bash
systemctl --user stop dsh-restart-once.timer
```
这是本设计在"自动"与"可控"之间的平衡点：默认自动重启，用户在延迟窗口内仍能反悔一次。

4. **恢复后验证**（需要用户/下一个会话执行，agent 已随重启消失）：页面刷新后能正常打开、
   `systemctl --user is-active dsh-web.service` 为 active；若发现插件功能缺失或启动报错，
   重点检查 `~/.dsh/profiles/web/package.json` 的 `link:` 依赖路径是否有效
   （见「已知问题速查」里 `link:` 依赖那一行）。

- **本机不支持 `systemd-run` 时**：放弃延时，改为报告完整发出后同步执行
  `systemctl --user restart dsh-web.service`，并告知用户会立即断线（这属于预期，不需要用户确认）。
- **页面没自动恢复 / token 已换（2026-09-20 实测）**：`?token=` **每次启动都是新发的、且一次性**——
  token 换成功后写入 cookie，再拿同一个 `?token=` URL 重复请求会 401（不是服务坏）。
  重启后取新地址：`journalctl --user -u dsh-web -n 20 --no-pager | grep -oE 'token=[^ ]+' | tail -1`。
  判活要带 cookie jar，否则永远 401：
  `curl -sL -c /tmp/j -b /tmp/j -o /tmp/p.html -w "%{http_code}" "http://127.0.0.1:3080/?token=<新token>"` → 期望 `200`。
  **插件树是否加载，别再找 `data-plugin="..."`（2026-09-30 起该标志已不存在，页面改成 manifest + bundle URL 了）**，
  改看这两条：① `grep -oE '"/plugins/\?\?[^"]+"' /tmp/p.html` 能列出各插件的 client bundle；
  ② `journalctl --user -u dsh-web --since <重启时刻> | grep -i 'plugin tree failed to load'` 为空。
  想确认某个插件**新版真的生效**（不只是重启成功），把它的 bundle 拉下来验新特征：
  ```bash
  U=$(grep -oE '"/plugins/\?\?@changfenhuang/dsh-genui/client\.js[^"]*"' /tmp/p.html | head -1 | tr -d '"' | sed 's/&amp;/\&/g')
  curl -sL -b /tmp/j -c /tmp/j "http://127.0.0.1:3080$U" -o /tmp/genui.js
  grep -c 'genui\.json' /tmp/genui.js    # 0.11.2 起才有的 standalone 导出特征；命中即新版已上线
  ```
  （2026-09-30 实测：重启后线上 bundle 670981 字节、含 `genui.json`/`standalone` → 重建的 0.11.3 已生效。）
  若 `200` 但仍打不开，检查 `systemctl --user is-active dsh-web.service`。
- **万一没拦住**（`stop` 晚了一步，服务已被重启）：页面恢复后立刻 `systemctl --user stop
  dsh-restart-once.timer`，并 `systemctl --user reset-failed dsh-restart-once` 清理单元残留。

### headroom 手工冒烟（uv 升级后、重启生产前）

`headroom-ai` 走 uv 升级后，先在没有流量的端口上验一遍新二进制，再动生产服务：

```bash
cd /tmp && env -i HOME="$HOME" PATH="$HOME/.local/bin:/usr/bin:/bin" LANG=C.UTF-8 \
  HEADROOM_PORT=8791 HEADROOM_HOST=127.0.0.1 HEADROOM_MODE=cache \
  HEADROOM_SAVINGS_PROFILE=coding OPENAI_TARGET_API_URL=https://api.deepseek.com \
  timeout 20 ~/.local/bin/headroom proxy > /tmp/headroom-smoke.log 2>&1 &
sleep 4; curl -s http://127.0.0.1:8791/health | jq -c '{version,status,ready}'
```

收尾（按端口取 pid，别用 `pkill -f`）：
```bash
p=$(ss -tlnpH 'sport = :8791' 2>/dev/null | grep -oP 'pid=\K[0-9]+' | head -1)
[ -n "$p" ] && kill "$p"; sleep 1; ss -tlnp | grep 8791 || echo "8791 已释放"
```

⚠️ **别加 `setsid`**：`setsid` 会把进程脱离出去，`timeout` 只能杀掉 setsid 自己，
真正的 headroom 会变成游离实例一直占着 8791（2026-09-30 实测留下过一个）。
冒烟实例本来就不需要脱离当前 bash 调用（健康检查在同一个调用里做）。

⚠️ **必须在干净环境里跑（`env -i`）**：DSH 的 bash 会话自带
`all_proxy=socks5://127.0.0.1:7897` 与 `no_proxy=localhost,127.0.0.1,::1,[::1]`，headroom 0.39.1
会分别炸在 `ImportError: Using SOCKS proxy, but the 'socksio' package is not installed` 与
`httpx.InvalidURL: Invalid port: ':1]'`。**这是测试环境的锅，不是二进制坏**——systemd 单元自己
清了 `ALL_PROXY`/`HTTP(S)_PROXY`，而 `NO_PROXY` 因 systemd 不继承根本传不进去。
2026-09-30 第一次冒烟就被这两个坑误判成「新版起不来」，用 `env -i` 复刻单元环境后 4s 就 healthy。

⚠️ **别用 `pkill -f '<含端口/环境变量名的字符串>'` 收尾**：`-f` 匹配整条命令行，
会连带匹配到你**自己这条 bash 调用**并把当前 shell 杀掉（2026-09-30 实测踩到两次，
表现为输出戛然而止 + `[killed by signal: SIGTERM]`）。用上面的按端口取 pid，或按 pid 精确 kill。
- 若 `systemctl --user` 报 `Failed to connect to bus`，先 `export XDG_RUNTIME_DIR=/run/user/$(id -u)`。

## DSH harness 大版本升级（0.1.x → 0.1.y；0.1.1-rc.2 → 0.1.5-rc.2 实证）

源码型项目里的 `deepseek-harness`（分支 `master`）在 applist.toml 中默认禁用；它**就是生产实例（3080）的代码**，
大版本跨越不能只 `git pull`（dev worktree/3081 曾于 2026-09-13 下线，**2026-09-27 起以
`dsh-web-dev.service` + `DSH_HOME=~/.dsh-dev` 重新上线**——升级时它是现成的隔离验证目标，
但仍建议用下方 /tmp 副本 + 备用端口的方式，别直接拿它在跑的状态当实验场），
按「源码升级 → 隔离冒烟验证 → 重建 → 报告后延时重启」走：

1. **升级源码**（旧进程在内存里继续跑，改文件本身不断线）：
   ```sh
   git -C ~/projects/MyAI/deepseek-harness fetch origin
   git -C ~/projects/MyAI/deepseek-harness merge origin/master
   # 冲突多来自本地定制提交 vs 上游重构（README / agent 预设 / pnpm-lock）；逐个人工定，别整边取
   ```
   - **大版本跳变后必须先 `pnpm run clean` 再 build**：旧 `lib/` 混新源码会报
     `[MISSING_EXPORT] "X" is not exported by ...`，那是陈旧产物不是代码 bug（见第 3 步重建）。
   - 旧会话日志（`SESSION_FORMAT_VERSION` 0 → 3）由 `packages/session/session-format-{v0-to-v1,v1-to-v2,v2-to-v3}`
     + `session-format/chain.ts` 流式迁移，不丢数据（本机最大会话 8.5MB，迁移无感）。
   - 改名/移动过该 worktree 的话，第 4 步重启前必须先跑「vendor 悬空链接重指」——否则生产直接进崩溃循环
     （2026-09-13 `master/`→`deepseek-harness/` 的实例）。

2. **隔离冒烟验证（关键，别跳过）**：拿新代码的构建产物 + 生产 profile 的**副本** + 备用端口起临时实例，
   在不碰 3080 的前提下把所有 profile 兼容问题暴露出来：
   ```sh
   rm -rf /tmp/dsh-verify && mkdir -p /tmp/dsh-verify/profiles/web
   cd /tmp/dsh-verify/profiles/web
   cp ~/.dsh/profiles/web/{package.json,cordis.yml,pnpm-workspace.yaml,cordis.patch.yml} .
   ln -s ~/.dsh/profiles/web/node_modules ./node_modules
   ln -s ~/.dsh/profiles/node_modules /tmp/dsh-verify/profiles/node_modules
   cp ~/.dsh/settings.yaml /tmp/dsh-verify/settings.yaml
   cd ~/projects/MyAI/deepseek-harness && source ~/.dsh/dsh-env.sh \
     && DSH_HOME=/tmp/dsh-verify node apps/cli/lib/bin.js web --port 3083 --no-open
   ```
   - 日志出现 `plugin tree failed to load: dsh: N entries did not activate` = 组合不兼容（下面第一条坑）。
   - 再用 Playwright 打开 `http://127.0.0.1:3083/?token=...` 看控制台：客户端插件报
     `missed the module table` 说明它仍引用旧平台包（下面第二条坑）。
   - **2026-09-12 这次升级就是靠它救的**：两次都提前拦下了会打挂生产的组合问题。

3. **重建**（重建不影响已加载的运行进程，只有重启才换代码；正式部署流程另见
   `deepseek-harness/.agents/skills/dsh-deploy-master`）：
   ```sh
   pnpm -C ~/projects/MyAI/deepseek-harness install --frozen-lockfile
   pnpm -C ~/projects/MyAI/deepseek-harness run clean && pnpm -C ~/projects/MyAI/deepseek-harness run build
   ```
4. **重启**：按第 7 步顺序（headroom-* → 报告 → 排程延时重启 dsh-web），用「报告 → 排程」而非
   同步重启，让升级报告完整留在会话里。

### 0.1.5 起的硬性坑（均已实证）

- **profile patch 里的 `sandbox-policy` 不能 `disabled: true`**：0.1.5 的 web-app bundle 新增
  `dsh-api-workspace-files` 与 `dsh-client-ui-deliverables`，二者硬 `inject: ['sandboxPolicy']`；
  禁用该行 → 启动即崩并进 systemd 重启循环（实测 NRestarts 24）。
  `sandbox-policy` 只承载「部署默认档位 + 工作区根」，本身不执行管控；执行层
  （`fs-sandbox` / `bash-sandbox`）仍可关闭。`tool-fs` / `tool-bash` 仅在
  `ctx.fs.sandboxMode !== undefined` 时才查策略，所以挂 `fs-local`（无围栏）时开 policy 不引入限制。
- **客户端插件平台模块表变了**：`@deepseek-ai/dsh-client-runtime/client` 已不存在；现行 seed 为
  `cordis` / `dsh-client-store` / `dsh-client-ui-slots` / `dsh-client-ui-primitives` /
  `dsh-client-ui-dockkit`（react 系列照旧）。自建客户端插件要改 import 来源 + 同步 tsdown 的
  `external` 清单，否则整页 `Failed to load plugins`。`PropsStore` 取代了旧 `hooks` 的 store 写法。
- **非 git 源码交付的插件升级法已作废（2026-09-13）**：原先针对 `_dsh_plugins_src/dsh-agent-teams`、
  `MemOS/apps/memos-local-plugin`、`dsh-web-ui/packages/dsh-remote-web-ui` 的 `npm pack` + `tar` 覆盖 + 
  `relink-plugin-deps.mjs` 补链流程，其对象与工具均已不存在——前两者改为 npm 交付（MemOS 更已彻底移除），
  dsh-web-ui 与 relink 脚本均已删除。现在 web profile 只剩 `link:` 源码插件（第三方克隆在
  `dsh-extensions/vendor/`，自研在 `dsh-extensions/plugins/`）与 npm 包两条路，按各自方式升级即可。

## link: 插件源码更新后的重建（pull ≠ 生效）

`[special.items]` 里那些 `link:` 插件的 `git pull` **只改源码**——运行时加载的是各仓库自己的
`lib/`（或 `dist/`）构建产物，不重建就还是旧版。两次实证：
2026-09-20 dsh-genui 从 0.10 拉到 0.11.1-preview.2、上游 ~60 个文件，而 `lib/client.js` 仍是
9月12日 的旧产物（258KB → 重建后 560KB）；2026-09-30 genui 0.11.1 → 0.11.3（`29c36e3..0cc64c9`，
带 0.11.2 的 standalone HTML 导出与若干修复），`lib/` 还停在 9-26。

判据：`ls -la <插件>/lib` 的时间戳是否早于本次 `git pull`；或 `package.json` 版本已变而产物没变。

重建（用插件自己的脚本，别手写 tsc/tsdown）：

```sh
cd ~/projects/MyAI/dsh-extensions/vendor/<插件>
pnpm install --frozen-lockfile   # 上游 lock 变了就必须先装
pnpm run build                   # 各仓脚本不同：genui=rm -rf lib && tsc && tsdown；evolve-modes=tsdown+归一化产物
```

- **Windows 上没有 `pnpm`**（PATH 里只有 scoop `nodejs-lts` 自带的 npm，`pnpm` 查无此命令，
  2026-11-07 实测 `pnpm : not recognized`）：直接跑仓内本地构建器
  `plugins\<插件>\node_modules\.bin\tsdown.cmd`（= `pnpm run build` 的等价物）。
  `node_modules` 已存在且 `git pull` 没改 `package.json`/lock 时，跳过 install 也行。
- **先核对 peer/engines 与 harness 版本兼容**再重建：`jq -r .peerDependencies package.json` 与
  `dsh --version`（2026-09-20：genui 允许 `^0.1.6-alpha.1`，本机 harness `0.1.6-alpha.2` → 兼容）。
- 成群重建时按仓库顺序来（`pnpm install` 会动各自 `node_modules`），别并行。
- 重建**不影响已加载的运行进程**，只有 dsh-web 重启后才生效 → 归入第 7 步的延时重启一起做，
  并在报告里说明「重建了什么、重启后生效」。
- `dsh-evolve-modes` 这类自研/自有 fork 若是**本地提交领先上游**（`git status -sb` 显示 `[领先 N]`），
  `git pull` 不动它，`fetch` 检测会报「上游无新提交」——指针与推送按 AGENTS.md 的 submodule 规矩单独处理。
- ⚠️ **submodule 路径 pull 完要落一条指针提交（2026-09-30 固化）**：`vendor/dsh-genui`、`dsh-toolkit`、
  `dsh-evolve-modes` 都是 `dsh-extensions` 的 submodule，fast-forward 之后父仓库会变成
  `M vendor/dsh-genui`。这个脏指针**会挡住下一次 `git pull --ff-only`**（报
  `Your local changes to the following files would be overwritten`，命中 WIP 规则降级成 needs_input，
  每次都要人工介入）。正确收尾：`git -C ~/projects/MyAI/dsh-extensions add vendor/dsh-genui &&
  git commit -m "chore(submodule): bump …"`（**只提交指针，别顺手把别人的本地提交一起推**——
  push 与否交用户拍板）。同仓 `plugins/` 下（如 `dsh-laya-router`）不是 submodule，源码改了要
  自己 `pnpm run build`，产物时间戳比对同样适用。

## 本机已知问题速查（Arch）

| 日志特征（match） | 处理 |
|---|---|
| `Could not resolve host` / `Failed to connect` / `unable to access` / `open git-upload-pack` | 网络问题，规则已跳过；可设代理 `http://127.0.0.1:7897` 后重试（clash-verge 默认端口） |
| `git push` 报 `Failed to connect` / `Connection was reset` | 先查代理：`ss -tlnp \| grep 7897`（或 `curl -x http://127.0.0.1:7897 -sI https://github.com`）；端口在听仍失败 = 代理上游问题，本地 commit 不受影响，等网络恢复后重试 push |
| `fatal: not a git repository` | 路径不是 git 仓库：确认路径 / `git init`，规则已 ask_user |
| `CONFLICT` / `Automatic merge failed` | 上游冲突：人工解决（保留双方改动），规则已 ask_user |
| `cannot pull with rebase: You have unstaged changes` / `Your local changes would be overwritten` / `Please commit your changes or stash them` | 仓库有 WIP：先 `git -C <path> status` 看改动，向用户确认 stash/commit/跳过，规则已 ask_user（git 的 rebase/merge 两种文案都已覆盖） |
| `failed to init transaction (unable to lock database)` / `database is locked` | pacman 锁残留：确认无 pacman 进程后 `sudo rm /var/lib/pacman/db.lck` 重试（可固化规则） |
| `invalid or corrupted package (PGP signature)` / `failed to commit transaction` | keyring 过期：`sudo pacman-key --refresh-keys` 或 `sudo pacman -Sy archlinux-keyring` 后重试 |
| `target not found` / `failed to synchronize all databases (unable to lock database)` / 镜像问题 | 换镜像 `sudo pacman-mirrors -c China`（或编辑 /etc/pacman.d/mirrorlist），重试；AUR 包不存在则确认包名 |
| `yay` 交互卡死超时 | 非 TTY 环境跑 `yay` 必须带 `--noconfirm`（与 ansible 无关的确认项会挂住）；要人工确认的在终端手动跑 |
| 构建报 net10 不支持 / 「找不到带 SDK 的 dotnet」 | 用了个没 SDK 的 dotnet 入口。本机两份都带 SDK（`~/.dotnet/dotnet` 10.0.400 优先于 `/usr/bin/dotnet` 10.0.112）；`validate` 应显示 `[ok] dotnet: ~/.dotnet/dotnet` |
| `[缺] scoop 不可用`（validate 警告） | 预期行为：Arch 无 scoop；保持 `[scoop] update_all=false, apps=[]`，警告不影响退出码 |
| 配置里路径报「不存在」（C:/...） | applist.toml 还是 Windows 迁移残留：按「Arch 更新项模板」改为 `~/...` 路径（需用户确认后改） |
| 配置里路径报「不存在」（`~/...` 路径，2026-09-20 起） | **配置漂移**：该插件/仓库已被删除或改名。已固化成 fixes.rule → `needs_input`，把漂移事实摆给用户拍板后改 applist.toml（权威是 `~/.dsh/profiles/*/package.json` 的 `link:` 目标）。实例：`dsh-drop-to-path` 被移除、`vendor/dsh-evolve-modes` 新挂 |
| 服务启动即崩：journal 里 `error while loading shared libraries: libXXX.so.N` + `status=127` | 系统升级把某个依赖的 **SONAME 换代**了（2026-09-18 实例：protobuf 36.0→36.1，`libprotobuf-lite.so.36.0.0` 消失，`vinput-daemon` 连崩三次；真正缺库的是**传递依赖** `libonnxruntime.so.1`，归属包 `onnxruntime-cpu` 当时还没重建）→ 按下方「更新后缺库体检」处置 |
| `swaync.service` 长期 failed（`start-limit-hit`），journal 反复 `An instance of SwayNotificationCenter is already running!` | **假失败，别修进程**：`~/.config/hypr/hyprland.lua` 的 `hl.exec_cmd("swaync")` 已由 WM 拉起实例并持有 `org.freedesktop.Notifications`，systemd 单元（`Type=dbus` + 同名 BusName）必然抢不到名字 → exit 1 → `Restart=on-failure` 打满 `StartLimitBurst` → `start-limit-hit`。正确处置是关掉冗余单元：`systemctl --user disable --now swaync.service && systemctl --user reset-failed swaync.service`（2026-09-20 已修：单元 `MainPID=0`，停它不会碰 WM 那个实例）。验活：`busctl --user list | grep org.freedesktop.Notifications` 应仍由 WM 的 swaync 持有，再 `notify-send` 投一条实测链路。两种拉起顺序都收敛到同一个 daemon，所以这只产生假失败、不会真断通知。注意 `preset: enabled`——跑过 `systemctl --user preset` / `enable --all` 会把它重新启用，届时按本行再关一次 |
| ⚠️ 清理工作区前必须先查 `~/.dsh/profiles/*/package.json` 的 `link:` 依赖 | 当前 6 条 `link:` 目标是（2026-09-20 核对）：`dsh-extensions/vendor/{dsh-genui,dsh-toolkit,dsh-evolve-modes}`（第三方克隆，2026-09-13 由 `_dsh_plugins_src/` 迁入；`dsh-drop-to-path` 同日已删）、`dsh-extensions/plugins/{dsh-sidebar-taskbar,dsh-task-manager,web-dsh-web-extension}`（自研）。它们是 web profile 的**运行中插件源码**（bundle 依赖），不是研究残留——误删会导致下次 dsh-web 重启加载失败。**⚠️ pull 只是刷新源码**：这类插件加载的是各仓库自己的 `lib/`/`dist/` 构建产物，`git pull` 后不 `pnpm build` 则运行行为仍是旧版（2026-09-20 dsh-genui 0.10→0.11.1-preview.2 实测：lib/client.js 还是 9月12日 的旧产物）。**已退役、不必再保留的旧路径**：`_dsh_plugins_src/MemOS`、`_dsh_plugins_src/dsh-agent-teams`（改 npm 交付）、`_dsh_plugins_src/` 与 `rider-skills/` 两个一级目录（已并入 `dsh-extensions/vendor/`）、`dsh-web-ui`、`dsh-extensions-dev`、`vendor/dsh-drop-to-path`。误删恢复：按 `npm view <pkg> repository.url` 或 GitHub 搜索克隆回上表原路径，再 `pnpm install` |
| `plugin tree failed to load: dsh: N entries did not activate`（含 `pending (waiting for service: sandboxPolicy)`） | profile patch 把 `sandbox-policy` 关掉了：0.1.5 起必须挂载（见「DSH harness 大版本升级」节）。改 `~/.dsh/profiles/web/cordis.patch.yml` 注释掉该 disabled 行后重启 dsh-web |
| 页面 `Failed to load plugins` + 控制台 `require("@deepseek-ai/dsh-client-…") missed the module table` | 自建客户端插件还在引用旧平台包：改 import 到现行 seed（`dsh-client-store` 等）并同步 tsdown `external`，`pnpm build` 后刷新页面 |
| dsh-web 反复重启（`systemctl --user show dsh-web -p NRestarts` 很大） | 先看 `journalctl --user -u dsh-web -n 60`：多半是插件树 pending / patch 语法错误。**别让它在崩溃循环里放着**——每 3s 重试一次；修好 patch 后按第 7 步排程延时重启（先说明修了什么，再让重启发生） |
| dsh-web 崩溃重启循环 + `Cannot find package '@deepseek-ai/…' imported from …/dsh-extensions/vendor/…`（`plugin tree failed to load`） | **自开发检出改名/移动过**：`dsh-extensions/vendor/*/node_modules` 里指向旧 worktree 的绝对符号链接悬空（2026-09-13 `master/`→`deepseek-harness/` 断 23 条）。修复：跑下方「vendor 悬空链接重指」→ 再按第 7 步排程延时重启 dsh-web；applist.toml 已固化成 fixes.rule，下次命中自动修。预防：改名/移动后先重指、确认 `find ~/projects/MyAI/dsh-extensions -xtype l` 为空再重启 |
| 定时单元在开机补跑时 **core dump / ABRT**（`status=6/ABRT`，`coredumpctl` 里只有裸 `abort ← libcoreclr` 栈、没有托管异常文本） | **先找该单元的 `StandardError=` 重定向文件，别只信 coredumpctl**：`systemctl --user cat <unit>` 看一眼，.NET 的 `Unhandled exception. …` 全文在那里（2026-09-30 `find-work-promo-publish` 实例：托管栈完整躺在 `~/.cache/find-work/promo-publish.log`，指向 Playwright `connect ECONNREFUSED 127.0.0.1:9222`）。这类「开机补跑必崩」多半是**前提服务没起**：被依赖方是 `systemd-run` 起的 **transient** unit（重启即消失，`After=` 对它无效）→ 修法是给单元加 `ExecStartPre` 显式拉起（幂等），并给 CLI 加顶层兜底 catch 免得再变 core dump |
| 两个定时单元抢同一个 Chromium 持久化 profile → 后启动的 `Failed to create …/SingletonLock: 文件已存在 (17)` 后 exit 1（`modelscope-daily` × `modelscope-skill-publish`，2026-09-30） | 平时时间表错开，**开机补跑时两个 `Persistent=true` timer 会几乎同时到期**才撞上。修法：两个单元都先取同一把 `flock %t/<name>.lock …`（等待方用 `-w`，配套放宽 `TimeoutStartSec`），后者排队而不是抢锁；已落成 drop-in（`~/.config/systemd/user/modelscope-*.service.d/10-profile-mutex.conf`）。注意「清残留 SingletonLock」的 ExecStartPre 只清**死 pid**，对活着的实例正确地不动手，救不了这种撞车 |
| AUR 包长期「不更新」：`yay -Sua` 每轮 no-op、应用界面版本号停旧（2026-10-14 `motrix-next-bin` 3.9.9 实例） | **上游改名换包，`-Sua` 结构上发现不了**：AUR 无跨包 `replaces` 链接，旧包版本号被冻结 ⇒ 永远没有版本差可做。诊断三步：① `pacman -Qi <包>` 看安装日期；② AUR RPC `info?arg[]=<包>` 看 `LastModified`；③ 跟 GitHub 仓库 301 重定向找新仓库（`AnInsomniacy/motrix-next` → `rayburst`，AUR 对应 `rayburst-bin` 4.0.1）。解法：`yay -S <新包>`（本例还拉了 AUR `aria2-next` 作引擎）+ 迁移数据/配置目录（Tauri identifier `com.motrix.next` → `dev.aninsomniacy.rayburst`：`cp -a` 两份目录、改 `engine/aria2.conf` 里的绝对路径）+ 单元改名 `motrix-next.service` → `rayburst.service`。**副产品教训**：`systemctl stop` 前先确认没有孤儿子进程占着端口——`KillMode=process` 只杀主进程，引擎会留在死 cgroup 里继续监听（新单元已改 `KillMode=mixed`） |

### AUR 升级后重启运行中的应用（2026-10-14 落成）

`yay`/`pacman` 只换磁盘文件，运行中的 GUI/常驻进程仍旧代码：clash-verge 升级后会一直显示旧版本直到下次登录（pacman 安装脚本自己也提示要重启）。applist.toml 的「yay AUR 更新」项已挂后置命令 `bash /home/sx/projects/update-app/scripts/post-aur-restart.sh`：

- 判据：**二进制 mtime 晚于进程启动时间**（`/proc/<pid>` 的 mtime）⇒ 该进程是升级前起的，需重启。降级/同内容重装会误判成陈旧，代价只是多重启一次。
- 处理对象：用户单元 `rayburst`（下载器；`KillMode=mixed` 保证引擎子进程一起换）、`clash-verge` GUI（杀掉后用原进程环境 `setsid -f` 拉起——复用 `/proc/<pid>/environ` 的 DISPLAY/WAYLAND/DBUS）、系统单元 `clash-verge-service`（`sudo -n` 重启）。
- 退出码 0=就绪（含「无需重启」），1=有应用没拉起来（update-app 会把这行标成失败项）。`verge-mihomo` 核心由 `clash-verge-service`（ppid=1）持有，杀 GUI 不会断代理。

### 更新后缺库体检（SONAME 换代类故障）

**症状**：某个 systemd 服务/程序在升级后启动即崩，journal 里是
`error while loading shared libraries: libXXX.so.N: cannot open shared object file`
（`status=127`）。原因不是包损坏，而是 **Arch 升级了某个库并换了 SONAME**，而依赖它的包
（常是 AUR / archlinuxcn 的包，或当时仓库还没重建的包）还链着旧名字。**这类故障不会出现在
update-app 的失败清单里**——升级本身是成功的，炸的是下次启动。

**定位三步**（以 2026-09-18 的 vinput 为例，实测有效）：

```bash
# 1) 谁缺库（注意：缺的常常不是直接被依赖的那层，而是传递依赖）
ldd /usr/bin/vinput-daemon | grep 'not found'          # → libprotobuf-lite.so.36.0.0 => not found
# 2) 在一度依赖里找「谁还在要旧 SONAME」
ldd /usr/bin/vinput-daemon | awk '/=>/ {print $3}' | while read -r p; do
  [ -f "$p" ] && readelf -d "$p" 2>/dev/null | grep -q 'libprotobuf-lite.so.36.0.0' && echo "要旧 SONAME: $p"
done                                                     # → /usr/lib/libonnxruntime.so.1
# 3) 找归属包 & 本地版本
pacman -Qo /usr/lib/libonnxruntime.so.1                  # → onnxruntime-cpu 1.29.0-2
```

**修复**：装该包的**重建版**，且**只装这一个包**（`pacman -U` 单包升级，绝不用 `pacman -Sy`
——那会造成部分升级，把问题扩大）：

```bash
# ① 读仓库最新索引（写到 /tmp，不碰本地 pacman 数据库）
curl -sL -o /tmp/extra.db.tar.gz https://geo.mirror.pkgbuild.com/extra/os/x86_64/extra.db.tar.gz
mkdir -p /tmp/extra && tar -xzf /tmp/extra.db.tar.gz -C /tmp/extra
grep -A1 -E '^%(VERSION|BUILDDATE|FILENAME)%' /tmp/extra/onnxruntime-cpu-*/desc   # 看有没有 pkgrel+1 的重建版
# ② 下载 → 验 SHA256 → 单包升级
curl -sL -o /tmp/pkg.tar.zst https://geo.mirror.pkgbuild.com/extra/os/x86_64/onnxruntime-cpu-1.29.0-3-x86_64.pkg.tar.zst
grep -A1 '^%SHA256SUM%' /tmp/extra/onnxruntime-cpu-1.29.0-3/desc | tail -1          # 与 sha256sum 结果比对
sudo pacman -U --noconfirm /tmp/pkg.tar.zst
# ③ 复验：缺库消失 + 服务能起
ldd /usr/bin/vinput-daemon | grep 'not found' || echo "OK"
systemctl --user restart vinput-daemon && systemctl --user is-active vinput-daemon
```

archlinuxcn 的包同理，把索引换成 `https://repo.archlinuxcn.org/x86_64/archlinuxcn.db.tar.gz`、
镜像目录换成 `https://repo.archlinuxcn.org/x86_64/` 即可（`fcitx5-vinput`、`sherpa-onnx` 都在这里）。
**判断重建版够不够新**：比较它的 `%BUILDDATE%` 是否晚于肇事库的升级时间（`grep <库名> /var/log/pacman.log | tail`）。

**全盘扫描（可选，注意噪音）**：

```bash
for f in /usr/bin/* /usr/lib/*.so /usr/lib/*.so.*; do
  [ -f "$f" ] || continue
  ldd "$f" 2>/dev/null | grep -q 'not found' && echo "缺库: $f → $(ldd "$f" 2>/dev/null | grep 'not found' | head -2 | tr '\n' ' ')"
done
```

本机基线里本来就有约 20 条噪音（`libQt5*.so.5`、`libclang*.so.22.1`、`libgd.so.3` 之类——
**可选依赖从未安装**，不是故障）。判断标准是「本次升级后**新出现**的条目」，或直接盯自己要用的
那几个二进制（`/usr/bin/vinput-daemon`、`~/.local/bin/headroom`、`/usr/bin/fcitx5`…）。

### vendor 悬空链接重指（自开发检出改名/移动后的固定动作）

把 `dsh-extensions` 下曾指向旧 worktree 的悬空绝对符号链接，按「剩余路径 + 目标存在」重指到
当前 `deepseek-harness` checkout（幂等，可反复跑）：

```sh
find ~/projects/MyAI/dsh-extensions -xtype l -print0 |
while IFS= read -r -d "" l; do
  t=$(readlink "$l") || continue
  case "$t" in
    ~/projects/MyAI/*/*)
      rest=${t#~/projects/MyAI/}; rest=${rest#*/}
      [ -e "~/projects/MyAI/deepseek-harness/$rest" ] \
        && ln -sfn "~/projects/MyAI/deepseek-harness/$rest" "$l" && echo "relinked: $l";;
  esac
done
```

⚠️ **别拿 `dsh --profile web --dump-config` 当唯一验收**（2026-09-13 实测踩到）：它只组合配置树、
**不 import 插件模块**，悬空链接照过不误——当时输出 54 个条目、0 报错，看着完全正常，而故障
只在**真正加载插件**那一刻（即 `dsh-web` 启动）才暴露。路径变更类的验收顺序固定为：
① `find ~/projects/MyAI/dsh-extensions -xtype l` 输出为空 → ② `dump-config` 组合成功 →
③ 才按第 7 步排程 dsh-web 延时重启（报告先发，避免修复说明被同步重启一起杀掉）。

## 固化原则（硬性要求）

- 每次 AI 解决一个**新的** failed 问题并验证通过后，**必须**把可复现的解法固化进
  `applist.toml [fixes.rules]`（或必要时改 update-app 代码/文档），保证下次不再需要 AI——
  这正是需求第三点的闭环。
- 修复命令严禁破坏用户的 WIP/本地改动；需要取舍时一律 ask_user。
- 涉及「自动跑 `sudo pacman -Syu` / `yay -Sua`」这类影响全系统的更新项，启用前必须先让用户拍板。

## 交接给用户的修改点

修改过 `applist.toml`（新增/调整规则或更新项）时，在汇总里明确列出，并说明每条新规则的作用。

## Windows 支持

> 本节是 Windows 上运行本技能所需的全部差异；未提到的按正文通用部分执行。
> 参考配置：Windows 版 `applist.toml` 在**仓库的 `windows` 分支**上（工作分支就 checkout 它；
> 2026-10-15 前的 `applist.arch-linux.toml` 副本已删——Arch 配置现在是 `linux` 分支的 `applist.toml`）。
> 规范路径：`APP=C:\Users\Admin\Project\update-app`、
> `WS=C:\Users\Admin\Project\MyAI`、`DSH_HOME=%USERPROFILE%\.dsh`。
> `~/projects` 是指向 `~\Project` 的 junction，且 `Project` 目录**区分大小写**——路径统一写
> `C:/Users/Admin/Project/...`（正斜杠，避免 TOML 反斜杠转义）。

### W1. applist.toml（Windows 形态）

```toml
[general]
log_dir = "logs"
bin_dir = "bin"
timeout_seconds = 1800

[scoop]                 # Windows 的「系统级更新」
update_all = true       # → scoop update *
apps = []

[[source.projects]]
name = "update-app"
path = "C:/Users/Admin/Project/update-app"

[[special.items]]
name = "dsh 插件源码"
paths = ["C:/Users/Admin/Project/MyAI/dsh-extensions"]

[[special.items]]
name = "第三方插件上游检测（只 fetch，不改工作区）"
paths = [
  "C:/Users/Admin/Project/MyAI/dsh-extensions/vendor/dsh-genui",
  "C:/Users/Admin/Project/MyAI/dsh-extensions/vendor/billion-context",
]
command = "git -C {path} fetch -q origin && git -C {path} rev-list --count HEAD..FETCH_HEAD"

# 技能子模块（父仓 pull 不会动 submodule，也不会补 ~/.dsh/skills 软链）
[[special.items]]
name = "技能子模块更新"
paths = ["C:/Users/Admin/Project/MyAI/dsh-extensions"]
command = "pwsh -NoProfile -File C:/Users/Admin/Project/update-app/scripts/update-skills.ps1 -Repo C:/Users/Admin/Project/MyAI/dsh-extensions"
```

- **技能更新必须单独配一项**：`dsh-extensions/skills/<分组>` 是 submodule，`[special.items]` 里那条
  「dsh 插件源码」只 `git pull` 父仓，技能内容与 `~/.dsh/skills` 软链都不会变。`scripts/update-skills.ps1`
  做三件事：`git submodule update --init --remote -- skills`（只碰 skills/，vendor/ 保持只检测）→
  指针有变化就在父仓**本地提交**（不 push；脏指针会挡住下一轮父仓 `pull --ff-only`）→
  `install-skill.sh` 重建软链。脚本**不加 `--recursive`**：`rea` 的三级子模块含 Windows 非法文件名
  （`unblob` 测试样本），递归会让整次更新 fatal。
- 权威文件：`C:\Users\Admin\Project\update-app\applist.toml`。本机第三方 vendor **只有**
  `dsh-genui` 与 `billion-context`（**没有** `dsh-toolkit` / `dsh-evolve-modes`）。
- `[fixes.rules]` 保留通用规则（网络 / 非 git / 路径漂移 / 冲突 / WIP）即可；pacman/yay 那几条
  在 Windows 不会命中，可留可删。

### W2. 运行 CLI

Windows 上 `current.json` 的 `exe` 是 **`.exe`**，直接执行（Arch 上则是 dll，需 `dotnet`）：

```powershell
$APP = "$env:USERPROFILE\Project\update-app"
$exe = (Get-Content "$APP\bin\current.json" -Raw | ConvertFrom-Json).exe
& $exe run      --config "$APP\applist.toml"
& $exe list
& $exe validate
```

### W3. .NET / dotnet

- 系统 `dotnet` = **10.0.401**（`C:\Program Files\dotnet`，来自 `winget install Microsoft.DotNet.SDK.10`）。
- ⚠️ **两个用户级环境变量会被 scoop 的 `versions/dotnet9-sdk` 反复写回**（它的 manifest 有
  `env_set = { DOTNET_ROOT = "$dir", MSBuildSDKsPath = "$dir\sdk\$version\Sdks" }`）：
  - `DOTNET_ROOT` → scoop 的 .NET 9 root。**apphost 优先用它**，于是 `update-app.exe` 直接起不来：
    `You must install or update .NET to run this application. … Framework 'Microsoft.NETCore.App' version '10.0.0' … .NET location: C:\Users\Admin\scoop\apps\dotnet9-sdk\current`
    （注意 `dotnet --version` 仍是 10.0.401——PATH 里 `C:\Program Files\dotnet` 在最前，所以**光看 `dotnet --version` 查不出这个坑**。）
  - `MSBuildSDKsPath` → .NET 9 的 Sdks，会让 `dotnet build` 报 `NETSDK1045 ... 不支持面向 .NET 10.0`。
  **根因**：scoop 的 `versions/dotnet9-sdk` manifest 用 `env_set` 写这两个变量——所以每次
  `scoop update`/`scoop reset` 都会把它们改回 .NET 9，**修了还会复发**。
  **2026-10-15 已根治**：`scoop uninstall dotnet9-sdk`（用户拍板；`C:\Program Files\dotnet` 自带
  SDK 9.0.317 + 运行时 9.0.19，那份纯冗余）。卸载时 scoop 把两个变量一并移除，现在
  `[Environment]::GetEnvironmentVariable('DOTNET_ROOT','User')` 为**空值**——apphost 走注册表默认
  位置 `C:\Program Files\dotnet`，正常。
  同日把 .NET 升到最新正式版 **10.0.402**：winget（`Microsoft.DotNet.SDK.10`，装进 `C:\Program Files\dotnet`）
  与 scoop（`main/dotnet-sdk`，`scoop update *` 顺带升到 10.0.402）**两条通道都到位**。
  ⚠️ scoop 的 `main/dotnet-sdk` 仍在，它的 manifest 同样有 `env_set`：若某次 scoop 更新后
  `DOTNET_ROOT` 又出现，值是 scoop 那份 dotnet-sdk 的 root——**那是 .NET 10，无害**，不必清。
  只有在它指向 .NET 9（或 .NET 9 包被重新装上）时才按上面的命令改回。
  应急修法（若 CLI 又起不来）：
  ```powershell
  [Environment]::SetEnvironmentVariable('DOTNET_ROOT','C:\Program Files\dotnet','User')
  [Environment]::SetEnvironmentVariable('MSBuildSDKsPath',$null,'User')
  $env:DOTNET_ROOT = 'C:\Program Files\dotnet'            # 当前会话（每次 pwsh 调用都要重设）
  Remove-Item Env:MSBuildSDKsPath -ErrorAction SilentlyContinue
  ```
  验证：`& $exe validate` 应显示 `[ok] dotnet: C:\Program Files\dotnet\dotnet.exe`。
  **CLI 起不来时 fixes.rules 帮不上忙**——它跑不起来就没机会匹配规则，只能按本节手动修。
  （update-app 的 `ProcessRunner` 对子进程也会剥掉 `MSBuildSDKsPath`，CLI 内部构建不受影响。）

### W4. 命令语法（cmd，不是 sh）

自定义 `command` 由 `cmd.exe /d /c` 执行：可用 `&&` / `|` / `>`；**不要**用 bash 的 `$(...)`、
`[ ]`、`sh -lc`。示例见 W1。

### W5. `self` 自更新

- `self` = `git pull` + `dotnet publish` → `bin\<时间戳>\`，并写 `bin\current.json`。
- ⚠️ 若当前正从 `bin\Release\net10.0\update-app.dll` 运行，publish 会因该 dll 被自身锁定而
  失败（`MSB3027` / `MSB3021 ... being used by another process`）。做法：把 Release 产物**拷到
  临时目录**再从那里跑 `self`，或先结束占用进程。
- `git pull` 要求工作树干净：现在工作分支是 `windows`（`applist.toml` 跟着它走，不再与 `main`/Arch 版
  抢同一个文件），所以配置改动**不再造成分叉**。`windows` 分支须有 upstream（`git push -u origin windows`
  设过即可），否则 `git pull --ff-only` 会报「no tracking information」→ 未命中规则变 failed。
  通用部分（CLI/技能）更新：`git fetch origin && git merge origin/main`。

### W6. DSH 托管与收尾重启（取代正文第 7 步）

Windows 没有 systemd；生产 `dsh-web` 由**计划任务**托管，启动脚本
`%USERPROFILE%\.dsh\dsh-web-launch.ps1`，日志 `%USERPROFILE%\.dsh\dsh-web.log`（UTF-16，用
`Get-Content` 读）。

```powershell
Get-ScheduledTask -TaskName dsh-web | Select-Object TaskName,State
Stop-ScheduledTask  -TaskName dsh-web
Start-ScheduledTask -TaskName dsh-web          # 收尾重启
```

- **重启会打断当前对话**（若你正跑在 dsh-web 内）：Windows 没有 Arch 的 `systemd-run --on-active`
  延时机制，做不到「排程后本进程自然结束」。安全顺序仍是「汇总报告完整发出 → 再重启」，只是重启
  那次调用会切断自己，属预期。需要保留报告时，可先用一次性计划任务/`Start-Job` 延时，但简单场景
  直接「报告 → 重启」即可。
- **地址 / token**：每次启动新发、**一次性**；用一次后写 cookie，再用同一个 `?token=` 会 401（正常）。
  取新地址：
  ```powershell
  Get-Content "$env:USERPROFILE\.dsh\dsh-web.log" -Tail 40 | Select-String 'token='
  ```
  健康检查：裸访问 `http://127.0.0.1:3080` 期望 **401**；带 `?token=` 的地址期望 200/303。

### W7. 第 0 步「缺库体检」在 Windows 不适用

无 pacman SONAME 换代问题。改为：

```powershell
& $exe validate
Invoke-WebRequest -UseBasicParsing http://127.0.0.1:3080 -MaximumRedirection 0 -ErrorAction SilentlyContinue
```

### W8. Windows 已知问题速查

| 日志特征 | 处理 |
|---|---|
| `You must install or update .NET to run this application … .NET location: …\scoop\apps\dotnet9-sdk\current` | `DOTNET_ROOT` 被 scoop dotnet9-sdk 写回：按 W3 重指到 `C:\Program Files\dotnet`（`dotnet --version` 查不出，apphost 只看 `DOTNET_ROOT`） |
| `NETSDK1045 ... 不支持面向 .NET 10.0` | `MSBuildSDKsPath` 残留指向 .NET 9：按 W3 清除 |
| `MSB3027` / `MSB3021 ... being used by another process`（self publish） | 从副本运行 `self`（W5） |
| 路径「不存在」（`C:/...`） | 配置漂移，或误用了 Arch 版 applist；核对实际目录，权威是 `WS/deepseek-harness`、`WS/dsh-extensions`（第三方只有 `vendor/dsh-genui`、`vendor/billion-context`） |
| `scoop` 命令不可用 | 在 PowerShell 里确认 `scoop --version`；缺则重装/修 PATH |
| `Could not resolve host` / `unable to access` | 网络 / 代理：设 `$env:HTTP_PROXY`、`$env:HTTPS_PROXY` 后重试（规则已 skip） |
| `fatal: not a git repository` / 冲突 / WIP | 同正文，规则已 ask_user |
| `install-skill.sh` 报 `ln: failed to create symbolic link …: Not a directory`，或 `~/.dsh/skills` 下出现**真实目录**（不是软链） | 调 `install-skill.sh` 时没设 `MSYS=winsymlinks:nativestrict`：MSYS 的 `ln -s` 在 Windows 上会静默**复制目录**。修法：`MSYS=winsymlinks:nativestrict ./install-skill.sh --force`（真实目录先备份到 `~/.dsh/skill-backups/`），并清掉复制出来的临时目录 |
| 每轮都「重指 update-all」且 `ln` 报错 | `~/projects` 是指向 `~/Project` 的 junction：`readlink -f` 解析出真实路径，与字面量比必然不等。`install-skill.sh` 已改为两边都取物理路径再比（`pwd -P`） |
| `scoop update` 报 `error: Pulling is not possible because you have unmerged files` + `scoop status` 报 `Error parsing JSON at '…\bucket\<app>.json'` | 某个 bucket 停在**中断的 rebase/merge**（本例 nonportable：`unity-hub-np.json` 三方冲突）。修法：`git -C ~/scoop/buckets/<bucket> rebase --abort` → `fetch` → `reset --hard origin/master`（本地那个「改 hash」提交是浮动的下载链接哈希，上游也会反复过期，丢掉即可） |
| `scoop status` 显示有新版本但本次 `scoop update` 没升（nodejs-lts/uv/pwsh/wechat/pixpin） | **进程占用**：scoop 检测到 `Running process detected` 就不升。关掉对应程序（nodejs-lts 是 DSH 自己，pwsh 是当前 shell，别在本轮杀）后单独 `scoop update <app>` |
| `Checking hash of …` 变成 `ERROR Hash check failed!`，且前面几行是 `Access to the path 'C:\Users\Admin\scoop\cache\<app>#<ver>#…'` / `is denied`（连 `Get-Acl`、`Remove-Item` 也 denied，文件能被列目录但读不了，重启前一直这样） | **scoop 缓存里的下载件被锁死**（2026-11-24 实测：14 个待升级应用里 8 个卡在这，多由 aria2 多线程下载留下）。不要试图删它们（照样 denied）。两条一起来：① `scoop config aria2-enabled false`（内置下载器没这问题）；② `scoop config cache_path <临时目录>`（**键名是下划线** `cache_path`，写 `cache-path` 静默不生效 —— 旧缓存文件就不再被 `Loading … from cache` 命中，会重新下载；升级完 `scoop config rm cache_path` 还原）。锁死的旧文件留在原 cache 目录，重启后自会可删，别为它清目录 |
| 从「非 scoop 安装」迁移到 scoop/winget 时，`scoop install` 在**卸载完成后**才报 `is not valid` / 403（kook 实测） | 清单 URL 有防盗链或签名过期：应用已被卸载、装不回来。**顺序改成先验证能装再卸载**：`scoop download <app>` 或看 `scoop info <app>`；403 就直接放弃迁移。恢复：去官网下安装包手动装 |
| Inno Setup 卸载器 `unins000.exe /SILENT` 卡住不动（Core Temp 实测） | `/SILENT` 仍会弹隐藏确认框。用 `/VERYSILENT /SUPPRESSMSGBOXES /NORESTART`。另：卸载器可能只清注册表、留文件（进程锁着就删不掉），别当失败 |
| winget 装 zip 型包（MCHOSE HUB）`--silent` 静默失败、`winget list` 查不到 | 手动：`curl` 下 zip → 解压 → `Start-Process <setup>.exe -ArgumentList '/S' -Wait`（electron-builder NSIS 认 `/S`），装完 `winget list` 会自动认出（ARP 登记） |
| 整套 `scoop update` 全部 `Update failed.` + `schannel: server closed abruptly (missing close_notify)` / `schannel: failed to receive handshake, SSL/TLS connection failed`；`git pull` 同样 `fatal: unable to access … : schannel: server closed abruptly` | **瞬时 TLS 抖动，不是配置错**（2026-11-02 实测：clash 7897 短暂异常，约十几分钟后自愈；期间 `git ls-remote` 直连也时好时坏）。applist 已加规则命中 schannel 报错自动重试一次；仍失败就 `$env:HTTPS_PROXY = 'http://127.0.0.1:7897'` 后单跑 `--only <项>`。注意 `scoop update *` 对逐应用失败仍返回 0 → 状态是 `ok` 但输出里全是 `Update failed.`，要读 Output 不要只看 status |
| `fatal: remote error: upload-pack: not our ref <sha>`（`Errors during submodule fetch:` 列若干路径） | **子模块 gitlink 指向上游 force-push 后已不存在的提交**，本地无法补出该对象（2026-11-02：`skills/dotnet-skills` 上游指针 `4a90544` 远端已无）。做法：保持本地旧指针、只对其余子模块 `git submodule update --init <path>`（逐项，别用 `--recursive`），然后父仓提交指针（`update-skills.ps1` 会自动提交）。CLI 已固化为 ask_user 规则 |
| 拉取后 `dsh --profile web --dump-config` 报 `cannot resolve profile bundle "<name>"` / `skipping profile bundle` | **上游删了插件或子模块，本机 profile 还 link 着它**（2026-11-02：`vendor/dsh-genui`、`plugins/dsh-agent-presets` 被上游移除，`node_modules` 里成了悬空软链）。清理四处：`profiles/web/package.json` 的 `dependencies` 与 `dsh.profile.bundles`、`profiles/web/cordis.yml` 的插件条目、`node_modules/<name>` 软链，然后重跑 dump-config 确认无 `skipping profile bundle`。技能侧同步清 `~/.dsh/skills` 下指向已删分组的悬空软链（`LinkType -eq 'SymbolicLink' -and -not (Test-Path $_.Target)`） |
| 升级 node 后重启，日志刷 `Error: Timed out waiting for zvec-grep server to start.`，随后变成 `Error: zvec-grep server is already running with MCP toolset "agent". Run 'zg server off', then restart it with 'zg server on --mcp-toolset full'`
| **zvec-grep 共享 daemon 被升级一并杀掉，且自动拉起时用了错误 toolset**（DSH 需要 `full`，`zg server on` 默认 `agent`）。修：`zg server off` 然后 `zg server on --mcp-toolset full`，`zg server status` 应显示 `MCP toolset: full`、`:7999` 已监听；日志停止增长即恢复正常。注意当前会话的 MCP 工具表不会热更新，**新会话才拿到 zvec 工具** |


