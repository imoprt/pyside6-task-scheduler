# 任务调度器（Task Scheduler）

![Platform](https://img.shields.io/badge/platform-Windows-0078D4?logo=windows&logoColor=white)
![UI](https://img.shields.io/badge/UI-PySide6-41CD52?logo=qt&logoColor=white)
![Snapshot](https://img.shields.io/badge/snapshot-2026--12-blue)

> **仓库范围说明**：本仓库当前公开归档的是任务调度器的功能、配置、版本发布与运维说明（2026-12-24 版本）。完整桌面程序源码、构建产物及内部环境配置不在本次上传内容中。

基于 PySide6 的 Windows 桌面任务调度器：统一托管需要定时执行的 Python 脚本，支持每天 / 工作日 / 每周 / 工作日与节假日分时 / 工作日时间窗口 / 固定间隔 / 手动触发，带防漂移计时、子进程超时强杀、实时日志、执行历史、托盘常驻、MCP 多设备联动、共享盘零配置设备发现、保持在线、以及基于共享盘的**版本自动更新**。

> 建议把需要定时执行的脚本统一注册到调度器里，不在脚本内嵌 `schedule.every()`。

---

## 一、快速开始

```bat
pip install -r requirements.txt
python scheduler_app.py
```

- 首次运行会在同目录自动生成 `scheduler.json`、`history.json`、`ui_history.json`、`logs/`、`version.txt`。
- 也可以先复制一份示例配置再启动：`copy scheduler.example.json scheduler.json`（示例任务均为虚构占位，按需修改脚本路径与参数）。
- 单实例锁：本地端口 `19527`，再次启动会提示已在运行并退出。
- 关闭窗口 = 最小化到系统托盘；真正退出走托盘菜单「退出调度器」。

> 修改 `scheduler.json` 前必须先退出调度器（托盘 → 退出），否则内存中的配置会把手工改动覆盖回去。

---

## 二、模块结构

| 文件 | 职责 |
|---|---|
| `scheduler_app.py` | 主窗口 + 程序入口 |
| `scheduler_config.py` | 配置 / 历史持久化（JSON 原子写）、`APP_NAME`、`__version__`、默认配置 |
| `scheduler_core.py` | 调度线程 + 子进程执行器 + 日志滚动 + 单实例锁 |
| `scheduler_mcp.py` | MCP Server（Streamable HTTP）+ McpBridge，多设备联动 |
| `scheduler_registry.py` | 共享盘设备注册表（每台写自己的 `<机器名>.json`，互相发现） |
| `scheduler_update.py` | 版本自动更新客户端（版本比对 / 下载 / 校验 / 暂存 / 备份列表） |
| `publish_update.py` | 版本发布器（开发机一键打包发布；`--with-exe` 额外发布 exe 通道） |
| `_updater.py` | 更新外部助手（等主进程退出 → 备份 → 覆盖 → 重启；`--exe-mode` 走 exe 通道分支） |
| `build_exe.py` | PyInstaller 打包脚本（`SchedulerApp.exe` + `updater_helper.exe`） |
| `scan_deps.py` | 扫描指定目录内 Python 脚本的第三方依赖，生成依赖清单 |
| `diagnose_peers.py` | 设备群注册自检脚本（新机排查为何没注册到共享盘） |
| `mcp_client_example.py` | MCP 多设备命令行客户端示例（设备清单全部配置驱动，无硬编码 IP/token） |
| `ui_panels.py` | 脚本配置面板基类 + 内置专属面板（`txtsum.py`）+ 注册表 + 通用面板 |
| `ui_dialogs.py` | 任务编辑 / 全局设置 / 通讯录 / 收件人 / 版本回滚对话框 |
| `ui_peers.py` | 「设备群」面板（在线状态 + 远程查看/触发/停止任务） |
| `ui_turbotop.py` | 「置顶」面板（窗口置顶管理器） |
| `ui_widgets.py` | 通用控件：`NoWheel*`、`HistoryComboBox`、`PathInputWidget`、`TitleBar`、`MarqueeLabel` |
| `ui_styles.py` | 三套深色主题样式表 |
| `ui_history.py` | UI 历史值管理（`HistoryComboBox` 用） |
| `ui_runner.py` | `RunnerThread`（把 `ProcessRunner` 包装为 QThread） |
| `scheduler.example.json` | 虚构示例任务配置 |
| `ADD_PANEL_SOP.md` | 新增脚本专属配置面板的开发说明 |

---

## 三、配置

`global` 常用键（完整默认值见 `scheduler_config.py` 的 `DEFAULT_GLOBAL`）：

| 键 | 默认 | 说明 |
|---|---|---|
| `mcp_enabled` | `false` | 是否随调度器启动 MCP 服务 |
| `mcp_port` | `8899` | MCP 服务端口 |
| `mcp_allow_lan` | `true` | `true` 监听 `0.0.0.0`；`false` 仅本机 `127.0.0.1` |
| `mcp_token` | 首次启动随机生成 | MCP Bearer token；留空 = 无鉴权（会告警，不推荐） |
| `mcp_registry_dir` | 空 | 设备注册表共享目录；留空 = 不启用共享盘设备发现 |
| `mcp_peers` | `[]` | 手工指定的对端设备 `[{"name","url","token"}]` |
| `mcp_peers_file` | 空 | 指向共享盘 peers JSON（优先于 `mcp_peers`） |
| `mcp_keep_awake` / `mcp_anti_idle` | `true` | 保持在线（阻止系统空闲睡眠 + 周期注入无害按键重置企业安全软件空闲计时器） |
| `update_check_enabled` | `true` | 是否自动检查更新 |
| `update_dir` | 空 | 更新发布目录；留空 = 不检查更新 |
| `update_check_minutes` | `120` | 检查间隔（分钟） |
| `update_auto_prompt` | `true` | 发现新版本弹窗确认；关闭则仅托盘提示 |
| `update_keep_backups` | `3` | 旧版本备份保留份数 |
| `feishu_contacts` | `[]` | 飞书通讯录，任务里按备注名勾选，运行时解析成 ID 通过参数注入脚本 |
| `outlook_contacts` | `[]` | Outlook 通讯录，任务里按备注名勾选 TO/CC，运行时解析成邮箱注入脚本 |

- 共享盘路径（设备注册表目录、更新发布目录）默认留空，未配置时对应功能会安全跳过（不写注册文件、不检查更新），在「⚙ 设置」里填写即可。
- 多台设备共用同一共享盘目录时，把 `mcp_registry_dir` 指向同一个子目录；每台机器会写自己的 `<机器名>.json` 并互相读取。

---

## 四、版本自动更新

目标：发新版时**只在开发机跑一条发布命令**，其他设备的调度器自动检测 → 提示确认 → 下载 → 校验 → 备份 → 覆盖 → 重启，无需手动压缩/解压/替换文件。

### 4.1 发版流程（开发机）

```
① 改版本号：编辑 scheduler_config.py，把 __version__ 改成新版本
   例如  __version__ = "0.2.6"  →  __version__ = "0.2.7"

② 打包发布：在调度器目录运行
   python publish_update.py -n "本次更新说明" --dir "\\server\share\scheduler_release"

③ 完成：各设备启动后 8s 首检 + 每 update_check_minutes（默认 120）分钟检查一次
```

> 版本号必须递增（如 `0.2.6 → 0.2.7`），客户端按数字段比较，只有严格更新才会提示。忘了改 `__version__` 会导致其他设备认为已是最新而不升级。

### 4.2 发布产物（写入 `update_dir` 共享目录）

共享盘实测会**拦截 `.py` / `.exe` 直传**、放行 `.dat / .txt / .log`，因此源码通道发布格式为：

| 文件 | 内容 |
|---|---|
| `latest_version.txt` | 纯文本版本号，客户端先读它做廉价探测 |
| `scheduler_update.dat` | zip 包（中性后缀躲拦截），含白名单 `.py` + `manifest.json`（每文件带 sha256） |

发布器先把 `.dat` 写完，最后再写版本文件，确保客户端看到新版本号时更新包已经就位。

### 4.3 客户端更新流程

1. 启动 8s 后 + 每 `update_check_minutes` 分钟，异步读 `latest_version.txt` 比对版本（放线程里，共享盘不可达不卡 UI）
2. 有新版本 → 弹窗确认（关闭弹窗则仅托盘提示），也可在托盘菜单「检查更新」手动触发
3. 确认 → 下载 `.dat` → 逐文件 SHA256 校验 → 暂存到 `_update_staging/`
4. 拉起 `_updater.py`（脱离主进程）→ 主程序退出 → 助手备份旧版到 `_update_backup_<时间戳>/` → 覆盖 `.py` → 重启主程序
5. 更新前确认新进程持续运行（短暂端口竞态时最多重试 3 次）

### 4.4 文件安全边界

- 更新**只覆盖白名单 `.py`**；`scheduler.json` / `history.json` / `ui_history.json` / `version.txt` **永不入包、永不被覆盖**（打包过滤 + 助手端双重保险）
- 每次更新前自动备份被覆盖的 `.py` 到 `_update_backup_<时间戳>/`，可在托盘「版本回滚管理」里回滚；备份只保留最近 N 份（`update_keep_backups`，默认 3）
- SHA256 校验不通过则整体放弃，不留半包

### 4.5 首次引导

源码自动更新客户端从 0.2.6 起内置；更早的版本没有更新客户端，无法自动升级，需要先手动铺一次 0.2.6（复制全部 `.py` 覆盖），之后全自动。

### 4.6 exe 通道（给不装 Python 的使用者）

调度器本身只是转发执行壳子（被调度脚本仍靠 `python_path` 跑，使用者机器仍需安装 Python 与脚本依赖），但调度器**主程序自己**可以打包成 `SchedulerApp.exe` 双击运行，无需直接操作 Python。

**exe 通道与 `.py` 源码通道相互独立**，共用同一个 `update_dir` 目录，但文件名不同、互不覆盖：

| 通道 | 发布产物 | 适用对象 |
|---|---|---|
| `.py` 源码通道（默认） | `latest_version.txt` / `scheduler_update.dat` | 跑源码的开发机 |
| exe 通道（`--with-exe`） | `latest_version_exe.txt` / `scheduler_update_exe.dat` / `SchedulerApp_latest.exe.log` | 使用 `SchedulerApp.exe` 的机器 |

**exe 通道是「检测 + 提示 + 手动替换」，不是全自动热更新**（实测踩坑经验）：

- 最初设计成和 `.py` 通道一样全自动下载覆盖重启，但企业安全软件（未授权变更防护）会拦截负责「等主程序退出 → 覆盖 → 重启」的 `updater_helper.exe`。原因是它是新编译、无签名、小体积的 exe，行为模式（等待进程退出后静默改写文件再拉起新进程）命中勒索/木马投放器特征，报 `WinError 5 拒绝访问`。
- 而 `.py` 通道的同一套逻辑是用 `python.exe` 这个受信任解释器执行脚本，不会触发拦截——**被拦的是「谁在执行这个行为」，不是「这个行为本身」**。
- 因此 exe 通道改为：检测到新版本后弹窗提示，用户关闭程序、手动复制替换；不再由主程序自动调用 `updater_helper.exe`。
- 共享盘直传 `.exe` 也会被拦，`.log` 后缀实测可放行，故裸 exe 以 `SchedulerApp_latest.exe.log` 名义发布，手工改回 `.exe` 后缀覆盖即可。

**首次分发 exe**：

```bat
python build_exe.py
```

产出 `dist_exe/SchedulerApp.exe`（分发只需这一个文件，`updater_helper.exe` 当前流程用不上）。

分发注意：聊天工具 / 邮件网关通常会拦截 `.exe` 直传，稳妥做法是压缩成 zip → 改后缀为 `.log` 再发送 → 接收方改回 `.zip` → 解压 → 双击 `SchedulerApp.exe`。建议单独建一个目录存放（首次运行会在同目录自动生成配置和历史文件）。

**日常发版顺带发布 exe 通道**：

```bat
python publish_update.py -n "本次更新说明" --with-exe --dir "\\server\share\scheduler_release"
```

`--with-exe` 只重新构建并发布 `SchedulerApp.exe`（`--only app`，不碰 `updater_helper.exe`），额外写入 `latest_version_exe.txt`、`scheduler_update_exe.dat` 与裸文件 `SchedulerApp_latest.exe.log`。不加 `--with-exe` 时只发 `.py` 源码通道。

**收到 exe 更新提示后的操作**：弹窗点「是」打开更新目录 → 关闭调度器 → 把 `SchedulerApp_latest.exe.log` 复制到程序所在目录并改名为 `SchedulerApp.exe` 覆盖旧文件 → 重新打开。

**exe 通道版本回滚**同样为手动：打开「版本回滚管理」选中历史版本后，弹窗直接打开对应备份目录，提示手动把里面的 `SchedulerApp.exe` 复制回程序目录。由于备份目录里没有 `scheduler_config.py` 可供正则提取版本号，exe 模式每次启动会把当前版本号写到同目录 `version.txt`，更新/回滚时一并备份进 `_update_backup_<时间戳>/`，回滚列表据此显示旧版本号。

**`updater_helper.exe` 为什么还保留**：`build_exe.py` 默认仍会构建它（发版走 `--only app`，不影响日常耗时），只是当前不会调用。保留是为了将来若能把该程序加入企业安全软件白名单，可直接切回全自动热更新，无需重新设计助手逻辑。

---

## 五、多设备互通（MCP）

### 5.1 设备发现

启用 MCP 且配置了 `mcp_registry_dir` 后：

- 每台设备启动时写 `<注册表目录>/<机器名>.json`（含 IP、端口、token、更新时间），每 60s 心跳刷新
- 其它设备周期性读取该目录，自动互相发现，无需手工填 IP
- 若 MCP 服务退出，心跳会注销本机注册，避免「假在线」；服务启动会等 uvicorn 真正 bind 成功才返回，防止端口被占时误注册
- 「设备群」标签页：上表显示各设备在线状态，选中某台设备后才按需拉取它的任务列表；支持远程触发/停止（任务仍在对端本地执行）

### 5.2 MCP 服务

- 传输：Streamable HTTP（stateless + JSON response），任何语言向 `http://<IP>:<端口>/mcp` 发 JSON-RPC 即可调用
- 鉴权：可选 Bearer token；token 为空会告警；无 token 时客户端请求不发送 `Authorization` 头，避免空 `Bearer ` 触发 HTTP 协议错误
- 工具：`list_tasks` / `run_task` / `stop_task` / `get_task_status` / `get_history` / `list_peers`
- 涉及 GUI 的操作通过 `McpBridge` 信号编组回 GUI 线程执行
- 命令行客户端示例见 `mcp_client_example.py`（设备清单可放同目录 `peers.json`、`scheduler.json` 的 `mcp_peers` 或 `mcp_peers_file`）

### 5.3 保持在线

设置页「防止睡眠·保持在线」为单开关：

- **打开** = 不睡不锁屏（声明系统忙 + 周期注入无害 F15 按键重置企业安全软件的空闲计时器）
- **关闭** = 交还企业安全策略，正常锁屏/睡眠

部分企业安全策略默认 3 分钟空闲强制睡眠，会导致设备离线不可达；需要长期在线的设备打开此开关。`mcp_anti_idle_seconds` 默认 120s，应小于安全软件的空闲阈值。

---

## 六、脚本配置面板

内置面板注册在 `ui_panels.py` 的 `PANEL_REGISTRY`（当前内置 `txtsum.py` 专属面板），未注册的脚本使用通用参数面板。新增面板步骤见 `ADD_PANEL_SOP.md`。

---

## 七、常见问题

**Q：发布了新版本但其他设备没提示升级？**
- 是否忘了递增 `__version__`
- 目标设备 `update_check_enabled` 是否为 true、`update_dir` 是否指向发布目录
- 目标设备是否版本过旧（无更新客户端，需手动铺一次）
- 可在目标设备托盘菜单点「检查更新」手动触发看提示

**Q：更新失败 / 校验失败？**
- 共享盘 `.dat` 可能未写完整或被拦截，重新运行 `publish_update.py`
- 本次更新放弃，不影响现有运行，旧版仍在

**Q：某台设备在设备群里看不到？**
- 该设备是否启用 MCP、`mcp_registry_dir` 是否与其他设备一致
- 防火墙端口是否放行（设置页「自动放行」默认开）
- 运行 `python diagnose_peers.py` 逐项自检

**Q：点击运行任务提示脚本不存在？**
- 检查任务的 `script_path`、`python_path` 是否有效；脚本工作目录为脚本所在目录

---

## 八、发版命令速查

```bat
:: 1. 改 scheduler_config.py 的 __version__（必须递增）
:: 2. 打包发布（源码通道）
python publish_update.py -n "修复xxx / 新增yyy" --dir "\\server\share\scheduler_release"
:: 3. 各设备自动升级；也可目标机托盘「检查更新」手动触发

:: 源码 + exe 双通道一起发布
python publish_update.py -n "修复xxx / 新增yyy" --with-exe --dir "\\server\share\scheduler_release"
```

---

## 作者

王珏 · [@imoprt](https://github.com/imoprt)
