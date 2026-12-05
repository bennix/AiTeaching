# AI 教学助手

AI 教学助手是一套纯 Electron / Node.js 实现的桌面教学平台。教师可以导入一个教学周或整学期的 PDF、DOCX、Markdown 教案，按指定周数组织内容，并通过局域网向学生提供学习、签到、练习和反馈服务。

> 本仓库发布的应用不依赖 Python，也不包含原项目的 Python 实现。

## 核心能力

- 自定义 OpenAI 兼容 `BaseURL`，获取并筛选适合教学工作的模型，可分别指定学生答案判题模型与题目复核模型
- 接受 PDF、DOCX、MD / Markdown 教案
- 支持单教学周导入，也支持整学期导入并指定 1–40 个教学周
- 教师端与学生端统一渲染 Markdown、行内 LaTeX 和块级 LaTeX
- 教师可按章节分别指定题型（选择题、简答题、实践/应用题）、各类型题量（合计 1–30）和难度；只有编程类教案才会生成代码或调试题
- 数学、物理、化学题目强制由主模型生成两种独立解法，再交给不同的复核模型验算；只有题干、答案和双解均通过复核后才会录入题库
- 完整保留教师端：教案、题库、课件、学生、班级资料、签到、报告、邮件和 AI 设置
- 教师端可按课程、班级和教学周分析签到率、作答完成率、正确率及知识点掌握度，并生成可保存的 AI 班级学情报告
- 可直接导入学校选课点名表，一键建立教学班；教案、题库和 AI 课件可同时关联多个班级
- 完整保留学生端：周次学习、资料、签到、答题、AI 批改、历史与学习诊断
- 内置 Node.js 局域网服务，学生只需浏览器，无需安装客户端
- API Key 使用 AES-256-GCM 加密后保存在教师电脑

## 本地运行

需要 Node.js 22 或更新版本。

```bash
npm ci
npm start
```

首次进入教师端使用默认密码 `admin`，进入后请立即在设置中修改。局域网地址会显示在“局域网服务”页面。

## AI 接口

应用兼容常见的 OpenAI Chat Completions 接口：

- 模型列表：`GET {BaseURL}/models`
- 对话：`POST {BaseURL}/chat/completions`

默认 ZenMux BaseURL 为 `https://zenmux.ai/api/v1`。应用会根据模型接口返回的模态与上下文信息，只列出支持文本输入、文本输出且上下文不少于 64K 的模型，并排除图像、视频、Embedding、Rerank、语音和转写模型。其他只返回模型 ID 的 OpenAI 兼容服务会自动采用兼容模式，模型 ID 仍可手动填写。

未配置 ZenMux API Key 时，设置页面会显示邀请入口：<https://zenmux.ai/invite/GBQMC5>。切换 BaseURL 时不会把原服务商的 API Key 发送给新的服务地址。

如果填写的 BaseURL 已经以 `/chat/completions` 结尾，应用会自动处理路径，不会重复拼接。

## 测试

```bash
npm test
npm audit --omit=dev
```

## 安装包

```bash
npm run dist:mac    # Universal DMG + ZIP
npm run dist:win    # NSIS 安装版 + Portable EXE
npm run dist:linux  # AppImage + DEB + RPM
```

GitHub Actions 会在推送 `v*` 标签时并行构建安装包并创建 GitHub Release。macOS 任务强制要求 Developer ID 签名和 Apple 公证；Windows 任务强制要求可信 Authenticode 证书，不会用自签证书冒充正式签名。

### Release Secrets

| Secret | 用途 |
| --- | --- |
| `MAC_CSC_LINK` | Base64 或可下载 URL 形式的 Developer ID `.p12` |
| `MAC_CSC_KEY_PASSWORD` | `.p12` 导出密码 |
| `APPLE_ID` | Apple Account 邮箱 |
| `APPLE_APP_SPECIFIC_PASSWORD` | Apple App 专用密码 |
| `APPLE_TEAM_ID` | Apple Developer Team ID |
| `WIN_CSC_LINK` | Windows Authenticode `.pfx` / `.p12` |
| `WIN_CSC_KEY_PASSWORD` | Windows 证书密码 |

## Landing Page

静态站点在 [`landing`](landing) 目录。推送到 `main` 后，Pages 工作流会发布到：

<https://bennix.github.io/AiTeaching/>

## 数据与网络

教师端服务默认监听本机的所有 IPv4 网络接口，以便同一局域网的学生访问。课程数据、学生名单、作答记录和签到记录均保存在教师电脑的应用数据目录；只有调用教师配置的 AI 接口或 SMTP 服务时，相关请求才会发往对应服务。

## Official distribution territory and assumption of risk

**Worldwide distribution excluding the European Economic Area (EEA).** The maintainer offers this non-commercial community release outside the EEA. The maintainer distributes this release free of charge, does not display advertisements in it, and does not collect or monetize users’ personal data in connection with its distribution. The EEA comprises the Member States of the European Union, Iceland, Liechtenstein and Norway. The maintainer does not offer official installers, system images, pre-built binaries, binary updates or support to persons located in the EEA. If you are located in the EEA, please do not download these materials from the maintainer’s official distribution channels.

**Source code and future releases.** The license accompanying each version governs that version. For any future version expressly released under separate terms excluding the EEA, persons located in the EEA must not download, clone or compile the covered source code to the extent provided by those terms and permitted by applicable law. This notice preserves rights already granted, including rights under applicable open-source and third-party licenses.

**Disclaimer and user responsibility.** To the fullest extent permitted by applicable law, the software and associated materials are provided “as is,” without warranty of any kind. Users assume the risks of their own acquisition, compilation, installation and use, and are responsible for complying with laws applicable to their conduct. Back up important data, isolate experimental workflows and verify automated output. To the fullest extent permitted by law, the maintainer disclaims liability for loss of data, damage to systems or other loss arising from such use. Mandatory statutory rights and liability that cannot lawfully be excluded remain unaffected.
