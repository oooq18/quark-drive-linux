# 夸克网盘 Linux 客户端 · UI 整理版

这是一个基于社区 Tauri 版夸克网盘 Linux 客户端 **0.2.3** 的界面整理版本，非夸克官方客户端。

![界面预览](preview.png)

## 版本

- 当前版本：`0.2.3-ui1`
- 基础版本：`0.2.3`
- 平台：Linux x86_64
- 文件：`QuarkDrive-0.2.3-ui1-x86_64.AppImage`

## 本版改动

原版界面里有三处“传输中心”入口：

1. 左侧导航栏中的“传输中心”
2. 顶部右侧的传输中心按钮
3. 右侧常驻的传输面板

本版只保留右侧常驻面板，其他两处重复入口已移除；右侧面板的关闭按钮也已去掉，打开客户端后传输状态会一直显示在右侧。

没有改动账号登录、文件列表、上传下载、回收站、隐私空间等原有功能。

## 下载与运行

发布文件：

- `QuarkDrive-0.2.3-ui1-x86_64.AppImage`
- 下载地址：<https://github.com/oooq18/quark-drive-linux/releases/download/v0.2.3-ui1/QuarkDrive-0.2.3-ui1-x86_64.AppImage>

```bash
chmod +x QuarkDrive-0.2.3-ui1-x86_64.AppImage
./QuarkDrive-0.2.3-ui1-x86_64.AppImage
```

如果系统没有安装 FUSE，可以用：

```bash
./QuarkDrive-0.2.3-ui1-x86_64.AppImage --appimage-extract-and-run
```

### 运行依赖

Ubuntu 22.04 及以上通常需要：

```bash
sudo apt install libwebkit2gtk-4.1-0 libayatana-appindicator3-1
```

中文界面依赖系统的 `zh_CN.UTF-8` locale。如果菜单或文件选择框仍显示英文，可安装：

```bash
sudo apt install language-pack-gnome-zh-hans
```

## 说明

- 本程序是第三方社区客户端，与夸克官方无关。
- 登录 Cookie 只保存在本机，不会包含在发布包中。
- 夸克客户端更新或重装后，这个界面修改可能被覆盖，需要重新打补丁。
- 建议保留原版程序备份，避免更新后无法回退。

## 变更记录

### 0.2.3-ui1

- 移除左侧导航“传输中心”和“其他”分组。
- 移除顶部右侧传输中心按钮。
- 保留右侧传输面板，并去掉面板关闭按钮，使其常驻显示。
- 保留原有账号、文件浏览和传输功能。

## 来源与致谢

- 界面基线：社区 Tauri 版夸克网盘客户端 0.2.3。
- 源码参考：[`xingzhe11011/quark-drive`](https://github.com/xingzhe11011/quark-drive)（公开源码为 0.2.0）。
- 本版仅为本地界面整理与兼容性调整，不代表官方版本。
