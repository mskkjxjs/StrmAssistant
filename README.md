# Emby 神医助手 (StrmAssistant)

![logo](StrmAssistant/Properties/thumb.png "logo")

[English](README.en.md)

本项目基于原项目 [sjtuross/StrmAssistant](https://github.com/sjtuross/StrmAssistant) 完整版维护，主要针对新版 **Emby Server 4.9 / 4.10**（已测试适配 `4.9.1.90`、`4.10.3.0`）修复兼容性及本地化问题。

## 主要功能

1. 提高首次播放的起播速度（STRM / 媒体信息预提取）
2. 视频截图与预览缩略图增强
3. 片头片尾探测增强（原生声纹解锁 STRM / 播放行为探测）
4. 自动合并多版本（电影 / 剧集）
5. 独占模式提取媒体信息
6. 独立的外挂字幕扫描
7. 自定义 TMDB / TVDB 刮削备选语言
8. 替代 TMDB API / 图像地址配置
9. 演职人员增强（TMDB / NFO）
10. 优先原语言海报
11. 中文模糊搜索与拼音搜索增强
12. 拼音首字母排序
13. 媒体信息持久化与恢复（JSON）
14. 内置 HTTP(S) 代理服务器支持
15. TMDB 剧集组刮削与本地剧集组支持

## 安装与更新

1. 前往 [Releases](https://github.com/mskkjxjs/StrmAssistant/releases/latest) 下载 `StrmAssistant.dll`，放入 Emby 配置目录的 `plugins` 文件夹中。
2. 确保 `StrmAssistant.dll` 的文件权限与所有者与其他插件一致。
3. 重启 Emby Server，在控制台「插件」及侧边栏「神医助手」中配置使用。
4. 插件内置自动更新计划任务，将自动检测本仓库的最新 Release。

详细安装、配置与功能说明请查看 [Wiki](https://github.com/mskkjxjs/StrmAssistant/wiki)。

## 兼容性

- Emby Server `4.9.x` / `4.10.x`（基于 `.NET 8.0`）
- 仅提供完整版 `StrmAssistant.dll`（包含 Harmony 增强模块，需 x64 架构以启用 Mod 功能）

## 声明

本项目为开源项目，与 Emby LLC 没有任何关联，也未获得 Emby LLC 的授权或认可。本项目的目的是为合法购买并安装了 Emby 软件的用户提供额外的功能增强和使用便利。

### 使用须知

1. **合法使用**  
   本项目仅适用于合法安装和使用 Emby 软件的用户。使用本项目时，用户需自行确保遵守 Emby 软件的服务条款和使用许可协议。
2. **非商业用途**  
   本项目完全免费，仅限个人学习、研究和非商业用途。严禁将本项目或其衍生版本用于任何商业用途。
3. **不包含 Emby 专有组件**  
   本项目未包含 Emby 软件的任何专有组件（例如：DLL 文件、代码、图标或其他版权资源）。使用本项目不会直接修改或分发 Emby 软件本身。
4. **功能限制**  
   本项目不会绕过 Emby 的授权机制、数字版权保护 (DRM)，或以任何方式解锁其付费功能。本项目仅在运行时动态注入代码，且不会篡改 Emby 软件的核心功能。
5. **用户责任**  
   用户在使用本项目时，需自行承担遵守相关法律法规的责任。如果用户使用本项目违反了 Emby 的服务条款或相关法律法规，本项目开发者概不负责。

### 免责声明

1. 本项目开发者不对因使用本项目而可能导致的任何直接或间接后果（包括但不限于数据丢失、软件故障或法律纠纷）负责。
2. 如果认为本项目可能侵犯相关方的合法权益，请与开发者取得联系。

## 致谢

感谢原作者 [sjtuross/StrmAssistant](https://github.com/sjtuross/StrmAssistant) 的开源贡献。
