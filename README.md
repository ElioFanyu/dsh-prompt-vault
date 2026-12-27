# dsh-prompt-vault

一个 DSH Web 插件：把常用的提示词存成**本机的 Markdown 文件**，在任意会话里一键插入复用。

解决的问题很具体：你在会话里写出一段好用的提示词，它只活在这次对话里；换个会话、
换台机器就找不回来了。装上这个插件之后，提示词变成磁盘上一条 `.md`，
Obsidian、Git、记事本都能直接打开——而且输入框工具栏里随时能插回来。

**文件才是唯一真相。** 没有私有数据库、没有导出按钮：库就是一堆带 frontmatter 的
Markdown 笔记。把 `vaultDir` 指到 Obsidian 库里的文件夹，它同时就是一个笔记文件夹。

## 它解决了什么

| | |
| --- | --- |
| 提示词不再被困在会话里 | 存成 `.md`，任何会话、任何时间都能插回输入框 |
| 不锁定格式 | 纯 Markdown + YAML frontmatter，Obsidian / Git / 任意编辑器都能读 |
| 搜索框即输入框 | 直接粘贴一段提示词，点保存就成为一条笔记 |
| 可编辑 | 点铅笔改标题/标签/正文，**文件名保持不变**，上一版自动进 `.history/` |
| 误删可救 | 删除是软删除，文件移到 `.trash/` 并带时间戳 |
| 模型也能用 | 暴露 `prompt_vault` 工具，让模型自己保存、读取、导入提示词 |

## 用起来是什么样

输入框工具栏左侧多一个「提示词」按钮，点开是一个面板：

- **点一行** → 这条提示词的正文插入到光标处（先插入一条空行，再接正文）
- **搜索框** → 同时也是输入框：直接粘贴一段提示词，点右侧「保存」或按 `Ctrl+Enter`，
  就存成一条新提示词（标题取正文首行）。下方还会出现「＋ 把『……』保存为新提示词」，
  想先改标题和标签就点旁边的「先改标题…」。
  短的单行输入仍然当作搜索过滤；**多行长文本不再过滤列表**，这样贴完还能看到全库。
- **铅笔「编辑」** → 打开表单改标题、标签、正文；**文件名保持不变**，上一版自动归档
- **新建** → 空白表单，手写一条
- **存草稿** → 把输入框里现在的内容存成一条新提示词
- **删除** → 点两次确认；默认移到 `.trash/`，可以找回
- **库目录** → 面板底部显示当前目录

## 模型工具 `prompt_vault`

`action` 取：

| action | 作用 |
| --- | --- |
| `list` | 列出全部提示词（标题、id、标签、预览） |
| `get` | 读一条的完整正文 |
| `save` | 新建或覆盖一条（给 `id` 就是改，不给就是建） |
| `import` | 把磁盘上的文本文件导入成提示词 |
| `remove` | 删除一条 |
| `where` | 返回库目录与统计 |

所以「把这个文件存进提示词库」只要一句话：`import` 会直接读那个文件，
不必先把全文贴进对话。

## 安装

```bash
dsh plugin --profile <profile> add link:<本仓库路径>
```

或用 `plugin_manager` 的 `install_bundle`，`target` 传本仓库的绝对路径。
装完刷新页面，输入框工具栏就会出现「提示词」按钮。

要求 DSH `>=0.2.1-rc.3 <0.5.0-0`，Node `>=20`。已在 **0.4.0-rc.1** 上适配并验证。

## 存到哪

默认是 `%DSH_HOME%/prompt-vault`（Windows 上通常是
`C:\Users\<你>\.dsh\prompt-vault`）。想让它进 Obsidian 库，把这个目录改成
Obsidian 库里的一个子文件夹即可——例如 `D:/Workspace/Obsidian/提示词`。

改法：编辑 profile 的 `cordis.patch.yml`，找到本插件的行，改 `vaultDir`：

```yaml
- id: dsh-prompt-vault
  name: '@local/dsh-prompt-vault'
  config:
    vaultDir: 'D:/Workspace/Obsidian/提示词'
```

改完重启 DSH。同一目录下已有的 `.md` 会被直接识别成提示词，不需要导入。

## 文件格式

```markdown
---
title: 雨夜便利店街角
tags: [生图, 场景]
created: "2026-11-10T05:29:57.372Z"
updated: "2026-11-10T05:29:57.372Z"
description: 请制作一个雨夜便利店街角小场景…
---
（正文）
```

