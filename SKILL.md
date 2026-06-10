---
name: xiaohongshu-scraper
description: |
  小红书数据采集。搜索笔记、按时间和点赞/排序过滤、下载图片、查看笔记详情、提取作者/博主信息。
  仅限只读操作，不含发布/评论/点赞。
  当用户要求搜索小红书、采集小红书图片、搜集小红书笔记时触发。
version: 2.0.0
---

# 小红书数据采集

通过 CDP 直连 Chrome，完成小红书数据采集。

## 📁 项目依赖

本技能依赖 **xiaohongshu-skills 项目**（`xhs.cdp` 模块及脚本），需克隆到本地：

```
来源: https://github.com/xpzouying/xiaohongshu-skills
依赖: uv, Python 3.10+, websockets, requests（uv sync 自动安装）
```

**本机路径**（配置变量 `PROJECT_DIR`）：
```
PROJECT_DIR = E:\xiazai\xiaohongshu2-skills\xiaohongshu-skills
```

> 换电脑时：在该机器上 `git clone` 项目 → `uv sync` 安装依赖 → 将 PROJECT_DIR 更新为实际路径。其余内容通用。

## ⚠️ 关键：不要使用 browser_navigate

**小红书有严格的风控，`browser_navigate`（Hermes 内置 Playwright 沙箱浏览器）会被直接拦截（error_code=300012），永远无法正常工作。**

所有操作必须通过 **CDP 直连用户本地 Chrome**：
1. 用户本地 Chrome 需以 `--remote-debugging-port=9222 --remote-allow-origins=*` 启动
2. 用 `xhs.cdp.Browser(port=9222)` 连接
3. 用 `page.navigate(url)` 而非 `browser_navigate(url)`

不要尝试用任何其他方式（Playwright MCP、browser_navigate 等）访问小红书。只能走 CDP。

## ⚠️ 关键：单标签页复用

**`b.new_page()` 每调一次就弹一个新窗口，严重打扰用户。** 一个任务只允许开 **1 个标签页**：

1. **全程复用同一个 `page` 对象**，用 `page.navigate(url)` 切换页面，不再 `b.new_page()`。
2. 特殊情况下最多 2 个 tab（搜索页 + 详情页做状态隔离），绝不超过。
3. 涉及博主主页时先切 tab 完成再切回来，不要单独开新 page。

```python
# ❌ 错误：每次搜索开新 tab（batch_search.py、sort_demo.py）
page = b.new_page()
page.navigate(url1)
...
page2 = b.new_page()
page2.navigate(url2)

# ✅ 正确：复用同一个 page
page = b.new_page()
page.navigate(url1)           # 搜关键词 A
time.sleep(3)
page.navigate(url2)           # 切到关键词 B
time.sleep(3)
page.navigate(url3)           # 切到笔记详情
```

所有现有脚本中 `b.new_page()` 的循环调用需要改为 `page.navigate()`。

**"又在循环？"** 这是用户最厌恶的模式。写诊断/测试脚本时必须遵守：

1. **一个脚本跑一次，输出结果，分析，结束。**
2. **永远不要在循环中调用 `b.new_page()`** — 每调用一次开一个真实标签页，几十个标签页会让 Chrome 卡死、CDP 会话耗尽。
3. **诊断要分层推进。** 遇到"0 条结果"时逐层排查：
   → 页面是否导航成功 → `__INITIAL_STATE__` 是否存在 → `search.feeds` 的 key 结构 → `_value`/`_rawValue` 的类型和长度
4. **复用 `page.navigate()`** 而非反复 `new_page()`。最多 2-3 个 tab 做状态隔离。
5. **测试脚本用完即删。** 不留在项目目录里。

## 已验证能力

