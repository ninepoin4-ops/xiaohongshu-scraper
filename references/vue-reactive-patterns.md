# Vue Reactive 数据提取模式（小红书专版）

小红书 PC 页面使用 Vue 3 响应式系统，`window.__INITIAL_STATE__` 中的大量数据被 `ref()` / `reactive()` 包裹。直接访问对象属性只能拿到 Vue 代理对象（`dep, __v_isRef, __v_isShallow, _rawValue, _value`），拿不到实际值。

## 通用解包函数

```javascript
function unref(v) {
    if (!v || typeof v !== 'object') return v;
    if ('_rawValue' in v) return v._rawValue;
    if ('_value' in v) return v._value;
    return v;
}
```

## 逐层解包模式

### 用户数据（博主主页）

`state.user` 下的字段**大部分都是 ref**：

```
state.user
 ├── userInfo: Ref → unref() → { nickname, avatar, ... }
 ├── userPageData: Ref → unref() → { basicInfo, interactions, ... }
 │    ├── basicInfo: Ref → unref() → { nickname, desc, images, ipLocation, ... }
 │    └── interactions: Array → 每项 Ref → unref() → { type, count, name }
 └── notes: Ref → unref() → Array → 每项 Ref → unref() → { displayTitle, interactInfo, ... }
      └── 每项内部还可能嵌套数组
```

### 搜索数据

`state.search` 下的数据**通常已经解开了**（不是 ref）：

```
state.search
 └── feeds: Ref → _value: Array → 每项直接可用（不是 ref）
```

### 详情数据

```
state.note
 └── noteDetailMap: { key: { note: { title, desc, interactInfo, ... } } }
     → 直接访问，不需要 unref
```

## 数值字段处理（双重 ref）

某些统计字段可能被 ref 再包裹一层：

```javascript
function safeNum(v) {
    if (v === null || v === undefined) return 0;
    if (typeof v === 'number') return v;
    if (typeof v === 'string') return parseInt(v) || 0;
    // Vue ref
    if (typeof v === 'object') {
        if ('_rawValue' in v) return parseInt(v._rawValue) || 0;
        if ('_value' in v) return parseInt(v._value) || 0;
    }
    return 0;
}
```

## 循环引用陷阱

不要对 `__INITIAL_STATE__` **整体**或 `feeds` **整个数组**做 `JSON.parse(JSON.stringify())`——Vue reactive 代理包含循环引用（`dep → computed → 回指`），会抛出 `TypeError: Converting circular structure to JSON`，或导致 CDP 报错 **"Object reference chain is too long"**。

**正确做法**：逐条提取，只取需要的值。对**单条 feed** 做 `JSON.parse(JSON.stringify())` 是安全的——单条数据的循环引用链深度在 CDP 序列化限制之内，可以成功解包 Vue Proxy。

## 交互数据提取

博主主页的统计数据不在直接属性（如 `followerCount`）中，而是在 `interactions[]` 数组里：

```javascript
const interactions = [
    { type: "follows",     name: "关注",      count: "492",    i18nCount: "492" },
    { type: "fans",        name: "粉丝",      count: "174695", i18nCount: "174.7K" },
    { type: "interaction", name: "获赞与收藏", count: "1419162", i18nCount: "1.4M" },
];
```

取值方式：

```javascript
function findInteraction(interactions, type) {
    return interactions.find(i => i.type === type)?.count || '0';
}
```

## 验证登录态

```javascript
const isLoggedIn = window.__INITIAL_STATE__?.user?.loggedIn === true;
const hasUserInfo = !!window.__INITIAL_STATE__?.user?.userInfo;
```
