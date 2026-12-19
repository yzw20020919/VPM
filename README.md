# VPM中文汉化

本项目基于 [gicstin/VPM 0.6.6](https://github.com/gicstin/VPM/tree/e74d7316e953f40023b59067470486e1570e6e07)，主要提供简体中文界面。

> **维护范围仅限 VPM 汉化。** 欢迎反馈漏译、错译和中文显示问题。本项目不负责修复损坏的 VAR 包、场景、预设或插件，也不提供缺失依赖补全、文件恢复或 VPM 原版故障排查服务。

[下载 VPM中文汉化](https://github.com/yzw20020919/VPM/releases/latest) · [中文版使用说明](https://github.com/yzw20020919/VPM/blob/feature/zh-cn-var-repository/中文版说明.md) · [汉化源码](https://github.com/yzw20020919/VPM/tree/feature/zh-cn-var-repository)

## 本版改动

- **界面汉化**覆盖主菜单、子菜单、右键菜单、筛选器、依赖关系图、播放列表和常用对话框。部分动态提示、Hub 网页和作者提供的内容仍可能显示英文。
- **自定义 VAR 仓库**可在「仓库设置」中选择已有目录，递归扫描所有子目录，也可恢复默认的 `AllPackages`。切换仓库不会搬迁文件。
- **文件管理**在自定义仓库下使用文件移动模式，加载和卸载时保留相对子目录。卸载时若目标位置已有同名文件，程序会保留两份并提示处理。
- **独立缓存**将中文版的包索引和播放列表缓存保存在 `%LOCALAPPDATA%\VPM-zhCN\Cache`。请将中文版放在单独的目录，避免与原版共用 `VPM.json`。

**请从上方发布页下载中文版。** 当前 `main` 分支中 `release/VPM.exe` 是上游原版。下方保留原项目的英文说明。

---

## Join Our Discord Community
[![Discord](https://img.shields.io/badge/Chat-Discord-blue?logo=discord)](https://discord.gg/TekWBVsa73)

# VPM - Virt-A-Mate Package Manager

<img width="3268" height="1876" alt="image" src="https://github.com/user-attachments/assets/3c700666-794b-48bf-9200-d1859ee61641" />

A fast, modern and open source package manager for Virt-A-Mate. Browse, organize, and optimize your content library without the clutter.

---

## What It Does

VPM helps you wrangle thousands of VAR packages without losing your mind. It scans your library, shows you what you have, and gives you tools to keep things tidy.

<img width="1641" height="1377" alt="image" src="https://github.com/user-attachments/assets/9e1eed01-7ebb-4d49-9187-9ad31dc3af3a" />

### Quick Highlights

- **Fast scanning** - Loads thousands of packages in seconds using parallel processing and smart caching
- **Visual browsing** - See preview images for packages, scenes, and presets at a glance
- **Dependency tracking** - Know exactly what each package needs and what depends on it
- **Texture optimization** - Shrink oversized textures to save disk space and VRAM
- **Hair & light tweaks** - Reduce hair density and shadow resolution for better performance
- **Duplicate cleanup** - Find and remove duplicate package versions
- **Favorites & auto-install** - Mark packages you love, sync with sfishere's var_browser auto-install list

---

## Features

### Optimize Packages

<img width="2378" height="1389" alt="image" src="https://github.com/user-attachments/assets/19b2a98d-cc6a-4b5d-9c63-b489c66d5fe9" />

Repack packages with smaller textures or tweaked settings:

- **Texture resizing** - Downscale 8K textures to 4K, 2K, or 1K
- **Hair density** - Lower hair strand counts for smoother framerates
- **Shadow resolution** - Reduce light shadow maps
- **Mirror disabling** - Turn off mirrors in scenes
- **JSON minification** - Strip whitespace from scene files

All changes create a new optimized package - your originals stay untouched.

---

## Getting Started

1. Download the latest release
2. Run `VPM.exe`
3. Point it at your VAM folder
4. Wait for the initial scan (it's cached after the first run)

That's it. No installer, no registry entries, no admin rights needed.

---

## Requirements

- Windows 10/11 (64-bit)
- .NET 10 Runtime
- A VAM installation with some packages to manage

---

## Built With

- **WPF (.NET 10)** — part of the .NET ecosystem, licensed under [MIT License](https://github.com/dotnet/runtime/blob/main/LICENSE.TXT)
- [**NetVips**](https://github.com/kleisauke/net-vips) — high-performance image processing library (MIT License)
- [**SharpCompress**](https://github.com/adamhathcock/sharpcompress) — archive handling and compression utilities (MIT License)
- [**ImageListView**](https://github.com/oozcitak/imagelistview) — customizable image preview grid ([Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0))

## License
This project is licensed under the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License.
See the LICENSE file for details.