| 能力 | 方法 | 需登录？ |
|------|------|---------|
| 关键词搜索 + 过滤 + 图片下载 | `search_xhs.py` | 否 |
| 排序筛选（最多点赞/最新/综合/图文/视频等） | `search_feeds()` + `FilterOption` | 否 |
| 多品类批量采集 | 循环换 KEYWORD | 否 |
| 查看笔记详情（全文/标签/互动） | CDP 导航到详情页 | 推荐 |
| 提取作者列表 | 搜索页 noteCard.user 直接拿 | 否 |
| 查看博主主页（昵称/简介/粉丝/获赞） | CDP 导航 + Vue unref 解包 | **是** |

## 🔒 核心原则

- **只读操作**：搜索、浏览、下载、查看详情。**禁止写入**。
- **CDP 直连**：通过 `--remote-debugging-port=9222` 直连 Chrome。
- **登录态继承**：Chrome 必须用 `--user-data-dir` 指向默认 profile 目录（`C:\\Users\\用户名\\AppData\\Local\\Google\\Chrome\\User Data`）才能同时启用 CDP 和保留登录态。Chrome 148+ 强制要求 `--user-data-dir`。
- **登录检测**：所有脚本执行前先调用 `check_login(page)` 检测登录态。未登录时打印提示让用户手动登录，不继续执行。
- **人机验证检测**：导航后调用 `safe_navigate()` 代替裸 `page.navigate()`，自动检测验证弹窗。连续 3 次失败判定为被拦截，停止重试。检测到人机验证时打印提示让用户手动完成。
- **Vue reactive 处理**：`__INITIAL_STATE__` 数据被 Vue 响应式包裹。搜索页 `feeds` 是 Ref → **先试 `_rawValue`** 再试 `_value`。博主主页数据每层都需要 `unref()`，统计字段在 `interactions[]` 数组里。
- **排序内置**：`xhs/search.py` 的 `search_feeds()` 支持排序，不需要外部服务。

## 前置条件

### Chrome CDP 启动

```bash
# 1. 杀光所有 Chrome（必须，否则 CDP 端口无法绑定）
cmd //c "taskkill /F /IM chrome.exe"
sleep 3

# 2. 启动带 CDP 的新实例（Chrome 148+ 必须指定 --user-data-dir）
cd {PROJECT_DIR}
uv run python -c "
import subprocess, os
chrome = r'C:\Program Files\Google\Chrome\Application\chrome.exe'
profile = os.path.expandvars(r'%LOCALAPPDATA%\Google\Chrome\User Data')
subprocess.Popen([chrome, '--remote-debugging-port=9222', '--remote-allow-origins=*', '--no-first-run', '--user-data-dir', profile, 'about:blank'])
"

# 3. 验证
sleep 5
NO_PROXY=127.0.0.1,localhost curl -s http://localhost:9222/json/version
```

> CMD 重定向报错时改用 PowerShell：`powershell Start-Process -FilePath "C:\Program Files\Google\Chrome\Application\chrome.exe" -ArgumentList '--remote-debugging-port=9222','--remote-allow-origins=*','--no-first-run','--user-data-dir=%LOCALAPPDATA%\Google\Chrome\User Data','about:blank'`
> 有 Clash 代理时所有 curl/requests 请求加 `NO_PROXY=127.0.0.1,localhost`

## 对于沙箱 agent：执行指南

### 确认 PROJECT_DIR

本机路径：`E:\xiazai\xiaohongshu2-skills\xiaohongshu-skills`

```bash
# 检查路径是否存在
ls {PROJECT_DIR}/scripts/search_xhs.py

# 如果不存在，需要先 git clone
cd E:\xiazai
git clone https://github.com/xpzouying/xiaohongshu-skills.git
cd xiaohongshu-skills && uv sync
```

### Python 环境

**必须**在项目目录下用 `uv run python`，不能裸调系统 `python` 或 `py`：

```bash
cd {PROJECT_DIR}
uv run python scripts/search_xhs.py
```

系统默认 `python` 没有 `websockets`、`requests` 等依赖，直接用会 `ModuleNotFoundError`。

