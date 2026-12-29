# 更新日志

本文件只记录 Linux 版相对上游 Windows 桌面版的版本变化；完整移植细节见
[Linux 移植记录](docs/LINUX-PORT-FIXES.md)。

## v1.3.5-linux.12（2026-12-29，已发布）

### 修复

- 设置 → 下载线程数：二级弹窗选好线程数后，外层列表卡片立即刷新显示新线程数，无需退出弹窗重进。原因是原实现直接读取 `Preferences`（`downloadThreadsFor`），未接入 Compose 状态，写入配置后外层弹窗不重组（上游 v1.3.5 亦存在该显示问题，实际配置早已生效，仅界面显示滞后）。
## v1.3.5-linux.11（2026-12-29，已发布）

同步上游 Windows 桌面版 **v1.3.5**（tag `v1.3.5`，提交 `503e737`）；Linux 移植改动全部保留。上游在 v1.3.5 之后才合并的 PR #62（百度网盘 P2P 下载）**未**纳入本版。

### 新增（来自上游 1.3.5）

- GitHub 浏览器登录（GitHub App Device Flow）与私有仓库只读访问；登录弹窗保留手动 Personal Access Token。本移植版未配置 GitHub App（`GitHubDeviceAuth.kt` 的 `CLIENT_ID` / `APP_SLUG` 为空），登录弹窗只提供手动 Token。
- 网盘卡片改用各服务品牌图标（随包内置、不联网加载，未登录整体降透明度，未知平台回退文字头像）。
- 下载页新增「批量删除已完成任务及本地文件」入口。
- 上游 1.3.5 的其他界面与体验更新（详见上游 Release 说明）。

### 修复（来自上游 1.3.5）

- 下载稳定性：续传 100% → 归零循环（#165/#126）、断点续传产生重复文件、B 站高清合轨失败（#105/#129）、B 站多 P 只下第一 P（#88）、磁力 / ed2k 链接分流（#90）、迅雷个人盘目录分页（#133）、浏览器插件接管 Range 大小统计（#157）。
- 网盘与登录：百度转存 errno=2（#104）、百度登录 Cookie 同名去重（#119）、123 云盘整目录分享死循环（#115）、Pixiv 网页登录地址失效（#108）、启动闪屏后无主窗口（#162，jlink 补 `jdk.accessibility`）。
- 移植手机端一批修复：日志脱敏（#331）、下载路径校验（#330）、蓝奏云解析（#353）、B 站语言路径（#335）、百度 Cookie 校验（#317）、口令 5xx 提示（#318）、暂停不再覆盖已完成 / 已失败状态（#320）等。

### Linux 适配

- `Main.kt`：上游改为所有平台默认启用 `FilePreferencesFactory`（偏好从 `~/.java/.userPrefs` 换到 `~/.yunx-desktop/prefs`）。Linux 上原有 `java.util.prefs` 本就是本地文件，为避免老用户升级后丢主题 / 储存目录等设置，Linux 版只在 Windows 上启用该工厂，沿用旧偏好位置。
- `AppContext.kt`：合并上游便携版数据迁移（`migrateLegacyPortableData`）与 Linux 文件权限收紧（目录 700、数据库 / 密钥 600）。
- `desktop/build.gradle.kts`：跟随上游在 jlink 模块清单补 `jdk.accessibility`（#162）。
- `README.md`：功能清单同步 1.3.5 新增项（GitHub 登录 / 私有仓库、P2P 等）并保留 Linux 说明与限制。
- `version.txt`：`1.3.5` + `LinuxRelease=11`；deb 版本 `1.3.5.11-1`，tag `v1.3.5-linux.11`。

## v1.3.4-linux.10（2026-11-24，已发布）

### 修复 / 体验

- 外链点击不再"像没反应"：打开链接后尽力把浏览器窗口拉前台（X11 + xdotool，2s 上限不卡 UI）；Wayland 等不允许跨应用激活的环境由提示兜底。
- 所有外链按钮统一走 `openUrlWithFeedback`：成功 Snackbar「已在默认浏览器打开」，失败提示手动复制；此前后台开标签用户无感知、连点堆标签的问题由此消除。
## v1.3.4-linux.9（2026-11-24，已发布，被 .10 取代）

### 修复

- 修复 Linux 上点仓库链接 / 任何外链无反应：`DesktopActions.openUrl` 改走 `xdg-open`（awt `Desktop.browse` 依赖老 GNOME 库，Ubuntu 22.04/24.04 默认缺失且异常被静默吞掉）；Windows 保持原路径，失败回退 awt 并记日志。
- 同因修复下载页「打开」按钮（`openFile` 原走 `Desktop.open`），Linux 改走 `xdg-open`。
## v1.3.4-linux.8（2026-11-24，已发布）

### 修复

- 修复更新检查永远提示"有更新"：Linux 应用内版本带移植发布序号（`1.3.4-linux.N`，取 version.txt 第三行 `LinuxRelease=N`），与 Release tag 逐段对齐；装同序号包后不再重复提示该版本，关于页显示同步带序号。
- deb 包版本改为 `1.3.4.N-1`（此前恒为 `1.3.4-1`）：否则 apt 会把后续移植包判成"已是最新"而跳过安装、一键更新失效。自本版起安装包文件名为 `yunx-desktop_1.3.4.N-1_amd64.deb`。
## v1.3.4-linux.7（2026-11-24，已发布）

