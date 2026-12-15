# GitLabCoverageExtension

**简体中文** | [English](README.md)

**在 GitLab MR 中展示 CodeCoverageHub 逐行覆盖结果的 Chrome 扩展。**

本项目是 [CodeCoverageHub](https://github.com/cx-z/CodeCoverageHub) 的展示组件。它从 [CodeCoverageServer](https://github.com/cx-z/CodeCoverageServer) 读取 iOS 与 Android 的覆盖结果，在受支持的 GitLab Merge Request diff 页面标记变更行。采用 Manifest V3，无框架、打包器、远程可执行代码或第三方运行时依赖。

扩展展示真机测试与人工测试产生的运行时覆盖率，帮助评审者查看当前变更行是否执行过。SDK 负责采集，服务端负责分析；扩展只在页面版本与行身份验证通过后展示结果。

## 与 Hub 和服务端的关系

| 项目 | 职责 |
| --- | --- |
| [CodeCoverageHub](https://github.com/cx-z/CodeCoverageHub) | 平台介绍、架构与接入导航 |
| [CodeCoverageServer](https://github.com/cx-z/CodeCoverageServer) | 项目登记、Build / Run 接收、分析、MR 身份验证与报告事实来源 |
| GitLabCoverageExtension（本仓库） | 校验当前页面适用性，读取并展示服务端结果 |
| [LLVMCoverageKit](https://github.com/cx-z/LLVMCoverageKit) / [JaCoCoCoverageKit](https://github.com/cx-z/JaCoCoCoverageKit) | 在测试包中采集覆盖数据并向服务端上传 |

```mermaid
flowchart LR
    SDK["LLVM / JaCoCo SDK"] -->|"上传 Run"| Server["CodeCoverageServer"]
    Build["构建工具"] -->|"注册 Build"| Server
    Server -->|"只读覆盖报告"| Extension["GitLabCoverageExtension"]
    GitLab["GitLab MR diff"] -->|"页面版本与行身份"| Extension
    Extension --> View["逐行标记与摘要"]
```

扩展不采集、不计算或推测覆盖率，不创建 Cycle、不上传 Build / Run、不触发分析，也不写入 GitLab。服务端是覆盖率的唯一事实来源。两个移动平台使用同一个扩展、服务地址和 `/cycles/` 报告页面。

## 使用前提

- Google Chrome 102+，Manifest V3。
- GitLab 使用默认 443 端口的 HTTPS origin；不支持自定义 HTTPS 端口。
- 部署兼容的 CodeCoverageServer，支持 API v1 与 MR resolver schema 2，并对扩展端点启用匿名只读报告访问。
- 在该服务上登记业务项目，完成匹配的 Cycle / Build / Run 接入并生成适用报告。

用户端不需要 GitLab 或 Coverage Token。扩展从当前页面识别 GitLab origin，唯一设置是 Coverage 服务地址。安装扩展、通过健康检查或重启服务都不会自动登记项目或生成报告；`project_not_registered` 需要在服务端处理。

## 安装

1. 从 [Releases](https://github.com/cx-z/GitLabCoverageExtension/releases)、源码归档或 Git clone 获取扩展。
2. 在 Chrome 打开 `chrome://extensions`，启用 **开发者模式**。
3. 选择 **加载已解压的扩展程序**，选择包含 `manifest.json` 的仓库或解压目录。
4. 打开设置页面，填写服务地址，按提示授权对应服务和 GitLab origin。
5. 重新加载已打开的 MR 页面。更新源码后，在扩展卡片上点击 **重新加载**。

源码安装无需额外构建或安装包依赖。

### 内部预授权版本

可将部署方的 GitLab 和服务 origin 写入内部构建：

```bash
IOSCOVERAGE_GITLAB_ORIGIN=https://git.example.com \
IOSCOVERAGE_SERVER_ORIGIN=http://coverage.intra.example.com:8765 \
./scripts/make-company-build.sh
```

将生成的 `dist/company` 加载为解压扩展。该构建使用指定服务 origin 作为默认地址及访问权限。已有保存地址时，使用 **恢复默认** 并保存以切换。生成的内部配置与构建产物不提交到公开仓库。

## 配置与使用

点击工具栏图标或扩展详情中的设置入口，填写 **Coverage server URL**。默认 `http://127.0.0.1:8765` 仅用于本机服务；服务在其他电脑运行时使用可达的内网地址。

打开一个 GitLab MR 标签页后，**保存并授权** 与 **测试连接** 会一起请求该 GitLab origin 和 Coverage 服务 origin 的权限；记录授权后自动启用内容脚本。测试连接只检查公共健康端点，不能证明报告已就绪。内部预授权版本可预置所需 origin。

打开 MR 的最新 diff 页面，支持以下路由及 inline / side-by-side 布局：

```text
/group/project/merge_requests/42/diffs
/group/project/-/merge_requests/42/diffs
```

MR 总览、commits、仓库页、历史 diff、附加后缀或相似路径不添加标记。已关闭或已合并 MR 的最新 diff 可继续查看已有适用结果；创建 Cycle 和后台分支同步仍要求 MR 处于 opened 状态。

## 覆盖状态

| 状态 | 标记 | 含义 |
| --- | --- | --- |
| `covered` | 绿色 `✓` | 行可测且已有适用覆盖证据 |
| `uncovered` | 红色 `×` | 缺少完整适用命中，包括明确的新改代码 |
| `not_measurable` | 灰色 `·` | 行没有可测覆盖区域 |
| `unknown` | 橙色 `?` | 服务端无法可靠确定状态 |

标记带可访问标签及 `current_build`、`historical_inheritance`、`mixed` 或 `none` 来源。不可测与未知不作为未覆盖。schema 2 的 `partially_covered: true` 保留红色和未覆盖筛选归属，提示为“部分覆盖”。

摘要和未覆盖筛选使用服务端完整计数，视口懒加载不改变覆盖率总量。“尚未标注文件”只表示尚未成功应用行标记的报告文件。支持有效百分比时，扩展核对 `covered / (covered + uncovered)`；零分母不生成百分比。当前配套服务端的非严格 MR 映射响应只返回分类计数和空百分比，Cycle Web 另行展示当前 MR 比率。

## 页面身份与历史覆盖

schema 2 将页面选中最新版本链接的 `diff_id` 绑定到注册 MR 版本及 base / start / head 三个 refs。每个实际行的结构化 `data-position` 必须具有匹配的 refs、精确新路径与行号；缺失、过期或不一致时不标记。标记的坐标键是：

```text
(repo_relative_path, new_line_number)
```

服务端负责将有效 Build 证据映射到当前 MR：保留有证据支持的未改行命中、跟随行移动、将明确的新改代码标为未覆盖，并对无法验证的源码或坐标保留未知状态。复制相同文本本身不能借用历史覆盖。插件只展示这些结论，不重新计算继承。

正式 Build 报告与 MR 投影分别展示。有效的独立 Build 证据可在正式当前 Build 报告尚不可用时更新适用的 MR 行。缓存与标签页授权绑定 Cycle、generation、presentation、文件及页面身份；过期或被拒绝的响应清除相应标记，迟到响应不能覆盖新授权。页面可见时继续刷新 metadata，即使已有成功报告。

新内容脚本请求 schema 2，对不兼容服务端明确拒绝标记；不会将旧 schema 1 报告当作当前 MR 映射结果。

## 服务端接口与兼容性

部署步骤见 [CodeCoverageServer 指引](https://github.com/cx-z/CodeCoverageServer/blob/main/README.zh-CN.md)。扩展需要 `config/server.json` 中启用 `"anonymous_read": true`，并仅调用以下固定只读接口（resolver 虽使用 POST，但不修改状态）：

```text
GET  /health
POST /api/v1/integrations/gitlab/merge-request-coverage/resolve
GET  /api/v1/cycles/<cycle_id>/report
GET  /api/v1/cycles/<cycle_id>/report/files/<file_id>
```

摘要请求包含 `schema_version`、当前 `mr_url` 与页面选择的 `page_version`；文件请求增加已签发的 `presentation_id` 和 `file_id`。服务端使用自己的 GitLab 凭证验证注册 host、项目路径、MR IID、版本与 refs，并返回 `can_annotate`、`should_poll` 及完整计数和文件身份。服务地址必须能从 Chrome 访问，明文 HTTP 仅用于 loopback 或可信内网。

Android 的可选 `X-Coverage-Engine` / `X-Coverage-Variant` 响应头用于引擎和 variant 标签，不改变 resolver 身份结构或行校验。MR resolver / presentation schema 2 与正式 report schema 1 是不同协议层。

GitLab 兼容性按 DOM 结构判断，不承诺固定版本区间。UI 无法唯一识别时显示不支持并停止标记。Firefox、Safari 及其他 Chromium 浏览器尚未验证或支持。

## 隐私与权限

| 权限 | 用途 |
| --- | --- |
| `storage` | 保存服务地址与已授权的 GitLab origins |
| `scripting` | 为授权 origin 注册内容脚本 |
| `tabs` | 读取标签页 URL，识别授权流程中的 MR 页面 |
| 可选 HTTPS host 访问 | 连接用户授权的 GitLab origin |
| 可选 HTTP / HTTPS host 访问 | 连接用户填写的准确服务 origin |

内部构建额外声明预设 origins 的静态 `host_permissions`。扩展没有 Cookie、`webRequest`、浏览历史或 GitLab 写权限，不保存或发送 operator Token。内容脚本不能请求任意 URL，Service Worker 仅访问固定报告接口。

无分析追踪、遥测、广告或第三方数据服务。扩展只读取所需 MR 路由、仓库相对路径与新侧行号，不收集或传输 GitLab 源码文本。完整说明见 [PRIVACY.md](PRIVACY.md)。

## 开发与排障

在本仓库根目录运行 Node.js 内置测试：

```bash
node --test tests/*.test.js
```

测试使用虚构 GitLab fixtures，无需联网，覆盖路由、协议、四种状态、精确行身份、懒加载、代际切换、授权与异步取消。渲染按视口调度，最多四个文件请求并发；不自动展开折叠文件，且跳过未变化的标记与摘要。

主要模块：`src/background/` 管理请求与标签页授权；`gitlab-url.js` 和 `gitlab-dom-adapter.js` 识别页面；`coverage-renderer.js` 与 `file-annotations.js` 负责展示和有界调度；`src/shared/contracts.js` 验证响应；`src/options/` 负责设置和权限。DOM 维护细节见 [docs/dom-validation.md](docs/dom-validation.md)。

无报告或项目未登记时先检查服务端；授权、DOM 或标记问题提交到 [本仓库 Issues](https://github.com/cx-z/GitLabCoverageExtension/issues)。不要提交私有页面 HTML、截图、业务源码、凭证或运行数据。平台端到端流程见 [Hub 接入指南](https://github.com/cx-z/CodeCoverageHub/blob/main/docs/getting-started.md)。

## 许可

[Apache License 2.0](LICENSE)。
