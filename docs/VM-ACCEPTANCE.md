# Linux 版验收记录

日期：2026-11-24
环境：Ubuntu 22.04.5 LTS x86_64（无头验收，Xvfb 1440x900 + Openbox）
安装包：`yunx-desktop_1.3.4-1_amd64.deb`（Release `v1.3.4-linux.7`，230,122,118 字节；首次验收为 `v1.3.4-linux.3`，230,120,998 字节）
SHA-256：`41a34a6ece544d44bd41f1b9f4fe4dfa066a95b006db1519dbdab87952206e94`（.3 为 `48a945e7dd51b2b0a614a873620d0a5ea831c9b9189e9efb84da7412f650276f`）

## 安装

```bash
sudo dpkg -i desktop/build/compose/binaries/main/deb/yunx-desktop_1.3.4-1_amd64.deb
```

结果：

- `dpkg -s yunx-desktop`：`Status: install ok installed`、`Version: 1.3.4-1`。
- `/usr/bin/yunx-desktop -> ../../opt/yunx-desktop/bin/YunX-Linux` 已创建。
- 无桌面菜单环境会打印 `xdg-desktop-menu: No writable system menu directory found.`，
  `postinst` 已用 `|| true` 兜底，不再让 apt 安装失败。

`DEBIAN/control` 的关键字段：

```text
Depends: libasound2, libbrotli1, libbsd0, libc6, libexpat1, libfontconfig1, libfreetype6, libgl1, libglvnd0, libglx0, libmd0,
 libpng16-16, libuuid1, libx11-6, libxau6, libxcb1, libxdmcp6, libxext6, libxi6, libxrender1, libxtst6, xdg-utils, zlib1g,
 libgtk-3-0 | libgtk-3-0t64, libnss3, libgbm1, libxss1,
 libx11-xcb1, libxcomposite1, libxdamage1, libxrandr2,
 libatk-bridge2.0-0 | libatk-bridge2.0-0t64,
 libcups2 | libcups2t64, libdrm2
Recommends: ffmpeg, gstreamer1.0-plugins-base, gstreamer1.0-plugins-good,
 gstreamer1.0-libav, libnotify-bin, wmctrl, xdotool
```

## 启动

```bash
DISPLAY=:100 dbus-run-session -- /opt/yunx-desktop/bin/YunX-Linux
```

启动日志关键行：

```text
I/YunX-Render: 渲染后端：SOFTWARE
I/YunX-DB: database opened: /home/user/.yunx-desktop/yunx.db
I/YunX-JCEF: JCEF initialized (attempt 1)
```

结论：主窗口、设置页、支持开发页、关于页均可正常进入；截图见
[`screenshots/linux-main.png`](screenshots/linux-main.png)、
[`screenshots/linux-support.png`](screenshots/linux-support.png)、
[`screenshots/linux-about.png`](screenshots/linux-about.png)。

无头环境会出现 Chromium 的 D-Bus / GPU 初始化日志；这是 Xvfb 没有系统总线与 GPU 的正常降级，
不影响主窗口与 JCEF 初始化。

## 文案与入口检查

- 支持开发页显示：「本项目由于完全移植于 desktop 版，故不设置赞助渠道。如有想要赞助的想法，请赞助下面两位上游作者。」
- 支持开发页提供「Linux 版仓库」按钮，指向 `https://github.com/suz20090912-hub/YunX-Linux`。
- 关于页的「Linux 版源码仓库」卡同时显示 Linux 仓库与上游 `tidain/YunX-Desktop`。
- 设置页「支持开发」副标题为「Linux 版不设赞助渠道，可赞助上游作者」。
- Linux 更新检查查询 `suz20090912-hub/YunX-Linux` 的 Releases，只匹配 Linux 资产。
- `/usr/bin/yunx-desktop` 可直接启动应用。

## 一键安装更新复核（v1.3.4-linux.7，2026-11-24）

- 下载 Release .7 的 deb，`sha256sum` 与发布页 digest 一致（`41a34a6e…6e94`），`sudo dpkg -i` 成功。
- `DISPLAY=:100` 启动后 `xdotool search --name 云析 getwindowname` 返回「云析 YunX-Linux」，主窗口 1090x730 正常。
- 包内 `lib/app/desktop-*.jar` 含 `com/yunx/app/util/LinuxPackageInstaller.class`（一键安装入口已随包发布）。
- 系统存在 `/usr/bin/pkexec`；图形密码框依赖桌面会话的 polkit agent（GNOME/KDE 自带），
  无头验收环境无 agent，故一键安装的授权弹窗只能在真实桌面（如 Hyper-V 里的 Ubuntu 桌面）验证。
- 真实桌面点验通过（2026-11-24，用户 Hyper-V Ubuntu 24.04 GNOME）：.7 → .8 经下载页「安装更新」
  + pkexec 密码框完成升级；重启后关于页显示 `1.3.4-linux.8`，不再误报同版本更新。

## 源码构建与安装验收（2026-12-13，Ubuntu 24.04.5 真实桌面）