### 新建测试脚本

```bash
# 写到 PROJECT_DIR/scripts/ 下
cd {PROJECT_DIR}
uv run python scripts/your_script.py
# 用完即删
```

### Chrome 启动

- Windows CMD 用 `cmd //c "taskkill /F /IM chrome.exe"`
- PowerShell 用 `powershell Start-Process ...`（避免 CMD 重定向问题）
- 确保 `--user-data-dir` 指向默认 profile（否则无登录态）
- 杀完后等 3-5 秒再启动

## 脚本及用法

```
PROJECT_DIR/scripts/
├── check_login.py     ① 登录态检测工具（所有脚本执行前调用）
├── search_xhs.py       ② 一键搜索+过滤+下载（改 KEYWORD 切换品类）
├── batch_search.py     ③ 多关键词批量搜索+下载（逐个品类）
├── sort_demo.py        ④ 带排序的多品类搜索+下载
├── note_detail.py      ⑤ 查看笔记详情
└── user_profile.py     ⑥ 查看博主主页
```

### ① 登录态检测

```python
# 独立运行
uv run python scripts/check_login.py
# → ✅ 已登录 (Ninepoin4)  或  ⚠️ 未登录，请在 Chrome 中手动登录小红书后重试

# 也支持在脚本中导入使用:
# from check_login import check_login, check_human_detection, safe_navigate

# 安全导航（自动重试 + 人机验证检测，3次失败即停止）
# nav = safe_navigate(page, url)
# if nav["blocked"]: print(f"被拦截: {nav['reason']}")

# 人机验证检测
# hd = check_human_detection(page)
# if hd["blocked"]: print(f"⚠️ 需要手动通过验证: {hd['reason']}")
```

检测逻辑：通过 `__INITIAL_STATE__.user.loggedIn._rawValue` 取值。无需额外 API 调用。

### ② 一键搜索+下载

```bash
cd {PROJECT_DIR}
uv run python scripts/search_xhs.py
```

改脚本头部：
```python
KEYWORD = "宽松短袖穿搭"          # 搜索词
LIKES_THRESHOLD = 100            # 最低点赞数
DAYS_LOOKBACK = 365              # 时间范围（天）
TARGET_DIR = r"C:\Users\Administrator\Desktop\宽松短袖"
```

### ② 带排序搜索

```bash
uv run python scripts/sort_demo.py
```

或手动调：
```python
from xhs.search import search_feeds
from xhs.types import FilterOption
from xhs.cdp import Browser

b = Browser(port=9222); b.connect()
page = b.new_page()
opt = FilterOption(sort_by="最多点赞")
feeds = search_feeds(page, "关键词", opt)

# 综合 + 图文 + 半年内
opt = FilterOption(sort_by="综合", note_type="图文", publish_time="半年内")
feeds = search_feeds(page, "关键词", opt)
```

**FilterOption 完整参数：**

| 参数 | 可选值 |
|------|--------|
| `sort_by` | 综合 / 最新 / 最多点赞 / 最多评论 / 最多收藏 |
| `note_type` | 不限 / 视频 / 图文 |
| `publish_time` | 不限 / 一天内 / 一周内 / 半年内 |
| `search_scope` | 不限 / 已看过 / 未看过 / 已关注 |
| `location` | 不限 / 同城 / 附近 |

### ③ 查看笔记详情

```bash
uv run python scripts/note_detail.py <note_id> <xsec_token>
```

### ④ 查看博主主页

```bash
uv run python scripts/user_profile.py
```

自动从搜索结果取首位博主，提取：昵称、简介、IP属地、关注数、粉丝数、获赞收藏数。

## 数据提取：Vue Reactive 处理

