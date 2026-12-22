[한국어](README.md) · [English](README.en.md) · **中文** · [日本語](README.ja.md)

# UnityArch

**Unity3D 项目架构测试仓库**

用于测试 Unity3D 项目架构结构的仓库（`test unity3d project architecture`）。

## 当前状态

- 本仓库处于 2016 年 2 月初始提交后的初始状态。
- 目前 `master` 分支仅包含适用于 Unity3D 的 `.gitignore`、许可证与 README 说明文档，尚未添加实际的 Unity 项目目录（如 `Assets/`、`ProjectSettings/` 等）与源代码。
- 另外，`gh-pages` 分支包含默认生成的 GitHub Pages 模板（Architect 主题）。

## 仓库结构

| 路径 | 说明 |
| --- | --- |
| [`.gitignore`](.gitignore) | 忽略 Unity3D 构建产物（`Library/`、`Temp/`、`Obj/`、`Build/`、`Builds/`）、IDE 工程文件（`*.csproj`、`*.unityproj`、`*.sln` 等）及崩溃报告（`sysinfo.txt`）的配置 |
| [`LICENSE`](LICENSE) | MIT 许可证 |
| [`README.md`](README.md) · [`README.en.md`](README.en.md) · [`README.zh-CN.md`](README.zh-CN.md) · [`README.ja.md`](README.ja.md) | 多语言仓库说明文档 |

## 许可证

本仓库采用 [MIT License](LICENSE) 开源许可（`Copyright (c) 2016 crisious`）。
