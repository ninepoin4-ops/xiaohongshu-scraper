# 小红书 __INITIAL_STATE__ 数据路径大全

所有页面数据在 `window.__INITIAL_STATE__` 中注入，结构因页面类型而异。

## 搜索页（search_result）

```
URL: /search_result?keyword={keyword}&source=web_search_result_notes
```

```javascript
const s = window.__INITIAL_STATE__;

// 笔记列表（首选路径：_rawValue，多个 agent 验证它比 _value 更可靠）
let feeds = s.search?.feeds?._rawValue
         ?? s.search?.feeds?._value
         ?? s.search?.feed?._value
         ?? s.search?.notes?._value;

// ⚠️ 不能一次性 Array.from + map 提取所有数据！
// Vue Proxy 循环引用会导致 CDP 报错 "Object reference chain is too long"
// 必须逐条提取，每条单独用 JSON.parse(JSON.stringify()) 解包

// 逐条提取示例（Python 循环调用 page.evaluate，N 为索引）
// (() => {
//     const feeds = s.search?.feeds?._value ?? [];
//     const item = JSON.parse(JSON.stringify(feeds[N]));
//     return { id: item.id, title: item.noteCard?.displayTitle, ... };
// })()

// 每项解包后的结构
feeds.map(item => ({
    id: item.id,                           // MongoDB ObjectId
    noteCard: {
        displayTitle: string,              // 标题
        user: {
            nickname: string,              // 作者昵称
            userId: string,                // 作者 ID
            avatar: string,                // 头像 URL
        },
        interactInfo: {
            likedCount: string,            // 点赞数（字符串）
            commentCount: string,          // 评论数
            collectedCount: string,        // 收藏数
            sharedCount: string,           // 分享数
        },
        cornerTagInfo: [{ text: string }], // 时间标签（"3天前""05-22"等）
        imageList: [{
            infoList: [{
                imageScene: string,        // "WB_DFT" / "WB_PRV" / "CRD_WM"
                url: string,               // 图片 CDN URL
            }],
        }],
        type: string,                      // "normal" / "video"
    },
    xsecToken: string,                     // 详情页访问令牌
}));
```

**注意**：
- SSR 一次性注入 ~22 条，JS 滚动不会增加 `__INITIAL_STATE__` 数据
- `feeds` 是 Vue Ref → 先试 `_rawValue` 再试 `_value`（Chrome 版本不同表现有差异）
- `likedCount` 是字符串类型，需 `parseInt()`

## 详情页（explore）

```
URL: /explore/{noteId}?xsec_token={xsecToken}
```

```javascript
const s = window.__INITIAL_STATE__;
const map = s.note?.noteDetailMap;
const key = Object.keys(map)[0];
const note = map[key].note;

// 笔记字段
{
    title: string,                         // 标题
    displayTitle: string,                  // 展示标题
    desc: string,                          // 正文（含 #话题标签）
    type: string,                          // "normal" / "video"
    user: {
        nickname: string,                  // 作者
        userId: string,
        avatar: string,
    },
    interactInfo: {
        likedCount: string,               // 点赞数
        commentCount: string,              // 评论数
        collectedCount: string,            // 收藏数
        shareCount: string,
    },
    imageList: [{                          // 图片列表
        infoList: [{
            imageScene: string,            // "WB_DFT" = 1080px 原图
            url: string,                   // CDN URL（签名几分钟过期！）
        }],
    }],
    tagList: [{                           // 话题标签
        name: string,
        tagName: string,
        type: string,
    }],
    time: number,                          // 发布时间戳（秒）
}
```

**注意**：详情页 CDN URL 签名几分钟过期，需立即下载。

## 博主主页（user/profile）

```
URL: /user/profile/{userId}
```

⚠️ **所有字段都是 Vue ref，必须先 `unref()` 再访问。**

```javascript
const s = window.__INITIAL_STATE__;
const u = s.user;

// 1. 登录状态
const loggedIn = u.loggedIn;               // true/false

// 2. 用户信息（ref）
const info = u.userInfo._rawValue;         // { nickname, avatar, ... }

// 3. 用户主页数据（ref）
const pd = u.userPageData._rawValue;       // { basicInfo, interactions, tags, ... }
const basic = pd.basicInfo;                // { nickname, desc, images, ipLocation, ... }

// 4. 交互统计（⭐⭐ 核心数据）
const interactions = pd.interactions.map(item => item._rawValue);
// 返回：[{type:"follows",count:"492",name:"关注"}, {type:"fans",count:"174695",name:"粉丝"}, {type:"interaction",count:"1419162",name:"获赞与收藏"}]

// 5. 笔记列表（ref，可能是数组的数组）
const notes = u.notes._rawValue;           // Array → 每项 ref → _rawValue → note object
```

## 首页（explore 推荐流）

```
URL: /explore
```

```javascript
const s = window.__INITIAL_STATE__;
const feeds = s.feed?.feeds?._value || [];
// 每项结构类似搜索页的 noteCard
```

## 常见错误

| 错误 | 原因 | 修复 |
|------|------|------|
| `userPageDataKeys: [dep,__v_isRef,...]` | 直接访问 ref 对象 | 先 `_rawValue` 再取属性 |
| `JSON.stringify → circular structure` | Vue reactive 循环引用 | 逐字段提取，不要全量序列化 |
| `notes: ["","",""]` | 笔记数组的每项也是 ref | `notes[i]._rawValue.displayTitle` |
| `followerCount: 0` | 该字段不存在于这个层级 | 用 `interactions[]` 数组替代 |
| 详情页 404 / 笔记不可访问 | xsec_token 过期或缺 token | 重新从搜索结果获取 |
