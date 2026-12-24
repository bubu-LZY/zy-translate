# zy-translate

> 按需双语网页 / 选中文字翻译油猴脚本 —— 免费翻译入口开箱即用，也可接入任意 OpenAI 兼容大模型。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.8.0-orange.svg)](zy-translate.user.js)
[![GitHub Pages](https://img.shields.io/badge/docs-online-0d9488.svg)](https://bubu-lzy.github.io/zy-translate/)

**在线介绍页：** https://bubu-lzy.github.io/zy-translate/

## 程序介绍

`zy-translate` 是一个运行在浏览器中的 Userscript（油猴脚本），用于把外文网页「按需」翻译为中文或其他语言。它不改写网站本身，也不依赖任何浏览器扩展商店的付费 API：右下角一枚「译」字悬浮按钮，点开即可配置引擎、目标语言与显示方式，再点「翻译此页」或按 `Alt+Shift+L` 即可开始。

设计目标是**读得顺、不打断、可控**：

- **双语对照优先**：默认在每段原文下方追加青绿色译文，保留原始排版与上下文；也可一键切换为「替换原文」，且切换显示方式不需要重新请求翻译。
- **默认不自动翻译**：只有主动触发或勾选「访问网页时自动翻译」后才会翻译，避免打扰正常浏览。
- **零配置起步**：内置微软 Edge 免费翻译入口，同时提供 Google、MyMemory 免费入口，无需 API Key 即可使用。
- **可升级到 AI**：填写任意 OpenAI 兼容 `/v1/chat/completions` 接口，即可启用通用 / 学术 / 娱乐 / 办公 / 自定义五种翻译风格与自定义规则。
- **隐私友好**：API Key、联系邮箱、译文缓存全部只保存在浏览器本机；源码中不含任何硬编码密钥、账号或个人路径。

### 界面预览

![zy-translate 前端界面](docs/assets/ui-panel.png)

*右下角悬浮「译」按钮 + 四标签设置面板；正文以青绿色双语对照方式追加译文。*

## 功能介绍

### 1. 四种翻译引擎

| 引擎 | 说明 | 是否需要 API Key |
| --- | --- | --- |
| 微软翻译（Edge 免费入口） | 默认引擎，自动识别源语言，支持内置入口或自定义同协议地址 | 否 |
| Google 翻译 | 公开网页免费入口，适合可正常访问该服务的网络 | 否 |
| MyMemory | 免费翻译记忆服务，匿名约 5000 字符/天，填邮箱可提至 50000 字符/天 | 否 |
| AI 大模型 | 任意 OpenAI 兼容 Chat Completions 接口，支持自定义 Base URL、模型与额外请求参数 | 视接口而定 |

### 2. 五种 AI 翻译模式

仅在 AI 大模型引擎下生效，通过提示词控制风格，不改变目标语言与 JSON 输出契约：

- **通用**：自然、准确、流畅
- **学术**：术语准确、正式严谨，保留缩写、公式、引用与语气强弱
- **娱乐**：生动口语，保留梗、情绪与人物声音
- **办公**：简洁专业、商务得体，严格保留日期、金额、职责与行动项
- **自定义**：以用户填写的补充规则为主，可叠加到所选模式

### 3. 网页与划词翻译

- **整页翻译**：仅处理当前可见区域，滚动时自动预取相邻区块；支持「翻译 / 还原」切换。
- **划词翻译**：选中文本即出现圆形「译」按钮，点击后在原处下方显示译文卡片（单次最多 3000 字符）。
- **显示方式**：`下方添加（双语对照）` / `替换原文（仅显示译文）`，随时切换不重新请求。
- **12 种内置目标语言** + AI 模式下的自定义目标语言；自动识别任意源语言。
- **跳过非正文**：自动忽略代码、`code`/`kbd`/`button`、表单控件、隐藏元素与标记了 `data-lumen-ignore` 的区域。

### 4. 屏蔽网址（白名单式控制）

在「屏蔽网址」标签中每行添加一条规则，可添加多个，命中后即使开启自动翻译也会跳过（手动翻译不受影响）：

```text
example.com                 # 域名及所有子域名
*.example.org               # 通配子域名
example.net/docs            # 路径前缀
https://example.com/page    # 完整 URL 前缀
*://*.example.com/*         # 任意 * 通配符
# 开头的行会被忽略
```

支持一键「屏蔽当前网站」和「清空列表」。

### 5. 性能与稳定性

- **懒加载 + 预取**：按半屏分块，进入视口时才调度，并预取下方两个区块。
- **并发池 + 本机缓存**：并发数 1–8 可调；最多缓存 600 条译文，重复段落直接命中缓存。
- **极速模式**：默认发送 `reasoning_effort: none` 以关闭模型思考；接口不支持时自动去掉并重试。
- **容错与诊断**：超时、429 限流、返回格式异常均有明确中文提示；AI 批量返回缺条时自动拆分重试；面板提供「测试连接」与实时进度条。
- **Trusted Types 兼容**：界面通过 DOM API 构建，可在 YouTube 等启用严格 Trusted Types 的站点运行；界面样式隔离在 Shadow DOM 中，避免污染宿主页面。

## 安装与使用

1. 安装 [Tampermonkey](https://www.tampermonkey.net/) 或 Violentmonkey 等油猴脚本管理器。
2. 安装本脚本：
   - 直接点击 [安装 zy-translate.user.js](https://github.com/bubu-LZY/zy-translate/raw/main/zy-translate.user.js)；或
   - 在脚本管理器的「添加新脚本」中，粘贴本仓库 `zy-translate.user.js` 的全部内容并保存。
3. 打开任意外文网页，点击右下角「译」按钮打开设置面板，选择引擎与目标语言。
4. 点击「翻译此页」或按 `Alt+Shift+L` 开始翻译；再次按下可还原。
5. 可选：勾选「访问网页时自动翻译」，并在「屏蔽网址」中排除不想自动翻译的站点。

> **快捷键 / 菜单**：`Alt+Shift+L` 翻译 / 还原当前页面；油猴菜单中同样提供「翻译 / 还原当前页面（Alt+Shift+L）」。

## 隐私与数据安全

- 本仓库源码**不含**任何 API Key、访问令牌、账号邮箱、个人路径或私有接口地址；唯一出现的邮箱是输入框占位符 `you@example.com`。
- API Key、MyMemory 联系邮箱、设置项与译文缓存仅通过 `GM_setValue` 保存在当前浏览器本机。
- 使用免费引擎时，页面文字会发送给所选的微软 / Google / MyMemory 公开入口；使用 AI 引擎时，页面文字会直接发送给你在设置中填写的接口地址。请按自己的隐私需求选择引擎。
- 翻译模式与自定义规则仅作为 AI 提示词的一部分，不会应用于免费引擎。

## 目录结构

```text
zy-translate/
├── zy-translate.user.js       # 完整油猴脚本（单文件，无外部依赖）
├── README.md                  # 程序介绍与功能说明
├── LICENSE                    # MIT 许可证
└── docs/                      # GitHub Pages 静态介绍页
    ├── index.html
    └── assets/ui-panel.png    # 前端界面截图
```

## 许可

[MIT](LICENSE) © zy-translate contributors