`title` / `tags` / `created` / `updated` / `description` 由插件读写；
**你在 Obsidian 里加的其它属性（`aliases`、`cssclass`……）原样保留**，
不会被一次保存冲掉。没有 frontmatter 的普通 `.md` 也能直接当提示词用。

## 安全与可靠性

- 正文写入是原子的（临时文件 + 重命名），不会留下写了一半的提示词
- 覆盖已有提示词之前，上一版存进 `.history/<id>/`，最多留 `historyLimit` 份（默认 20）
- 删除是软删除：文件移到 `.trash/`，带时间戳
- 超过 `maxFileBytes`（默认 256 KiB）的文件在列表与读取时跳过，并说明原因
- id 不允许 `/`、`\`、`..`、结尾的点或空格，也不允许 Windows 设备名（`con`、`nul`……）
- HTTP 通道的写操作只接受本机回环地址

## 配置项

| 键 | 默认 | 说明 |
| --- | --- | --- |
| `vaultDir` | `''`（`<DSH_HOME>/prompt-vault`） | 提示词目录；填 Obsidian 库里的文件夹即可共存 |
| `maxFileBytes` | `262144` | 单个提示词文件的上限，超过就跳过 |
| `historyLimit` | `20` | 每条提示词保留的历史版本数；`0` 关闭历史 |
| `softDelete` | `true` | 删除时移到 `.trash/` 而不是直接删 |

## 目录结构

```
dsh-prompt-vault/
  package.json          bundle 清单（dsh.bundle.patch + dsh.client）
  cordis.patch.yml      插入插件行与默认配置
  lib/index.js          Host：存储、frontmatter、HTTP 通道、prompt_vault 工具
  lib/client.js         Client：工具栏按钮、列表、编辑表单、搜索框保存
  locale/{zh,en}.json   Plugin Manager 里显示的标题、说明与详情页声明
  docs/DETAIL*.md       插件详情页（单图），DETAIL.md 英文 / DETAIL.zh.md 中文
  docs/preview*.svg     详情页配图（640×300，无文字，中英共用一套画法）
  test/host.test.js     Host 测试：存储、归档、frontmatter、危险 id
  test/ui/              Client 渲染测试（stub React，不是浏览器测试）
  icon.svg              插件图标
