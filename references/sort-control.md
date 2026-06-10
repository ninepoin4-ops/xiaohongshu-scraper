# 小红书排序控制

## 问题

CDP 直连抓取时，排序是前端交互行为：
- URL 参数（`sort=time`、`order=like` 等）无效
- JS `.click()` 触发不了 Vue 事件（不产生 `isTrusted=true` 原生事件）
- 需要 CDP 原生鼠标事件模拟真实点击

## 解决方案：项目内置 search_feeds()

本项目 `scripts/xhs/search.py` 已实现完整的 CDP 排序控制，
使用 `page.hover_element()` + `page.click_element()`（CDP 原生鼠标事件）。

详见主 SKILL.md "② 带排序搜索" 章节。

## 实现原理

`_apply_filters()` 函数（`xhs/search.py`）：
1. 导航到搜索页，等待 `__INITIAL_STATE__`
2. `hover_element("div.filter")` — CDP `Input.dispatchMouseEvent` 发送 mouseMoved
3. 等待 `div.filter-panel` 出现
4. `click_element(selector)` — CDP `mousePressed`+`mouseReleased`，`isTrusted=true`
5. 等待页面更新，重新提取 `__INITIAL_STATE__`

筛选选项映射：

```
组1 - 排序:   1=综合, 2=最新, 3=最多点赞, 4=最多评论, 5=最多收藏
组2 - 类型:   1=不限, 2=视频, 3=图文
组3 - 时间:   1=不限, 2=一天内, 3=一周内, 4=半年内
组4 - 范围:   1=不限, 2=已看过, 3=未看过, 4=已关注
组5 - 位置:   1=不限, 2=同城, 3=附近
```
