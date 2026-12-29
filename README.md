<div align="center">

<img src="https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=cute%20anime%20girl%20silhouette%20dancing%20on%20a%20desktop%20monitor%2C%20neon%20purple%20and%20cyan%20glow%2C%20music%20notes%20floating%2C%20minimal%20logo%20style%2C%20dark%20background&image_size=square" width="120" alt="MikuDesk">

# MikuDesk

### 🎭 让你的歌姬，在桌面上为你起舞。

[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-22d3ee?style=for-the-badge)](https://github.com/DingoNan/MikuDesk/releases)
[![Runtime](https://img.shields.io/badge/.NET-10-06b6d4?style=for-the-badge)](https://github.com/DingoNan/MikuDesk/releases)
[![License](https://img.shields.io/badge/license-Apache%202.0-DDA01D?style=for-the-badge)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.67.55-8b5cf6?style=for-the-badge)](https://github.com/DingoNan/AudioWave/releases)

**WASAPI 实时回环 · 3D MMD 歌姬舞台 · 2D 霓虹频谱 · 桌面悬浮角色**

[⬇ 下载免安装版](https://github.com/DingoNan/MikuDesk/releases/latest) · [✨ 功能一览](#-功能一览) · [🚀 快速上手](#-快速上手) · [⌨️ 快捷键](#️-快捷键)

</div>

---

## 🌊 这是什么

**MikuDesk** 是一个跑在 Windows 桌面上的「音乐实时演出引擎」。

它用 WASAPI Loopback 把系统正在播放的声音（网易云、QQ 音乐、浏览器 BGM、游戏音效）抓下来，做实时频谱分析，然后同时驱动两块「舞台」：

- **一个 3D MMD 歌姬舞台**——初音未来、镜音铃…… 你的角色会随着鼓点起舞、灯光随贝斯呼吸、镜头跟着音乐推拉；
- **一个 2D 霓虹频谱悬浮窗**——9 种可视化模式，像壁纸一样飘在桌面上，鼠标穿透、置顶、逐像素透明。

它不是一个播放器，也不是一个录屏工具。它是一个**让你听歌体验直接升维的桌面伙伴**。

```
系统正在播放的任何声音
        │ WASAPI Loopback 实时抓取
        ▼
FFT 频谱分析 + 音乐判别 + 低频脉冲
        │ 每秒 60 帧的律动信号
   ┌────┴────┐
   ▼         ▼
2D 霓虹频谱   3D MMD 歌姬舞台
```

---

## ✨ 功能一览

### 🎭 3D 歌姬舞台（招牌）

- **音乐自动演出**：实时频谱 / 低频 / 音乐起停事件驱动角色跳舞、灯光律动、镜头推拉、粒子特效
- **多角色即换**：内置初音未来、镜音铃，支持导入 `.pmx / .pmd` 模型；智能选角自动换角色
- **编舞库**：内置 VMD 编舞 + 自定义 `.awdance` 格式；智能随机编排 / 指定舞蹈 / 节拍锁定
- **悬浮互动**：鼠标注视角色 400ms，她会朝你挥手
- **视频舞台**：播放列表 + 透明背景视频窗口 + 自拍人像抠像叠加
- **1080p / 60fps MP4 导出**

### 📊 2D 霓虹频谱悬浮窗

- **9 种实时渲染模式**：频谱柱状图、示波线、频谱波浪线、圆形频谱、镜像波形、粒子爆破、频谱瀑布、彩带波形、双轨频谱
- **7 套预设主题 + 自定义配色 + 动态配色**：低音映射冷色、高音映射暖色
- **一键预设**：「霓虹派对 / 极简波线 / 复古 CRT / 深海回响」
- **截图与录制**：PNG（透明/含背景）、GIF 动图、PNG 序列
- **逐像素 Alpha 透明**：鼠标穿透、置顶、托盘常驻、开机自启、窗口吸附、高 DPI

### 🤖 AI 工坊（离线运行）

- **舞蹈视频生编舞**：MediaPipe → FK/IK → VMD
- **音乐生编舞**：EDGE 模型（Stanford-TML）
- **图片转 3D 角色**：Unique3D → UniRig → Blender → PMX
- 全部在外部 conda / WSL 进程离线运行，主程序不引入 Python 依赖

---

## 🚀 快速上手

### 1. 下载

到 [Releases 页面](https://github.com/DingoNan/MikuDesk/releases/latest) 下载最新的 `MikuDesk-win-x64.zip`（约 95 MB）。

> 单文件免安装，解压即用。Windows 10/11 x64，需要 WebView2 Runtime（Win11 已预装）。

### 2. 启动

双击 `MikuDesk.exe`。第一次启动会在托盘区出现一个小图标。

### 3. 开听音乐

**任何**正在播放的声音都会被实时捕捉——打开网易云、B 站、YouTube，或者放一首本地音乐。

- **想看 2D 频谱**：右键托盘 → 「频谱悬浮窗」
- **想看 3D 歌姬**：右键托盘 → 「3D 歌姬舞台」→ 选一个角色
- **想换舞蹈**：在 3D 舞台窗口右键 → 「编舞」→ 选一个 VMD

> 没有任何账号要求，没有任何激活弹窗打断你听歌。

---

## ⌨️ 快捷键

| 快捷键 | 作用 |
|--------|------|
| 左键拖拽 | 移动悬浮窗（边缘可八方向缩放） |
| 滚轮 | 调节背景透明度 |
| 双击 | 循环切换 9 种渲染模式 |
| 右键 | 打开完整设置菜单 |
| `Ctrl + Alt + M` | 循环切换渲染模式（全局） |
| `Ctrl + Alt + P` | 切换鼠标穿透（全局） |
| `Ctrl + Alt + H` | 显示 / 隐藏悬浮窗（全局） |
| `Ctrl + Alt + V` | 显示 / 收起视频窗口（全局） |
| `Ctrl + ,` | 打开设置窗口 |
| `Ctrl + Shift + D` | 显示诊断面板 |

---

## 🏗️ 技术栈

| 层次 | 选型 |
|------|------|
| 运行时 | .NET 10（self-contained 单文件） |
| 音频捕获 | NAudio（WASAPI Loopback，多声道混合） |
| 频谱分析 | FftSharp（2048 点 FFT + 汉宁窗 + 对数频段） |
| 2D 渲染 | SkiaSharp（渐变、发光、Catmull-Rom 平滑） |
| 3D 舞台 | WebView2 + Three.js + MMDLoader + ammo.wasm |
| 桌面 UI | WinForms + Win32 P/Invoke + DirectComposition |

---

## ❓ 常见问题

**Q：为什么听不到我放的歌？**
A：MikuDesk 抓的是「系统输出」。请确认你在耳机/音箱里能听到声音；如果捕获设备选错了，右键托盘 → 设置 → 音频 → 切换捕获设备。

**Q：3D 舞台角色不跳舞？**
A：确认正在播放音乐（不是暂停）。静音时角色会自动回到待机站姿。

**Q：悬浮窗挡住我的桌面图标？**
A：按 `Ctrl + Alt + P` 切换鼠标穿透，或者右键 → 窗口 → 调整透明度 / 边缘吸附 / 置顶。

**Q：可以导入自己的 MMD 模型吗？**
A：可以。把 `.pmx` 放到 `%LOCALAPPDATA%\MikuDesk\stage\` 目录，在 3D 舞台窗口右键 → 「模型」→ 刷新列表。

---

## 📄 协议

本仓库以 **Apache License 2.0** 发布。编译好的二进制文件同样基于 Apache-2.0 授权，可自由使用、修改、分发。

> 鸣谢：Three.js / MMDLoader / ammo.wasm / NAudio / SkiaSharp / WebView2 / FftSharp。

---

<div align="center">

**用 MikuDesk，让你的下一首歌，不再只是背景音。**

如果它让你的听歌体验变好，欢迎点个 ⭐

© 2026 MikuDesk Contributors

</div>
