# xiaohongshu-scraper

Hermes Agent 技能 — 小红书数据采集，通过 CDP 直连本地 Chrome 完成搜索、过滤、下载。

[![version](https://img.shields.io/badge/version-2.0.0-blue)](SKILL.md)
[![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)

## 能力

| 能力 | 方法 | 需登录？ |
|------|------|---------|
| 关键词搜索 + 过滤 + 图片下载 | `search_xhs.py` | 否 |
| 排序筛选（最多点赞/最新/综合/图文/视频等） | `search_feeds()` + `FilterOption` | 否 |
| 多品类批量采集 | 循环换 KEYWORD | 否 |
| 查看笔记详情（全文/标签/互动） | CDP 导航到详情页 | 推荐 |
| 提取作者列表 | 搜索页 noteCard.user 直接拿 | 否 |
| 查看博主主页（昵称/简介/粉丝/获赞） | CDP 导航 + Vue unref 解包 | **是** |

## 架构

```
xiaohongshu-scraper (本技能)
    ├── SKILL.md          # 技能核心文档
    └── references/       # 7 篇深度参考
        ├── cdp-setup.md
        ├── search-workflow.md
        ├── sort-control.md
        ├── state-paths.md
        ├── vue-reactive-patterns.md
        ├── limitations.md
        └── tiered-diagnosis.md
              ↑ 知识层（独立发布）
              
xiaohongshu-skills (外部依赖)
    ├── xhs/cdp.py        # CDP Browser 封装
    ├── xhs/search.py     # search_feeds() + FilterOption
    └── scripts/          # 6 个可执行采集脚本
              ↑ 执行层（git clone + uv sync）
```

## 核心设计决策

### CDP 直连，不走 Playwright 沙箱

小红书风控拦截 `browser_navigate` 类沙箱浏览器（error_code=300012），无法使用。本技能通过 Chrome DevTools Protocol 直连用户本地 Chrome（`--remote-debugging-port=9222`），继承用户登录态和 cookie。

与其他同类模型相比，这一选择牺牲了"开箱即用"的便利性，换来了**实际可采集**的确定性——在真实风控面前，能跑的通比架构好看重要。

### 单标签页复用

`b.new_page()` 每调一次弹一个真实 Chrome 窗口。本技能强制一个任务只开 1 个 tab，全程 `page.navigate()` 切换。同类工具常见"每个搜索独立 tab"的做法在批量采集场景下会迅速耗尽系统资源。

### Vue 3 Reactive 深度处理

小红书 `__INITIAL_STATE__` 数据被 Vue 响应式包裹。本技能文档化了从 `_rawValue` → `_value` 的 fallback 链、`JSON.parse(JSON.stringify())` 解包技巧、以及"先取总数再逐条提取"以避免 CDP "Object reference chain is too long" 的实战经验。与其他同类模型相比，这些都不是"理想场景"下需要考虑的问题。

### 只读约束

搜索、浏览、下载、查看。不涉及发布/评论/点赞。这是刻意的——写入操作需要完全不同的认证链路（Bridge 扩展），强行混入只会增加复杂度。

## 依赖

- [xiaohongshu-skills](https://github.com/xpzouying/xiaohongshu-skills) — CDP 执行层
- Chrome 148+（必须 `--user-data-dir`）
- Python 3.10+ + uv

## 快速开始

```bash
# 1. 克隆执行层
git clone https://github.com/xpzouying/xiaohongshu-skills.git
cd xiaohongshu-skills && uv sync

# 2. 启动 Chrome CDP
taskkill /F /IM chrome.exe
chrome --remote-debugging-port=9222 --remote-allow-origins=* \
  --user-data-dir="%LOCALAPPDATA%\Google\Chrome\User Data" about:blank

# 3. 运行采集
uv run python scripts/search_xhs.py
```

## 许可

MIT
