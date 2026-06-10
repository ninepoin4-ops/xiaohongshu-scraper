# 小红书搜索+过滤+下载工作流

## 搜索页 __INITIAL_STATE__ 数据结构

小红书搜索页通过 SSR 将数据注入 `window.__INITIAL_STATE__`。

```
__INITIAL_STATE__
├── search
│   ├── feeds._rawValue  ← 优先路径（更可靠）
│   ├── feeds._value     ← 备选路径
│   ├── feed._value      ← 次备选
│   └── notes._value     ← 最后尝试
└── note.noteDetailMap   ← 笔记详情页的数据
```

## 提取 JS 片段

### 搜索列表

> ⚠️ **不能一次性提取所有 feeds 数据！** Vue Proxy 的循环引用会导致 CDP 报错 "Object reference chain is too long"。必须逐条提取，每条单独用 `JSON.parse(JSON.stringify())` 解包 Vue Proxy。

**第一步：获取总数和确认数据存在**

```javascript
(() => {
    const state = window.__INITIAL_STATE__;
    let feeds = state.search?.feeds?._rawValue
             ?? state.search?.feeds?._value
             ?? state.search?.feed?._value
             ?? [];
    return { type: typeof feeds, isArr: Array.isArray(feeds), len: feeds.length };
})()
```

**第二步：逐条提取（Python 循环调用 page.evaluate，每次取第 N 条）**

```javascript
(() => {
    const state = window.__INITIAL_STATE__;
    let feeds = state.search?.feeds?._rawValue
             ?? state.search?.feeds?._value
             ?? state.search?.feed?._value
             ?? [];
    // 对单条 feed 做 JSON.parse(JSON.stringify()) 解包 Vue Proxy 循环引用
    const item = JSON.parse(JSON.stringify(feeds[N]));
    return {
        id: item.id || item.noteCard?.noteId,
        title: item.noteCard?.displayTitle || '',
        author: item.noteCard?.user?.nickname || '',
        userId: item.noteCard?.user?.userId || '',
        likes: parseInt(item.noteCard?.interactInfo?.likedCount) || 0,
        comments: parseInt(item.noteCard?.interactInfo?.commentCount) || 0,
        collects: parseInt(item.noteCard?.interactInfo?.collectedCount) || 0,
        timeText: item.noteCard?.cornerTagInfo?.[0]?.text || '',
        xsecToken: item.xsecToken || '',
        images: (item.noteCard?.imageList || []).map(img => {
            const best = (img.infoList || []).find(
                s => ['WB_DFT','WB_PRV','CRD_WM'].includes(s.imageScene)
            ) || (img.infoList || [])[0];
            return best?.url || null;
        }).filter(Boolean),
    };
})()
```

> ❌ **错误做法**：`feeds = Array.from(feeds); feeds.map(item => ({...}))` — 一次性映射全量字段会导致 CDP 序列化深度溢出。

### 笔记详情页

```javascript
const map = window.__INITIAL_STATE__?.note?.noteDetailMap;
if (!map) return null;
const key = Object.keys(map)[0];
const note = map[key]?.note || {};
return {
  title: note.title || note.displayTitle || '',
  desc: (note.desc || '').slice(0, 200),
  likes: note.interactInfo?.likedCount || 0,
  comments: note.interactInfo?.commentCount || 0,
  collects: note.interactInfo?.collectedCount || 0,
  author: note.user?.nickname || '',
  imageCount: (note.imageList || []).length,
  tags: (note.tagList || []).map(t => t.name || t.tagName || '').join(', '),
};
```

## UV 运行规范

必须在项目目录下用 `uv run python` 调用：

```bash
# ✅ 正确
cd E:\xiazai\xiaohongshu2-skills\xiaohongshu-skills
uv run python scripts/search_xhs.py

# ❌ 错误（缺少 uv 或不在项目目录）
# python scripts/search_xhs.py
# uv run python E:\xiazai\...\search_xhs.py
```

因为 `xhs.cdp` 和依赖包（websockets, requests）都在项目 `.venv` 里。

## 图片下载

```python
import requests
headers = {
    "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36",
    "Referer": "https://www.xiaohongshu.com/",
}
url_https = url.replace("http://", "https://")
r = requests.get(url_https, headers=headers, timeout=15)
# status 200 → 保存；非 200 → 跳过
```

## 时间过滤完整 Python 实现

见 `search_xhs.py` 中的 `parse_time_from_corner()` 函数。
