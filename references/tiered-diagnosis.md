# 分层诊断模式

遇到"0 条结果""提取失败"等异常时，逐层排查而非猜原因：

### 第 1 层：页面是否到达
```python
page.evaluate("location.href")  # 看实际 URL
page.evaluate("document.title")  # 看页面标题
```

### 第 2 层：__INITIAL_STATE__ 是否存在
```python
page.evaluate("!!window.__INITIAL_STATE__")  # true/false
page.evaluate("Object.keys(window.__INITIAL_STATE__)")  # 有哪些 key
```

### 第 3 层：search.feeds 结构
```python
page.evaluate("""
(() => {
    const s = window.__INITIAL_STATE__?.search;
    if (!s) return 'no search';
    const f = s.feeds;
    if (!f) return 'no feeds';
    return { keys: Object.keys(f), hasRaw: '_rawValue' in f, hasVal: '_value' in f };
})()
""")
```

### 第 4 层：_value / _rawValue 类型和长度
```python
page.evaluate("""
(() => {
    const feeds = window.__INITIAL_STATE__?.search?.feeds?._rawValue
        ?? window.__INITIAL_STATE__?.search?.feeds?._value
        ?? [];
    return { isArray: Array.isArray(feeds), length: feeds.length, type: typeof feeds };
})()
""")
```

### 第 5 层：逐条提取测试
```python
# 取第 0 条的部分字段
page.evaluate("""
(() => {
    const feeds = window.__INITIAL_STATE__?.search?.feeds?._rawValue
        ?? window.__INITIAL_STATE__?.search?.feeds?._value
        ?? [];
    const item = feeds[0];
    if (!item) return null;
    return { id: item.id, title: item.noteCard?.displayTitle };
})()
""")
```