### 新增

- 下载页已完成任务新增「安装更新」按钮（仅 Linux、仅 `.deb`）：pkexec 图形密码框授权后 apt 覆盖安装，全程无需终端；更新弹窗同步提示该入口。
## v1.3.4-linux.6（2026-11-24，已发布）

### 变更

- Linux 版内置公告末尾追加声明：本版本完全由上游 Windows 桌面版 YunX-Desktop 移植；并复制关于页同款免责声明文案。
## v1.3.4-linux.5（2026-11-24，已发布）

### 变更

- 恢复上游远程公告并**保持原样不做修改**；Linux 版内置公告（发布说明 + 使用须知）改为**叠加**在远程公告列表最前，详情命中内置 id 时离线返回。
- 取代 `.4` 的"仅内置公告"方案：上游公告与 Linux 版公告共存。
## v1.3.4-linux.4（2026-11-24，被 .5 取代）

### 变更

- 应用内公告改为**随包内置的 Linux 版公告**（发布说明 + 使用须知），不再连接上游远程公告服务；列表 / 详情 / 启动弹窗 / 未读角标离线可用，不受代理 / 断网影响。
## v1.3.4-linux.3（2026-11-24，已发布）

### 修复

- GitHub Actions 的 Linux 构建与 Release 改为 Ubuntu 22.04，修复 24.04 产物中的 `libasound2t64` / `libpng16-16t64` 依赖在 Ubuntu 22.04 上无法安装的问题。
- `patchDebDepends` 归一化 t64 包名，使同一份 deb 兼容 Ubuntu 22.04 / 24.04。
- Linux 构建文档的验证环境统一为 Ubuntu 22.04.5 LTS；同步验收记录中的 deb SHA-256。
- 应用日志与调试快照标题统一为 `YunX-Linux`。

## v1.3.4-linux.2（2026-11-24，已发布）

### 变更

- 项目与仓库更名为 **YunX-Linux**，明确标注 Linux 版，避免被误认为 Windows 桌面版。
- 应用窗口标题、托盘提示、打包元信息与 Linux 可执行文件统一改为 `云析 YunX-Linux` / `YunX-Linux`。
- 关于页、首次引导页、支持开发页的 Linux 仓库地址同步为新仓库 `suz20090912-hub/YunX-Linux`。
- 更新检查改为查询新仓库的 Releases，只匹配 Linux 安装包。
- `docs/images/` 下旧 Windows 截图全部替换为 Linux 实机截图；README 增加设置页、网盘页截图。

## v1.3.4-linux.1（2026-11-24，已发布）

首个 Linux 桌面移植版本，基线为上游 `v1.3.4`。

### 新增

- Linux `.deb` 安装包与 Gradle Wrapper 构建链路。
- Linux 宿主适配层：POSIX 路径长度与文件权限、X11 单实例窗口激活、`notify-send` 通知、`systemd-inhibit` 防休眠、GNOME / 环境变量系统代理。
- Gopeed 内核按平台选择固定版本；B 站 DASH 合轨优先系统 `ffmpeg`，缺失时回退内置 Java。
- Linux 版关于页、首次引导页移植说明；支持开发页新增 Linux 仓库入口与“不设赞助渠道”声明。
- `docs/BUILD-LINUX.md` 构建文档、`docs/LINUX-PORT-FIXES.md` 移植记录。
- GitHub Actions：`linux-build.yml` 编译并产出 deb artifact；`release-linux.yml` 按 `v*` tag 自动创建 Release 并上传 deb。
- deb 的 `DEBIAN/control` 自动补充 GTK / NSS / GBM / X11 / JavaFX 运行依赖与 GStreamer / ffmpeg 推荐依赖。

### 修复

- 长中文文件名在 Linux 下触发 `ENAMETOOLONG`。
- 数据目录 / 数据库 / 凭证密钥权限过宽。
- 更新弹窗错误匹配 Windows 安装包。
- 无合成器 X11 下隐藏 CEF 窗口抛异常；陈旧 CEF `SingletonLock` 导致启动失败。
- Gopeed 停止顺序导致的孤儿进程与僵尸任务。
- 托盘不可用、二次启动静默退出、关闭后无法恢复窗口。
- 数据库加密等级、通知、代理、托盘等设置页 Windows 专有文案。
- 内置 JavaFX 对部分编码报 `Could not create player!`；自动回退 FFplay 兼容模式。
- Linux 下 ffplay 无法嵌入应用窗口，恢复「自动 / FFplay / 内置 JavaFX」三选项并给出独立窗口提示。

### 文档

- 新增 Linux 版赞助说明与 Linux 仓库地址。
- 关于页、首次引导页、README 的仓库入口改为 Linux 版仓库，同时保留上游 Windows 桌面版地址。

## v1.3.4（上游 Windows 桌面版，2026-11-13）

Linux 移植的基线版本，功能与上游 Windows 桌面版保持一致。上游变更见
[tidain/YunX-Desktop](https://github.com/tidain/YunX-Desktop) 的 Releases。