环境：Hyper-V 虚拟机内的 **Ubuntu 24.04.5 LTS x86_64**（`/etc/os-release` 实测），GNOME 真实桌面会话，非无头环境。

| 步骤 | 命令 | 结果 |
| --- | --- | --- |
| 编译 | `./gradlew :desktop:compileKotlin --console=plain` | BUILD SUCCESSFUL；`compileDarkMode` 打印「非 Windows 宿主，跳过 darkmode.dll」 |
| 自动测试 | `./gradlew :desktop:test --console=plain` | BUILD SUCCESSFUL |
| 开发运行 | `./gradlew :desktop:run --console=plain` | 主窗口正常打开，`I/YunX-JCEF: JCEF initialized (attempt 1)` |
| 打包 | `./gradlew :desktop:packageDeb --console=plain` | 首次失败于 `createRuntimeImage`，补装 `binutils` 后成功，产出 `yunx-desktop_1.3.4.10-1_amd64.deb` |
| 安装 | `sudo apt install ./desktop/build/compose/binaries/main/deb/yunx-desktop_*.deb` | `dpkg -s yunx-desktop` 为 `Status: install ok installed` |
| 安装版启动 | `yunx-desktop` | `which yunx-desktop` 为 `/usr/bin/yunx-desktop`，脱离源码终端可独立启动 |

本次新发现并已补进 [构建文档](BUILD-LINUX.md)：

- 最小化安装的 Ubuntu 不带 `objcopy`，`jlink` 报 `java.io.IOException: Cannot run program "objcopy": error=2`，
  导致 `packageDeb` 失败；`sudo apt install binutils` 后恢复，故 `binutils` 已列入构建依赖。
- 从用户主目录 `apt install` 本地 deb 会打印 `N: ... 无法被用户 '_apt' 访问，已脱离沙盒并提权为根用户`，
  属提示而非错误，安装照常完成。

虚拟机无 GPU 加速时，Chromium 会打印 `Exiting GPU process due to errors during initialization`、
软件 WebGL 回退与个别 `SSL handshake failed ... net_error -101`；界面与 JCEF 初始化正常，属预期降级。

验收后 `git status --short` 无输出，构建产物未进入版本控制。

## 上游 v1.3.5 同步验收（2026-12-29，v1.3.5-linux.11，Hyper-V Ubuntu 24.04 真实桌面）

环境：Hyper-V 虚拟机（Default Switch）内 Ubuntu 24.04 GNOME 真实桌面，主机名 `suz-Virtual-Machine`。
代码来源：本地合并提交 `cf78d43`（分支 `sync/v1.3.5`，基线 tag `v1.3.5`=`503e737`）以 git bundle 导入虚拟机，
在 `~/YunX-Linux-1.3.5-test` 内由用户实际编译、打包并安装。

| 项目 | 实测结果（截图核验） |
| --- | --- |
| deb 安装 | `dpkg -s yunx-desktop`：`Status: install ok installed`、`Version: 1.3.5.11-1` |
| 应用启动与关于页 | 正常启动；关于页显示「云析 / YunX-Linux · Linux 版 · v1.3.5-linux.11」 |
| GitHub 登录入口 | 网盘页 GitHub「去登录」弹出「登录 GitHub」对话框：因未配置 GitHub App（`CLIENT_ID`/`APP_SLUG` 为空），按预期回退显示手动 Personal Access Token 表单（含「私有仓库请使用仅授权所需仓库、只读权限的细粒度 Token」提示及「验证并保存」按钮） |
| Windows 端自动测试（同步时同代码） | `:desktop:compileKotlin`、`:desktop:test`、`:desktop:testInProcess` 均通过（131 tests OK） |

验收后 Windows 仓库仅补本文档验收记录，其余合并内容未再改动。

## 线程数弹窗刷新修复验收（2026-12-29，v1.3.5-linux.12，Ubuntu 24.04 虚拟机）

环境：Hyper-V Ubuntu 24.04 GNOME（主机名 `suz-Virtual-Machine`，经远程桌面连接操作），代码以 git bundle 导入
`~/YunX-Linux-1.3.5.12-test`（分支 `fix/thread-dialog-refresh`，提交 `1e35e56`），由用户实际执行
`./gradlew :desktop:packageDeb` 与 `sudo apt install` 覆盖安装。

| 项目 | 实测结果 |
| --- | --- |
| deb 安装 | `dpkg -s yunx-desktop` 显示 `Version: 1.3.5.12-1`（由 `1.3.5.11-1` 正常覆盖升级；安装中 `_apt` 沙盒提示属已知无害提示） |
| 应用版本 | 关于页显示 `v1.3.5-linux.12`（用户确认验收通过） |
| 线程数选择即时刷新 | 设置 → 下载线程数 → 进入平台二级弹窗选新线程数 → 返回列表，卡片数字无需退出弹窗立即更新；用户确认「可以了」 |
## 待办

- 真实 GitHub Actions 的 tag Release 已实际触发验证（v1.3.4-linux.1 ~ .7 均产出 deb 资产）。
- 桌面菜单注册依赖真实桌面会话；当前无头环境已验证不会阻塞安装。
