---
layout: default
title: 在 Debian 上给 labwc 配一套轻量桌面
---

# 在 Debian 上给 labwc 配一套轻量桌面

我平时用 KDE Plasma，写代码、看网课时也想有个轻一点的桌面。换到 labwc 后，我最想保留三个习惯：文件能往桌面上放，窗口能在底下切，按一下 Win 就能找应用。

最后我用 PCManFM-Qt 管桌面图标，Waybar 做底部任务栏，左下角的 Apps 和键盘上的左 Win 都打开 nwg-menu。

[完整配置（GitHub）](https://github.com/aiwang23/labwc-config) · [带截图的详细教程（知乎）](https://zhuanlan.zhihu.com/p/2110993123195215887)

## 1. 安装桌面组件

我用的是 **Debian testing（forky）**，已经装好 KDE Plasma，网络、声音、蓝牙和 Fcitx 5 中文输入都能正常用。下面的配置沿用了 KDE 的 Qt 配色。

```bash
sudo apt update
sudo apt install git labwc waybar wlr-randr labwc-menu-generator pcmanfm-qt \
  sakura swaylock wtype xwayland fcitx5 flameshot xdg-desktop-portal \
  xdg-desktop-portal-wlr swayidle nwg-look
sudo apt install btop dialog upower pulsemixer pulseaudio-utils \
  network-manager-tui bluez zenity procps breeze-icon-theme \
  breeze-cursor-theme fonts-font-awesome brightnessctl nwg-clipman cliphist wl-clipboard util-linux \
  xdg-user-dirs libglib2.0-bin gsettings-desktop-schemas
```

先运行 `command -v nwg-menu`。如果没有输出，再从[上游仓库](https://github.com/nwg-piotr/nwg-menu)编译安装。

```bash
sudo apt install golang-go build-essential pkg-config libgtk-3-dev libgtk-layer-shell-dev
git clone https://github.com/nwg-piotr/nwg-menu.git ~/nwg-menu
cd ~/nwg-menu && make get && make build && sudo make install
```

如果要从任务栏右键管理蓝牙，再装 [bluetui](https://github.com/pythops/bluetui)。第二条命令用普通用户执行，Waybar 会从 `~/.cargo/bin/bluetui` 启动它。

```bash
sudo apt install cargo build-essential pkg-config libdbus-1-dev
cargo install --locked bluetui
```

## 2. 获取配置

如果用过 labwc，先备份原来的配置目录。下面这条命令适用于目标目录不存在或为空的情况。

```bash
git clone https://github.com/aiwang23/labwc-config.git ~/.config/labwc
```

登录前，先看一下 `~/.config/labwc/` 里的这几个文件。

| 文件 | 需要按自己电脑调整的地方 |
| --- | --- |
| `autostart` | 第一行把我的内屏 `eDP-1` 缩放到 160%。不确定屏幕名称时，先在行首加 `#` |
| `environment` | 默认简体中文。想沿用系统语言就删掉 `LANG=zh_CN.UTF-8` 那一行 |
| `rc.xml` | 窗口边框用 [breeze-dark-ob-tinted](https://github.com/labwc/labwc/discussions/2454)，也可以把 `<theme>` 下的 `<name>` 换成已安装的主题 |
| `waybar.jsonc` | 无线网卡默认匹配 `wl*`。看不到网速时，用 `nmcli device status` 查实际名称 |

我每次都先注销，再切换桌面。如果同一账户同时开着两个图形会话，先注释掉 `autostart` 和 `shutdown` 里操作 `xdg-desktop-portal.service` 的两行，以免影响另一个会话。

## 3. 第一次登录

注销后，在登录界面选 **labwc**。底部应该能看到任务栏。单按左 Win 试试菜单，再按 Win + 回车打开终端。

运行 `wlr-randr` 查看屏幕名称。比如我的内屏叫 `eDP-1`，可以这样试缩放：

```bash
wlr-randr --output eDP-1 --scale 1.6
```

调到舒服的大小后，把试好的命令写回 `autostart` 第一行，下次登录就会生效。

## 4. 平时怎么用

| 操作 | 功能 |
| --- | --- |
| Win + D | 显示或恢复桌面 |
| Ctrl + Shift + F1 | 用 Flameshot 框选截图、标注 |
| Shift + 音量键或亮度键 | 每次微调 1 个百分点 |
| 点击任务栏剪贴板图标 | 搜索文字、预览并复制之前的截图 |
| 悬停在 Wi-Fi 图标上 | 查看实时上下行速度，右击可以切换网络 |
| 右击电池图标 | 打开电源菜单，调整自动挂起时间 |

我把自动挂起设成了 30 分钟。想改时间，右击电池，选 **Auto suspend**，填好分钟数再选 **Apply**。填 `0` 就能关闭自动挂起。

剪贴板有个细节很实用。截完图又复制了终端输出，想找回刚才的图，点任务栏上的剪贴板按钮，选中图片看预览，再点「复制」就行。只想记录文字的话，删掉 `autostart` 里带 `--type image` 的那一行，重新登录。

## 修改配置后怎么生效

改了快捷键或窗口边框，运行：

```bash
labwc --reconfigure
```

改了任务栏，运行：

```bash
pkill -USR2 -x -u "$USER" waybar
```

改了 `autostart` 或 `environment`，注销后重新登录。
