# VideoCut v1.7 — 视频批量裁剪工具

> 基于 ffmpeg 的视频批量裁剪桌面工具 | C++17 + Qt6

---

## 📖 软件简介

VideoCut 是一款基于 ffmpeg 的视频批量裁剪桌面工具。通过可视化界面设置裁剪参数，实时预览裁剪效果，支持批量处理多个视频文件。
<img width="1214" height="965" alt="ScreenShot_2026-07-18_134016_212" src="https://github.com/user-attachments/assets/776b545a-690b-4f2e-9229-59b1eea40f5e" />


## ✨ 核心功能

- **四边独立裁剪** — 上下左右像素量可分别调整
- **视频实时预览** — 播放/暂停/帧步进
- **裁剪红框叠加** — 半透明遮罩 + 红色边框 + 尺寸标签
- **对比模式** — 左侧原视频 vs 右侧裁剪预览
- **批量处理** — 多文件队列，进度实时显示
- **画质控制** — CRF 0~51 可调（0=无损, 18=视觉无损, 23=默认）
- **自定义命名** — 前缀/后缀可独立启用
- **裁剪预设** — 内置常用预设 + 自定义保存
- **输出目录** — 默认为软件所在目录的 output 文件夹
- **按比例自动适配** — 输入任一裁剪值, 一键补全其余参数保持原视频比例
- **输出尺寸下拉菜单** — 原尺寸 / 裁剪后尺寸 / 1:1 / 16:9 / 9:16 / 3:4 / 4:3 / 21:9 / 9:21
- **填充模式** — 无填充 / 纯黑边 / 智能边缘 (模糊拉伸背景)

## 🖥️ 系统要求

| 项目 | 要求 |
|------|------|
| 操作系统 | Windows 10 / 11 (64位) |
| 编译器 | MSVC 2022 或 MinGW-w64 |
| Qt | 6.11+ (Core, Gui, Widgets, Multimedia) |
| ffmpeg | >= 5.0 |

## 🚀 快速开始

### 使用安装程序（推荐）

下载 `VideoCut_v1.7_Setup.exe`，运行安装程序。安装包已内嵌 ffmpeg，安装过程自动部署到软件目录并添加到系统 PATH。

### 便携版

1. 下载 `VideoCut_v1.7.zip` 解压到任意目录
2. 确保 ffmpeg 可用: `ffmpeg -version`
3. 双击 `VideoCut.exe` 运行

### 从源码构建

```powershell
# 自动检测 Qt 安装
.\build.ps1

# 或指定 Qt 目录
.\build.ps1 -Qt6Dir "E:\Software\Qt\6.11.1\mingw_64"
```
源码仓库不包含 FFmpeg 二进制文件，构建与运行需自行准备符合 LGPL 许可的 FFmpeg 程序。

## 📦 使用方法

1. **添加文件**: 点击「添加文件」或拖拽视频到左侧列表
2. **设置参数**: 调整上下左右裁剪像素量、画质 CRF
3. **预览效果**: 点击「刷新预览」查看红框裁剪区域，建议开启「对比」模式
4. **输出设置**: 确认输出目录和文件前缀/后缀
5. **开始处理**: 点击「开始处理」按钮等待完成

## 🏗️ 技术栈

| 技术 | 用途 |
|------|------|
| C++17 | 核心语言 |
| Qt 6 | GUI 框架 (Widgets + Multimedia) |
| CMake | 构建系统 |
| ffmpeg / ffprobe | 视频处理 |
| Inno Setup 6 | 安装程序打包 |

## 📐 架构

```
VideoCut.exe
├── FileListWidget        (左面板: 文件列表 + 拖拽)
├── VideoPreviewWidget    (右面板: QGraphicsView 视频预览)
│   └── CropGraphicsItem  (裁剪红框叠加)
├── VideoProcessor        (工作线程: ffmpeg 调用)
└── 参数面板              (SpinBox × 4 + CRF + 预设 + 输出设置)
```

## ❓ 常见问题

<details>
<summary>运行时提示"缺少 ffmpeg"?</summary>
请确保 ffmpeg.exe 和 ffprobe.exe 在系统 PATH 中。终端输入 `ffmpeg -version` 验证。
</details>

<details>
<summary>预览窗口无画面/黑屏?</summary>
视频正在缓冲，点击播放按钮或等待 1-2 秒。如果始终黑屏，检查视频文件是否损坏。
</details>

<details>
<summary>对比模式下两边不同步?</summary>
拖动进度条后自动同步，轻微延迟属正常现象。
</details>

<details>
<summary>输出文件在哪里?</summary>
默认在 `软件目录\output\` 下，可在界面中修改。
</details>

## 📝 版本历史

### v1.7 — 2026-07-06

- 新增「重置参数」按钮
- 红框预览基于 QGraphicsView 架构重写
- 对比模式双视频并排显示
- 前缀/后缀可独立启用
- 裁剪预设系统（默认 + 自定义）
- 软件图标嵌入
- 播放控制按钮优化

## ⚖️ 许可与免责

开源许可
本项目源代码采用 GNU LGPL-3.0 许可证开源，详见 LICENSE 文件。
本软件基于以下开源技术构建，对应组件遵循各自许可：
Qt 6 — LGPL v3: https://www.qt.io/licensing/
FFmpeg — LGPL v2.1: https://ffmpeg.org/legal.html
使用声明
本软件为免费开源分享，禁止任何形式的收费倒卖、打包售卖、付费下载本软件原始安装包与源码的行为。
作者不对使用本工具产生的任何直接或间接后果负责。

## 👤 作者

**Quasar魁煞**

- GitHub: [https://github.com/QuasarQBH](https://github.com/QuasarQBH)
- 反馈问题请在 GitHub Issues 提交