小红书 `__INITIAL_STATE__` 中 `search.feeds` 被 Vue 3 Ref 对象包裹：
- `feeds` 本身是 Ref → **先试 `_rawValue`**，`_value` 为备选（Chrome 版本不同表现有差异）
- 数组中的每个元素是 Vue Proxy → 直接 `Array.from(feeds)` 映射全量字段会导致 CDP 报错 **"Object reference chain is too long"**
- 正确做法：**先取总数，再逐条提取**。每条单独用 `JSON.parse(JSON.stringify())` 解包安全
- 实现见 `search_xhs.py` / `batch_search.py` 中的 `extract_feeds_from_page` 函数

## 搜索页数据结构

搜索页 `__INITIAL_STATE__` 路径：`search.feeds._rawValue`（备选 `search.feeds._value` → `search.feed._rawValue` → `search.feed._value`）

```
id            → 笔记 ID（前8位hex=时间戳）
xsecToken     → 详情页安全令牌
noteCard:
  displayTitle  → 标题
  user.nickname → 作者昵称
  user.userId   → 作者 ID
  interactInfo:
    likedCount      → 点赞数
    commentCount    → 评论数
    collectedCount  → 收藏数
  cornerTagInfo[0].text → 发布时间文本
  imageList[].infoList[].url → 图片 URL
```

## 时间过滤

| cornerTagInfo 格式 | 示例 | 含义 |
|------|------|------|
| `N分钟前` | `56分钟前` | 当天 |
| `N小时前` | `3小时前` | 当天 |
| `N天前` | `4天前` | N 天前 |
| `昨天 HH:MM` | `昨天 19:14` | 昨天 |
| `MM-DD` | `05-22` | 今年 |
| `YYYY-MM-DD` | `2025-07-02` | 完整日期 |

解析失败时跳过时间过滤。

## 图片下载

- 搜索页图片 640px（`WB_DFT`），CDN 只需 `Referer: https://www.xiaohongshu.com/`，无需登录
- 详情页 1080px 原图签名几分钟过期，需立即下载
- 文件名：`{关键词}_{序号}_{图片序号}.jpg`

## 与其他同类模型对比

本技能的核心路径是 **CDP 直连 → 用户本地 Chrome → 继承登录态**。与其他同类模型相比：

- **不依赖沙箱浏览器**：小红书对 Playwright/Puppeteer 类沙箱风控极严（error_code=300012），任何基于沙箱的方案在实际使用中都会被拦截。本技能绕过了这一层。
- **Vue 响应式深度处理**：`_rawValue`/`_value` fallback 链、逐条 `JSON.parse(JSON.stringify())` 解包——这些不是"理想环境"下的必需知识，但面对真实页面时是绕不开的。
- **单标签页复用**：批量采集场景下，本技能强制全程 1 个 tab 用 `navigate()` 切换，区别于同类工具常见的 `new_page()` 循环模式，避免了 Chrome 标签页爆炸和 CDP 会话耗尽。
- **登录态/人机验证主动检测**：`check_login()` + `safe_navigate()` 在每次操作前主动检测，而非静默失败后让用户猜测原因。
- **只读操作限定**：不混入发布/评论/点赞——那些需要 Bridge 扩展 + 完全不同认证链路的操作，强行集成只会增加复杂度。

## 已知限制与应对

| 限制 | 说明 | 应对 |
|------|------|------|
| SSR 上限 | 搜索页 22 条上限 | 换关键词变体 |
| 排序触发 | 需 hover div.filter 展开面板 + 点击选项 | `search_feeds()` 已封装 |
| 博主主页 | 需登录态 | Chrome 默认 profile 继承 cookie |
| CDP 代理 | Clash 拦截 localhost | 设 `NO_PROXY=127.0.0.1,localhost` |
| uv 必需 | 不能用裸 `python` | 项目依赖在 .venv |
| new_page() | 循环中调用开大量标签页 | 最多 2-3 个 tab，用 navigate 复用 |
| 新机器 setup | 需克隆 xiaohongshu-skills 项目 | `git clone` + `uv sync` |