```

## 测试

```bash
npm test
```

23 个用例，分三类：

- **Host**（`test/host.test.js`）：编辑保持文件名、历史归档是改前内容、历史数量上限、
  外部 frontmatter 不被冲掉、正文里出现 `---` 能原样往返、危险 id 被拒、软删除可找回。
- **Client**（`test/ui/`）：把 `lib/client.js` 按浏览器的方式加载进 `vm`，用 stub React 渲染
  出真实元素树，检查编辑表单预填、搜索框是 `textarea` 且保留换行、空正文禁用保存、
  删除需二次确认、portal 声明了 macOS 窗口拖拽排除，以及**每个渲染出来的 class 都有
  对应样式规则**（拼错的 class 会渲染成无样式控件，语法检查看不出来）。
- **展示资源**（`test/display.test.js`）：图标是 36×36 且不自带底板、SVG 引用无悬空 id、
  无脚本/`foreignObject`、locale 声明了 `meta.detail` 且文件真实存在、详情页恰好一行图片、
  manifest 的 `exports`/`files` 覆盖了这些资源。这些资源由 Plugin Manager 在不激活插件时
  读取，路径写错只会退化成默认图标，不会报错，所以需要单独测。

这两个 Client 测试**不是浏览器测试**：它们验证结构，不验证视觉。真实渲染需要在
DSH 里打开面板确认。

## 版本适配记录

最新一轮适配目标是 **0.4.0-rc.1**，上一轮是 0.3.0-rc.2，再上一轮 0.3.0-rc.1。

### 0.3.0-rc.4 → 0.4.0-rc.1（2.0.0）

- `engines.dsh` 上界从 `<0.4.0-0` 抬到 `<0.5.0-0`，放行 0.4.0-rc.1。
- 按 0.4 升级指南逐条核对：本插件只用到 `conversation.input.left` 槽位、
  `InputActions` 与 `--dsw-alias-*` 主题 token；`conversation.chat.node` 的宽度变量重置
  与 `conversation.input.left`（在输入区）无关，滚动标记、关联服务键、`ctx.on` 选项等
  也不涉及。0.4.0-rc.1 运行实例上注册项 `dsh-prompt-vault` 为 `active: true`。
- `test/display.test.js` 里的上界断言同步改为 `<0.5.0-0`；`npm test` 24/24 通过。

### 0.3.0-rc.1 → 0.3.0-rc.2

指南只新增一节「自动电脑操作从可选组合包移入内置插件配置」（`v0.3.0-rc.1`），
外加 `v0.3.0-rc.2` 一节讲 `make clean` 时清理旧 CUA 原生构建产物——两者都与本插件无关。

在 rc.2 上把插件依赖的每一个面重新核对了一遍，全部照旧：

- `conversation.input.left` 槽位 —— 注册项 `dsh-prompt-vault`（order 6）仍 `active: true`
- `webServer.register`（prefix 路由）—— 未注册路径回 404，`/dsh-prompt-vault/config` 与
  `/list` 回 401（路由在，只是命令行客户端没有 GUI 的凭据）
- `tools.register` —— `prompt_vault` 的 `where` 正常返回库目录与条数
- `InputActions` —— `captureInsertion()` 仍是 `({...this.caretSpan(), draftRev: this.rev})`，
  `insertText(text, span)` 与 `setDraft(text)` 都还在
- `slots.register` 的 `locale` 选项 —— 仍是合法字段
- 12 个 `--dsw-alias-*` 主题 token —— `Theme.listTokens` 里全部仍在

`engines.dsh` 的上限 `<0.4.0-0` 本来就覆盖 rc.2，所以这一轮只升版本号，不动声明。

### 0.2.2-rc.5 → 0.3.0-rc.1

从 rc.5 到 0.3.0-rc.1，指南新增 6 节（`v0.2.2-rc.5`、`v0.2.3-alpha.1`～`v0.2.3-alpha.4`、
`v0.3.0-alpha.1`）。逐条核对后，落在本插件用到的面上的只有 Client 侧这几条：

| 变更 | 是否影响本插件 |
| --- | --- |
| 客户端插件运行在 React 19 上（alpha.2） | 否，只用 `useState` / `useRef(null)` / `useEffect` / `useSyncExternalStore` / `createElement` / `createPortal`，没有 React 19 移除的 API |
| 每个 Slot 组件收到必需的 `useTheme` 标准 prop（alpha.2） | 否，组件把 `props` 整体透传，多出来的 prop 不参与渲染 |
| `ui-slots` / `ui-primitives` / `ui-dockkit` 改为 `immediately` 动态插件包（alpha.2） | 否，只按服务名依赖 `slots` 与 `locale`，不 import 这三个包 |
| Component Factory / list slot 新增 DOM 根元素（alpha.2） | 否，`>` 选择器与 `parentElement` 只作用于插件自己的 DOM，不跨 slot 边界 |
| `conversation.session.panel.indicator` 移除（alpha.3） | 否，不使用会话面板角标 |
| `@deepseek-ai/dsh-client-ui-rewind` 移除（0.3.0-alpha.1） | 否，不使用 rewind |
| Node 24.22.3+ / 26.13.1+ 要求（alpha.1） | 否，插件自身仍声明 `node >=20` |

其余各节都不涉及本插件使用的接口：Session data 重构、exec-host 改名、session panel activities、
projection 的发布与停摆、Forge 列表查询、pi-ai 模型目录、CUA、PTC 协议、office 技能合并、
个性化推荐与 deepseek-chat-import bundle 移除等。

在 0.3.0-rc.1 运行实例上实测过的接口：

- `engines.dsh` —— 上限从 `<0.3.0-0` 放宽到 `<0.4.0-0`（下限仍是 `>=0.2.1-rc.3`）；
  `plugin_manager` 的兼容性校验回 `applied`，不再报 `incompatible-version`
- `tools.register` —— `prompt_vault` 工具注册成功，`where` 返回真实库目录与当前条数
- `webServer.register`（prefix 路由）—— 路由表里确有该前缀：未注册路径回 404，
  `/dsh-prompt-vault/config` 与 `/list` 回 401（路由在，只是命令行客户端没有 GUI 的凭据）；
  `WebRoute.handler(req, res, peer?)` 的签名与「`auth` 默认必须有凭据」都没变
- `conversation.input.left` 槽位 —— 注册项 `dsh-prompt-vault`（order 6）状态为 `active: true`
- `InputActions` —— `captureInsertion()` 仍是 `({...this.caretSpan(), draftRev: this.rev})`，
  `insertText(text, span)` 与 `setDraft(text)` 均仍在
- `locale` 服务 —— `getSnapshot` / `subscribe` / `bind(ns)` 仍在；`slots.register` 的 `locale` 选项仍是合法字段
- 12 个 `--dsw-alias-*` 主题 token —— `Theme.listTokens` 全部仍在
- `data-window-drag-exclude` —— `dsh-web-frontend` 的 CSS 仍在读取该属性（仅 macOS 生效）
- `dsh.client` 的 `immediately` —— `dsh-client-modules` 仍支持

### 0.2.1-rc.3 → 0.2.2-rc.5

按 DSH 升级指南逐条核对过从 `0.2.1-rc.3` 到 `0.2.2-rc.5` 的变更。

指南目录里**没有 `v0.2.2-rc.2` 一节**，即 rc.2 → rc.3 之间没有文档记录的破坏性变更。
rc.3 → rc.5 之间新增了两节，各一项，均与本插件无关。

| 变更 | 是否影响本插件 |
| --- | --- |
| 自定义 Client 浮层需显式声明 macOS 窗口区域（rc.1） | **是**，已修：面板加上 `data-window-drag-exclude` |
| `BundleInfo.update` 取代 `updatable`（rc.1） | 否，不读 `listBundles()` |
| `Session.append` 支持数组重载（rc.1） | 否，不替换该方法 |
| DeepSeek 拒答错误码改为 `CONTENT_REFUSED`（rc.3） | 否，不处理 LLM 错误码或 `turn/end` 错误 |
| DeepSeek 模型的网页搜索默认走旧版 Messages 搜索（rc.4） | 否，不涉及搜索提供方 |
| Reasoning Body Slot 改用 `rawText`（rc.4） | 否，不向 `conversation.chat.reasoning.body` 贡献内容 |
| 模型列表自动刷新（rc.4） | 否，不缓存模型列表 |
| `SandboxUnsupportedPolicyError` 移除（rc.4） | 否，未导入该包 |
| 账号通知 / Forge / CUA / 终端 / Web 搜索计费 | 否，均未使用 |
| `dsh-doc` 取代 Creator 模式技能 | 否，与运行时代码无关 |

在 0.2.2-rc.5 上逐项实测过的接口：

- `ctx.tools.register` —— `prompt_vault` 工具注册成功，六个 action 全部可用（另起一个
  agent 独立跑完 where/list/save/get/remove/list 六步）
- `webServer.register`（prefix 路由）—— `/dsh-prompt-vault/*` 的 save/get/remove
  在运行实例上完整往返，多行正文保真
- `conversation.input.left` 槽位 —— 注册项 `dsh-prompt-vault` 状态为 `active: true`
- composer 的 `captureInsertion` / `insertText` —— 从 rc.5 的 client bundle 中读出原文，
  仍是 `({...this.caretSpan(), draftRev: this.rev})` 与 `insertAsyncText(span, text)`，未变
- 14 个 `--dsw-alias-*` 主题 token —— `Theme.listTokens` 全部仍在
- `dsh.client` 声明 —— rc.5 的校验器仍只接受 `platform` / `inject` / `external` / `immediately`
- `meta.detail` / `detailMaxBytes` / `detailImageMaxBytes` —— rc.5 的 Plugin Manager 仍支持
- `data-window-drag-exclude` —— rc.5 的 `dsh-web-frontend` 仍在读取该属性



## 已知限制

- 编辑表单里的「保存」用现有 id 覆盖同一条笔记，**不会改名**——重命名请自己改文件名，
  或在 Obsidian 里改。这是有意的：改名会打断 Obsidian 里的 `[[链接]]`。
- 面板没有做 Markdown 预览，编辑器就是纯文本（提示词本来就该是纯文本）。
- 没有做跨设备同步；把 `vaultDir` 指到同步盘（或 Git 仓库）就是同步方案。
- 插入走的是 composer 的 `insertText`；如果插入点已失效（面板开着时输入框内容变了），
  会明确提示重新点一次，而不是猜着追加。

## License

MIT
