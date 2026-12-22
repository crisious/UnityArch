[한국어](README.md) · [English](README.en.md) · [中文](README.zh-CN.md) · **日本語**

# UnityArch

**Unity3D プロジェクトアーキテクチャ検証リポジトリ**

Unity3D のプロジェクトアーキテクチャ構成を試すために作成されたリポジトリです（`test unity3d project architecture`）。

## 現在の状態

- 2016年2月の初期コミット以降、初期状態のままとなっています。
- 現在 `master` ブランチには Unity3D 用の `.gitignore`、ライセンス、README ドキュメントのみが含まれており、実際の Unity プロジェクトディレクトリ（`Assets/`、`ProjectSettings/` など）やソースコードはまだ追加されていません。
- 別途、`gh-pages` ブランチに GitHub Pages のデフォルトテンプレート（Architect テーマ）が存在します。

## リポジトリ構成

| パス | 説明 |
| --- | --- |
| [`.gitignore`](.gitignore) | Unity3D のビルド生成物（`Library/`、`Temp/`、`Obj/`、`Build/`、`Builds/`）、IDE プロジェクトファイル（`*.csproj`、`*.unityproj`、`*.sln` など）、クラッシュレポート（`sysinfo.txt`）の除外設定 |
| [`LICENSE`](LICENSE) | MIT ライセンス |
| [`README.md`](README.md) · [`README.en.md`](README.en.md) · [`README.zh-CN.md`](README.zh-CN.md) · [`README.ja.md`](README.ja.md) | 多言語リポジトリ案内ドキュメント |

## ライセンス

このリポジトリは [MIT License](LICENSE) の下で公開されています（`Copyright (c) 2016 crisious`）。
