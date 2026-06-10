# Chrome CDP 启动方案（Windows）

> ⚠️ **Chrome 148+ 强制要求 `--user-data-dir`**：不指定此参数会报错 "DevTools remote debugging requires a non-default data directory"，9222 端口无法监听。必须用 `--user-data-dir` 指向默认 profile 目录才能同时启用 CDP 和保留登录态。

## 标准流程

```bash
# 1. 杀光所有 Chrome 进程
cmd //c "taskkill /F /IM chrome.exe"
sleep 5

# 2. 启动新实例（Chrome 148+ 必须指定 --user-data-dir，指向默认 profile 保留登录态）
"C:\Program Files\Google\Chrome\Application\chrome.exe" \
  --remote-debugging-port=9222 \
  --remote-allow-origins=* \
  --user-data-dir="C:\Users\Administrator\AppData\Local\Google\Chrome\User Data" \
  --no-first-run \
  about:blank

# 3. 等几秒后验证
sleep 5
NO_PROXY=127.0.0.1,localhost curl -s http://localhost:9222/json/version
```

## 如果端口不通（代理拦截）

HTTP 代理（如 Clash 7897）会拦截 localhost 请求：

```bash
# curl 必须加 NO_PROXY
NO_PROXY=127.0.0.1,localhost curl -s http://localhost:9222/json/version

# Python 脚本也要设
os.environ.setdefault("NO_PROXY", "127.0.0.1,localhost")
os.environ.setdefault("no_proxy", "127.0.0.1,localhost")
```

## 如果还通不了（Chrome 进程残留）

Chrome 已运行且 kill 后仍有残留时，可尝试再次强制杀进程后重启：

```bash
# 再次强制杀进程
cmd //c "taskkill /F /IM chrome.exe"
sleep 5

# 重新启动（仍用默认 profile）
"C:\Program Files\Google\Chrome\Application\chrome.exe" \
  --remote-debugging-port=9222 \
  --remote-allow-origins=* \
  --user-data-dir="C:\Users\Administrator\AppData\Local\Google\Chrome\User Data" \
  --no-first-run \
  about:blank
```

> ❌ **不要用 `%TEMP%\chrome_debug_profile` 等临时目录**：临时目录没有登录态和 cookie，小红书搜索页可能无法正常返回数据，博主主页数据会全部为空。
