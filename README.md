**한국어** · [English](README.en.md) · [中文](README.zh-CN.md) · [日本語](README.ja.md)

# UnityArch

**Unity3D 프로젝트 아키텍처 테스트 저장소**

Unity3D 프로젝트 아키텍처 구성을 시험하기 위해 생성된 저장소입니다(`test unity3d project architecture`).

## 현재 상태

- 2016년 2월 초기 커밋으로 생성된 초기 저장소 상태입니다.
- 현재 `master` 브랜치에는 Unity3D용 `.gitignore`, 라이선스, README 문서만 포함되어 있으며, 실제 Unity 프로젝트 폴더(`Assets/`, `ProjectSettings/` 등)와 소스 코드는 아직 추가되지 않았습니다.
- 별도로 `gh-pages` 브랜치에 GitHub Pages 기본 템플릿(Architect 테마)이 존재합니다.

## 저장소 구성

| 경로 | 설명 |
| --- | --- |
| [`.gitignore`](.gitignore) | Unity3D 빌드 산출물(`Library/`, `Temp/`, `Obj/`, `Build/`, `Builds/`), IDE 프로젝트 파일(`*.csproj`, `*.unityproj`, `*.sln` 등), 크래시 리포트(`sysinfo.txt`) 제외 설정 |
| [`LICENSE`](LICENSE) | MIT 라이선스 |
| [`README.md`](README.md) · [`README.en.md`](README.en.md) · [`README.zh-CN.md`](README.zh-CN.md) · [`README.ja.md`](README.ja.md) | 다국어 저장소 안내 문서 |

## 라이선스

이 저장소는 [MIT License](LICENSE)를 따릅니다 (`Copyright (c) 2016 crisious`).
