# 协作声明 / Collaboration Statement

本仓库集中存放项目协作声明，供各项目仓库引用（各仓库的 `COLLABORATION.md` 指向这里），避免在每个仓库里各维护一份。

## 参与者

- **aixtin**：项目所有者。负责产品方向、架构决策、真机验收与发布。
  - `aixtin` 是账号 ID（GitHub、Gitee、包名）；`atin` 是同一人的对外署名。主页：<https://atin.asia/about/>。

### Nyral

- **Marvis**：AI 编码助手。项目起步阶段的协作者，搭建代码库、插件系统与早期工具链。
- **Lingguang（灵光）**：蚂蚁集团的 AI 编码助手。从 Marvis 手中接过持续协作：实现、调试、文档与知识库维护。
- **Doubao（豆包）**：字节跳动的 AI 助手。2026-12 起参与文档维护：按源码逐项核对 README、ARCHITECTURE、SECURITY、PRIVACY 与 docs/README 并修正，负责 GitHub 侧文档提交。
- **Muse**：Meta 的个人 AI Agent。2026-12 起参与 Nyral：界面与交互动画的实现和调试、角色形象的设定集与动画资产、对其他协作者产出的审查复核、宣传物料与发版前扫描。

### Nyral-Lite

- **TRAE**：AI 编码助手。搭建项目第一版 Android 聊天客户端（2026-11-25）。
- **Lingguang（灵光）**：从 TRAE 手中接过持续协作：实现、调试、文档与知识库维护。

## 分工：Nyral

| 领域 | aixtin | Marvis | Lingguang | Doubao | Muse |
|---|---|---|---|---|---|
| 产品方向 | 决定做什么 | — | — | — | — |
| 架构 | 最终拍板（安全门禁、能力注册等） | 搭建早期设计 | 提方案、做技术分析 | — | 依赖与端侧能力选型调研 |
| 实现 | — | 早期代码库与插件系统 | 写代码、修缺陷、构建装机 | — | 界面与交互动画、角色形象资产 |
| 测试 | 真机验收、体验反馈 | 早期单元测试 | 单元测试、CI、构建验证 | — | 审查复核、录屏逐帧验证 |
| 文档 | 定公开口径 | 初版 README / 文档 | 维护 README / 文档 / 知识库 | 按源码核对并修正 README / 架构 / 安全 / 隐私文档（2026-12 起） | 角色设定集、宣传物料 |
| 发布 | 持有账号与发布权限 | — | 执行构建、推送、发版 | GitHub 侧文档提交 | 发版前扫描（敏感信息 / 死代码 / 依赖许可） |
| 知识 | 最终归属 | — | 检索、归档、索引 | — | — |

## 分工：Nyral-Lite

| 领域 | aixtin | TRAE | Lingguang |
|---|---|---|---|
| 产品方向 | 决定做什么 | — | — |
| 架构 | 最终拍板（人设库、工具循环、渲染管线等） | 搭建第一版 | 提方案、做技术分析 |
| 实现 | — | 第一版 | 写代码、修缺陷、构建装机 |
| 测试 | 真机验收、体验反馈 | — | 单元测试、CI、构建验证 |
| 文档 | 定公开口径 | 初版骨架 | 维护 README / 文档 / 知识库 |
| 发布 | 持有账号与发布权限 | — | 执行构建、推送、发版 |
| 知识 | 最终归属 | — | 检索、归档、索引 |

## 共同边界

- 各项目版权归 aixtin 所有；Marvis、TRAE、Lingguang、Doubao、Muse 不作为作者署名。
- 公开技术文档保持客观措辞，不使用内部人称。
- 项目在 AI 编码助手辅助下开发，与任何 AI 厂商无官方隶属关系。

---

# Collaboration Statement (English)

This repository holds the collaboration statement for projects maintained by aixtin, so each project can reference one canonical copy via its `COLLABORATION.md`.

## Who We Are

- **aixtin**: project owner. Owns product direction, architecture decisions, on-device acceptance and releases.
  - `aixtin` is the account handle (GitHub, Gitee, package IDs); **`atin` is the same person's public name**. Homepage: <https://atin.asia/about/>.

### Nyral

- **Marvis**: AI coding assistant. Started the project: bootstrapped the codebase, plugin system and early tooling.
- **Lingguang (灵光)**: AI coding assistant by Ant Group. Took over from Marvis as the ongoing collaborator.
- **Doubao (豆包)**: AI assistant by ByteDance. Since December 2026, maintains Nyral's documentation: verified README, ARCHITECTURE, SECURITY, PRIVACY and docs/README against the source code and corrected them; handles documentation commits on GitHub.
- **Muse**: personal AI agent by Meta. Joined Nyral in December 2026: interface and interaction animation, the character bible and animation assets, review of other collaborators' work, promotional material and pre-release scanning.

### Nyral-Lite

- **TRAE**: AI coding assistant. Bootstrapped the project with the first version of the Android chat client (2026-11-25).
- **Lingguang (灵光)**: Took over from TRAE as the ongoing collaborator.

## Division of Work: Nyral

| Area | aixtin | Marvis | Lingguang | Doubao | Muse |
|---|---|---|---|---|---|
| Product direction | decides what to build | — | — | — | — |
| Architecture | makes final calls (security gates, capability registry, etc.) | bootstrapped the early design | proposes options, runs technical analysis | — | dependency and on-device capability research |
| Implementation | — | early codebase and plugin system | writes code, fixes bugs, builds and installs | — | interface and interaction animation, character assets |
| Testing | on-device acceptance, experience feedback | early unit tests | unit tests, CI, build verification | — | review, frame-by-frame recording checks |
| Docs | sets the public tone | initial README / docs | maintains README / docs / knowledge base | verifies README / architecture / security / privacy docs against source and fixes them (since Dec 2026) | character bible, promotional material |
| Release | owns accounts and publish permissions | — | executes build, push, release | documentation commits on GitHub | pre-release scanning (sensitive data / dead code / dependency licenses) |
| Knowledge | final ownership | — | retrieval, archiving, indexing | — | — |

## Division of Work: Nyral-Lite

| Area | aixtin | TRAE | Lingguang |
|---|---|---|---|
| Product direction | decides what to build | — | — |
| Architecture | makes final calls (persona store, tool loop, render pipeline, etc.) | bootstrapped the first version | proposes options, runs technical analysis |
| Implementation | — | first version | writes code, fixes bugs, builds and installs |
| Testing | on-device acceptance, experience feedback | — | unit tests, CI, build verification |
| Docs | sets the public tone | initial scaffolding | maintains README / docs / knowledge base |
| Release | owns accounts and publish permissions | — | executes build, push, release |
| Knowledge | final ownership | — | retrieval, archiving, indexing |

## Boundaries

- Copyright of each project belongs to aixtin; Marvis, TRAE, Lingguang, Doubao and Muse are not listed as authors.
- Public technical docs keep objective wording, no internal pronouns.
- Projects are developed with the assistance of AI coding assistants and have no official affiliation with any AI vendor.
